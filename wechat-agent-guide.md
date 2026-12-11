# 公众号草稿自动发布 — AI Agent 接入指南

> 适用于：需要通过 API 向微信公众号（订阅号/服务号）自动创建图文草稿的 AI Agent。
> 基于实际跑通的流程整理，含全部踩坑点。

## 一、前置条件（Agent 开始前必须确认）

| 项目 | 获取路径 | 说明 |
|------|---------|------|
| AppID / AppSecret | 公众号后台 → 设置与开发 → 基本配置 | AppSecret 只显示一次，丢失需重置 |
| IP 白名单 | 开发者平台 → 基本配置 → IP 白名单 | **服务器出口 IP 必须加白名单**，否则所有 API 报 40164 |
| 账号认证状态 | 公众号后台 → 认证信息 | 未认证账号**只能创建草稿**，不能自动发布（报 48001） |

**密钥安全规范：**
- AppSecret 不要硬编码在脚本里，用环境变量或 secrets 文件读取
- 建议路径：`~/.openclaw/secrets/wechat_appid`、`~/.openclaw/secrets/wechat_appsecret`
- 脚本里 `open(path).read().strip()` 读取

## 二、核心流程（5 步）

```
access_token → 封面图(add_material) → 正文图(uploadimg) → 草稿(draft/add) → 发布(freepublish/submit)
```

### Step 1: 获取 access_token

```bash
APPID=$(cat secrets/wechat_appid)
APPSECRET=$(cat secrets/wechat_appsecret)
TOKEN=$(curl -s "https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=$APPID&secret=$APPSECRET" \
  | python3 -c "import sys,json; print(json.load(sys.stdin).get('access_token',''))")
```

Token 有效期 7200 秒，每次会话重新获取即可。

### Step 2: 上传封面图（永久素材）

```bash
COVER_RESULT=$(curl -s -X POST \
  "https://api.weixin.qq.com/cgi-bin/material/add_material?access_token=$TOKEN&type=image" \
  -F "media=@{cover.jpg}")
THUMB_MEDIA_ID=$(echo "$COVER_RESULT" | python3 -c \
  "import sys,json; print(json.load(sys.stdin).get('media_id',''))")
```

⚠️ 这个 `media_id` 是草稿的 `thumb_media_id`，**缺了草稿创建直接报 40007**。

### Step 3: 上传正文图片（uploadimg API）

```bash
for img in img1.jpg img2.jpg; do
  curl -s -X POST \
    "https://api.weixin.qq.com/cgi-bin/media/uploadimg?access_token=$TOKEN" \
    -F "media=@$img"
done
# 返回 {"url":"http://mmbiz.qpic.cn/..."}，这个 URL 才能用在正文 <img> 里
```

⚠️ **正文图必须用 uploadimg，不能用 add_material 的 URL**——后者会被公众号过滤，图片不显示。这是最常见的坑。

### Step 4: 创建草稿

```python
import json, urllib.request

data = {
    "articles": [{
        "article_type": "news",
        "title": "文章标题",
        "author": "",
        "content": "<HTML_CONTENT>",   # 内联样式 + uploadimg URL
        "digest": "摘要，不超过120字",
        "thumb_media_id": THUMB_MEDIA_ID,
        "need_open_comment": 1,
        "only_fans_can_comment": 0
    }]
}

# ⚠️ 必须 ensure_ascii=False，否则中文全变 \uXXXX
json_str = json.dumps(data, ensure_ascii=False)

req = urllib.request.Request(
    f"https://api.weixin.qq.com/cgi-bin/draft/add?access_token={TOKEN}",
    data=json_str.encode('utf-8'),
    headers={"Content-Type": "application/json; charset=utf-8"}
)
with urllib.request.urlopen(req, timeout=30) as r:
    result = json.loads(r.read().decode('utf-8'))
    print(result.get('media_id', ''))  # 草稿 ID，创建成功才有
```

**HTML 规则（公众号会过滤）：**
- 只能用**内联样式**：`<section style="background:#f0f9eb;padding:12px 16px;border-radius:8px;">`
- 禁用 CSS class、`<style>` 标签、外链样式
- 正文 < 20000 字符
- 图片用 Step 3 的 uploadimg URL

### Step 5: 发布（仅认证账号可用）

```bash
curl -s -X POST \
  "https://api.weixin.qq.com/cgi-bin/freepublish/submit?access_token=$TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"media_id\":\"$DRAFT_MEDIA_ID\"}"
```

未认证账号报 `48001 api unauthorized` → 人工发布：登录 https://mp.weixin.qq.com → 草稿箱 → 找到文章 → 发布。支持**定时发布**（草稿箱里可设发布时间）。

## 三、踩坑速查表

| 现象 | 原因 | 解决 |
|------|------|------|
| `40007 invalid media_id` | 草稿缺 `thumb_media_id` | 封面图走 add_material，把 media_id 传进草稿 |
| 正文图片不显示 | 用了 add_material 的 URL | 正文图必须走 uploadimg API |
| 中文显示成 `\uXXXX` | JSON 用了默认 ensure_ascii=True | `json.dumps(data, ensure_ascii=False)` |
| 样式全部失效 | 用了 class 或 <style> | 全部改内联 `style="..."` |
| `48001 api unauthorized` | 账号未认证 | 只能建草稿，人工发布 |
| `40164 invalid ip` | 出口 IP 不在白名单 | 开发者平台加白名单 |
| 上传失败 | 文件过大/格式不对 | 图片 ≤ 2MB，jpg/png/gif |

## 四、验证方法

1. 创建草稿成功 → 返回 media_id
2. 登录 mp.weixin.qq.com → 草稿箱能看到文章，封面+正文图都正常显示
3. 想删草稿：`POST /cgi-bin/draft/delete?access_token=TOKEN`，body `{"media_id":"..."}`
4. 列草稿：`POST /cgi-bin/draft/batchget`，确认数量

## 五、给 Agent 的执行建议

1. **先拿 token 探活**：token 获取失败先查 AppSecret/白名单，别急着建草稿
2. **图片提前裁好**：公众号封面建议 2.35:1（900×383）或 1:1，正文图 800px 宽左右；AI 生图底部常有水印/标签，裁掉再传
3. **每篇独立 media_id**：封面图每篇单独上传，不要复用（草稿会互相影响）
4. **草稿可删**：创建错了直接 draft/delete 删掉重做，不会污染账号
5. **批量场景**：一次建多篇草稿完全可行（draft/add 的 articles 数组可放多篇，或循环调用），用户可在草稿箱批量定时发布
6. **定时发布由用户操作**：草稿箱支持设置发布时间，Agent 不需要（也无法）代替
