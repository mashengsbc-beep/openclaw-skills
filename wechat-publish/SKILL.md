---
name: wechat-publish
description: Publish articles to WeChat public account (公众号) via official API. Covers image upload, draft creation, and publishing. Trigger: user wants to publish/draft articles to their WeChat 公众号.
---

# WeChat Public Account Publishing

Publish articles to WeChat public account (公众号) via official API.
Complete workflow: upload images → create draft → publish.

## Prerequisites

- **AppID** and **AppSecret** — from WeChat Developer Platform (https://developers.weixin.qq.com/platform)
  - Path: 我的业务 → 公众号/服务号 → 基础信息 → 开发密钥
  - Store in secrets: `wechat_appid`, `wechat_appsecret`
- **IP Whitelist** — server's outbound IP must be added to API IP whitelist
  - Path: 开发者平台 → 我的业务 → 公众号/服务号 → 基础信息 → 开发密钥 → IP 白名单
- **Account verification** — auto-publish API (`freepublish/submit`) requires verified account; unverified accounts can only create drafts (user publishes manually from mp.weixin.qq.com)

## Workflow

### Step 1: Get Access Token

```bash
APPID=$(cat /path/to/secrets/wechat_appid)
APPSECRET=$(cat /path/to/secrets/wechat_appsecret)
TOKEN=$(curl -s "https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=$APPID&secret=$APPSECRET" \
  | python3 -c "import sys,json; print(json.load(sys.stdin).get('access_token',''))")
```

Token expires in 7200s. Refresh before each session.

### Step 2: Upload Cover Image (Permanent Material)

```bash
COVER_RESULT=$(curl -s -X POST \
  "https://api.weixin.qq.com/cgi-bin/material/add_material?access_token=$TOKEN&type=image" \
  -F "media=@{cover_image_path}")
THUMB_MEDIA_ID=$(echo "$COVER_RESULT" | python3 -c \
  "import sys,json; print(json.load(sys.stdin).get('media_id',''))")
```

**This `media_id` is required as `thumb_media_id` in draft creation.** Without it, `draft/add` returns `errcode 40007 invalid media_id`.

### Step 3: Upload Content Images (uploadimg API)

```bash
for img_path in content_img1.jpg content_img2.jpg; do
  RESULT=$(curl -s -X POST \
    "https://api.weixin.qq.com/cgi-bin/media/uploadimg?access_token=$TOKEN" \
    -F "media=@$img_path")
  IMG_URL=$(echo "$RESULT" | python3 -c \
    "import sys,json; print(json.load(sys.stdin).get('url',''))")
  echo "$IMG_URL"
done
```

**⚠️ CRITICAL:** Content images MUST use `uploadimg` API, NOT `add_material`. WeChat filters `add_material` URLs in article body — images won't display. Only `uploadimg` URLs work in `<img>` tags.

### Step 4: Create Draft

```python
import json, urllib.request

data = {
    "articles": [{
        "article_type": "news",
        "title": "文章标题",
        "author": "",
        "content": "<HTML_CONTENT_WITH_UPLOADIMG_URLS>",
        "digest": "摘要，不超过120字",
        "content_source_url": "",
        "thumb_media_id": THUMB_MEDIA_ID,
        "need_open_comment": 1,
        "only_fans_can_comment": 0
    }]
}

# ⚠️ MUST use ensure_ascii=False, otherwise Chinese becomes \uXXXX escape codes
json_str = json.dumps(data, ensure_ascii=False)

req = urllib.request.Request(
    f"https://api.weixin.qq.com/cgi-bin/draft/add?access_token={TOKEN}",
    data=json_str.encode('utf-8'),
    headers={"Content-Type": "application/json; charset=utf-8"}
)

with urllib.request.urlopen(req, timeout=30) as r:
    result = json.loads(r.read().decode('utf-8'))
    print(f"media_id={result.get('media_id','')}")
```

**HTML content rules:**
- Use **inline styles only** — WeChat strips all CSS classes and `<style>` tags
- Content must be < 20000 characters
- Images must use `uploadimg` URLs from Step 3
- Example inline style: `<section style="background:#f0f9eb;padding:12px 16px;border-radius:8px;border-left:4px solid #67c23a;">`

### Step 5: Publish (if account is verified)

```bash
curl -s -X POST \
  "https://api.weixin.qq.com/cgi-bin/freepublish/submit?access_token=$TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"media_id\":\"$DRAFT_MEDIA_ID\"}"
```

**Note:** Returns `48001 api unauthorized` on unverified accounts. In that case, user must publish manually:
1. Open https://mp.weixin.qq.com
2. Scan QR code to login
3. Go to 草稿箱 (Draft Box)
4. Find the article, review, click 发布 (Publish)

## Gotchas Summary

| Error | Cause | Fix |
|-------|-------|-----|
| `40007 invalid media_id` | Missing `thumb_media_id` | Upload cover image via `add_material`, include `media_id` in draft |
| Images not showing | Used `add_material` URL in content | Use `uploadimg` API for content images |
| Chinese shows as `\uXXXX` | JSON used `ensure_ascii=True` | Use `json.dumps(data, ensure_ascii=False)` |
| Styles not applied | Used CSS classes | Use inline `style="..."` attributes only |
| `48001 api unauthorized` | Account not verified | Publish manually from mp.weixin.qq.com |
| `40164 invalid ip` | IP not in whitelist | Add server IP to API IP whitelist in developer platform |

## API Reference

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/cgi-bin/token` | GET | Get access token |
| `/cgi-bin/material/add_material` | POST | Upload permanent material (cover image) |
| `/cgi-bin/media/uploadimg` | POST | Upload content image for article body |
| `/cgi-bin/draft/add` | POST | Create draft |
| `/cgi-bin/draft/delete` | POST | Delete draft |
| `/cgi-bin/draft/batchget` | POST | List drafts |
| `/cgi-bin/freepublish/submit` | POST | Publish draft (requires verified account) |

## Developer Platform

- AppID/AppSecret management: https://developers.weixin.qq.com/platform
- API docs: https://developers.weixin.qq.com/doc/subscription/api/draftbox/draftmanage/api_draft_add
- Draft management (manual): https://mp.weixin.qq.com
