# HeyGen API Specs Reference

> All endpoints base URL: `https://api.heygen.com`
> Authentication: `X-Api-Key: $API_KEY`
> ⚠️ **Upgraded to v3 API**: Avatars use "group + look" two-layer structure

---

## API Endpoint Summary

### Basic Resources

| Function | Method | Endpoint |
|----------|--------|----------|
| Get avatar group list | GET | `/v3/avatars` |
| Get avatar look list | GET | `/v3/avatars/looks` |
| Get voice list | GET | `/v3/voices` |
| Check balance | GET | `/v2/user/remaining_quota` |

### Video Generation

| Function | Method | Endpoint |
|----------|--------|----------|
| Generate video (avatar talking) | POST | `/v3/videos` |
| Generate video (photo talking) | POST | `/v3/videos` |
| Query video status | GET | `/v3/videos/{video_id}` |
| Upload portrait photo | POST | `https://upload.heygen.com/v1/talking_photo` |

### Create Custom Avatar

| Function | Method | Endpoint |
|----------|--------|----------|
| Create avatar (video/photo/text) | POST | `/v3/avatars` |
| Query avatar group status | GET | `/v3/avatars/{group_id}` |
| Upload asset file | POST | `/v3/assets` |

---

## v3 Avatar Structure

HeyGen v3 API organizes avatars in two layers:

### 1. Avatar Groups
- Endpoint: `GET /v3/avatars`
- Returns: Avatar character list, each contains `group_id`, `name`, `looks_count`, etc.

### 2. Avatar Looks
- Endpoint: `GET /v3/avatars/looks`
- Returns: All available avatar looks, each contains `id` (the `avatar_id` for video generation)
- **Important**: The `id` field of a look is what you use as `avatar_id` when generating videos

### 3. Avatar Look Details
- Endpoint: `GET /v3/avatars/looks/{look_id}`
- Returns: Complete info for a single look

**Avatar Looks Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Look ID, use as `avatar_id` for video generation |
| `name` | string | Look name |
| `avatar_type` | string | studio_avatar / digital_twin / photo_avatar |
| `group_id` | string | Avatar group ID this look belongs to |
| `gender` | string | Gender (male/female) |
| `preview_image_url` | string | Preview image link |
| `preview_video_url` | string | Preview video link |
| `default_voice_id` | string | Default recommended voice ID |
| `tags` | array | Category tags |
| `supported_api_engines` | array | Supported rendering engines |

---

## Aspect Ratio & Resolution Parameters

### Supported Aspect Ratios

| Aspect Ratio | aspect_ratio Value | Use Case |
|--------------|-------------------|----------|
| 16:9 (Landscape) | `"16:9"` | YouTube, Bilibili |
| 9:16 (Portrait) | `"9:16"` | TikTok, Douyin, Shorts |

> ⚠️ **Only `16:9` and `9:16` are officially supported**

### Resolution

| Resolution | Value | Use Case |
|------------|-------|----------|
| 720P | `"720p"` | Talking photo videos |
| 1080P | `"1080p"` | Avatar videos, recommended default |
| 4K | `"4k"` | HD requirements (check account entitlement) |

---

## Path A: Photo Talking (talking_photo)

### Input Fields

| Field | Required | Default | Constraints |
|-------|----------|---------|-------------|
| talking_photo_id | Yes | — | Obtain by uploading photo via `POST /v1/talking_photo` |
| script | Yes | — | Talking script content, max 1000 characters |
| voice_id | Yes | — | Select from platform public voice library or user-created voices |
| aspect_ratio | No | `"16:9"` | Aspect ratio, only `"16:9"` or `"9:16"` |
| resolution | No | `"720p"` | Resolution, 720p recommended for talking photo |

### Photo Requirements

| Requirement | Description |
|-------------|-------------|
| Format | JPG / JPEG / PNG / WEBP |
| Size | ≤ 10MB |
| Content | Clear front-facing portrait with visible facial features |

---

## Path B: Avatar Talking Video

### Input Fields

| Field | Required | Default | Constraints |
|-------|----------|---------|-------------|
| avatar_id | Yes | — | Look `id` from `/v3/avatars/looks` |
| voice_id | Yes | — | Select from platform public voice library or user-created voices |
| script | Yes | — | Talking script content |
| aspect_ratio | No | `"16:9"` | Aspect ratio, only `"16:9"` or `"9:16"` |
| resolution | No | `"1080p"` | Resolution, supports `"720p"` / `"1080p"` / `"4k"` |
| voice_settings | No | — | Speed (0.5-1.5), Pitch (-50 to +50) |
| engine | No | Avatar IV | Rendering engine, `{"type": "avatar_iv"}` or `{"type": "avatar_v"}` |

---

## Path C: Create Custom Avatar

### Creation Methods

| Method | type Value | Use Case | Training Time |
|--------|------------|----------|---------------|
| From video | `digital_twin` | High-fidelity reproduction | Longer |
| From photo | `photo` | Quick creation from single photo | Shorter |
| From text | `prompt` | Pure virtual character | Medium |

### Method 1: Digital Twin (from video)

**Input Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| type | Yes | `"digital_twin"` |
| name | Yes | Display name |
| file | Yes | Video file, format: `{ "type": "url", "url": "..." }` or `{ "type": "asset_id", "asset_id": "..." }` |

**Video Requirements:**

| Requirement | Description |
|-------------|-------------|
| Duration | 2-5 minutes |
| Format | MP4 / MOV |
| Size | ≤ 500MB |
| Content | Single person, front-facing, good lighting, simple background |

**Request Example:**
```bash
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "digital_twin",
    "name": "My Digital Twin",
    "file": { "type": "url", "url": "https://example.com/video.mp4" }
  }'
```

### Method 2: Photo Avatar (from photo)

**Input Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| type | Yes | `"photo"` |
| name | Yes | Display name |
| file | Yes | Photo file, same format as above |

**Request Example:**
```bash
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "photo",
    "name": "My Photo Avatar",
    "file": { "type": "url", "url": "https://example.com/photo.png" }
  }'
```

### Method 3: Prompt-to-Avatar (from text)

**Input Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| type | Yes | `"prompt"` |
| name | Yes | Display name |
| prompt | Yes | Text description, max 1000 characters |

**Request Example:**
```bash
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "prompt",
    "name": "Brand Spokesperson",
    "prompt": "Young woman, around 25, professional attire, confident smile, modern office background"
  }'
```

### Response Example

```json
{
  "data": {
    "avatar_group": {
      "id": "group_abc123",
      "name": "My Digital Twin",
      "status": "processing"
    },
    "look": {
      "id": "look_def456",
      "status": "processing"
    }
  }
}
```

### Status Query

```bash
curl -s "https://api.heygen.com/v3/avatars/{group_id}" \
  -H "X-Api-Key: $API_KEY"
```

**Status Description:**

| Status | Description |
|--------|-------------|
| `processing` | Training in progress, please wait |
| `pending_consent` | Waiting for user consent |
| `completed` | Training complete, ready to use |
| `failed` | Training failed |

---

## Exception Handling

| Scenario | Handling |
|----------|----------|
| Key invalid or missing | Authentication failed, reject request |
| Insufficient credits | Pre-submit check, no charge, direct error |
| Missing or invalid parameters | Return specific error field |
| Avatar ID not found or no permission | Distinguish between not found & no permission |
| Generation task failed | Refund consumed credits |
| Task ID not found | Cannot find task during query |
