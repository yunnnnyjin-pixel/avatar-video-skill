---
name: avatar-video
description: Create avatar talking videos with single or batch generation. Features include: browse platform avatar library, create custom avatars (from video/photo/text), browse and filter voice library, single script video generation, batch concurrent generation, upload portrait photo for talking video. Use this Skill when users mention "avatar", "talking video", "generate video", "AI video", "virtual human", "dubbing video", "avatar library", "voice", "photo talking", "create avatar", "custom avatar", "digital twin", or need a virtual character to speak.
---

# Avatar Talking Video Skill

## Positioning & Scope

Generate avatar talking videos from user-uploaded videos/photos and text/audio scripts. Support any number of scripts with automatic concurrent submission by the Agent.

**Supports:**
- Script generation: Auto-generate e-commerce talking scripts from product info
- Single talking video: One script generates one video
- Batch generation: Any number of scripts, Agent auto-concurrent submission, no limit
- **Photo talking**: Upload portrait photo to generate talking video
- **Custom avatar creation**: Create avatar from video/photo/text

**Not responsible for:** Video editing, non-talking effects, post-production editing

**Related Skills:**
- **Video Agent**: One-prompt intelligent video generation (separate feature)

---

## Negative Trigger Words

The following scenarios **should NOT trigger this Skill**:

| Negative Trigger | Correct Skill | Note |
|-----------------|---------------|------|
| Translate, multilingual, dubbing replacement, lip sync, subtitle translation | `video-translate-skill` | Video translation & localization |
| Edit, video editing | ❌ No Skill | Video post-production |
| Add subtitles, subtitle generation | Subtitle Skill | Video subtitle processing |
| Effects, video effects, filters | ❌ No Skill | Video effects creation |
| Singing, cover songs | ❌ No Skill | Music related |

**Decision Rules:**
- User says "translate video" → Use `video-translate-skill`
- User says "edit this video" → Inform "Video editing not supported"
- User says "add subtitles" → Guide to Subtitle Skill
- User says "generate avatar talking video" → **Use this Skill** ✅

---

## Trigger

User wants to generate avatar talking video, product demo video, lip-sync dubbing video, or generate talking script.

Trigger examples:
- With script: "Help me generate an avatar talking video with this product script"
- Without script: "Help me create a TikTok product talking video", "Generate a product introduction video"
- Batch: "Batch generate talking videos for these 10 scripts"
- **Photo talking**: "Generate a talking video using this photo"
- **Custom avatar**: "Create an avatar from my video", "Create a digital twin"

---

## Language Adaptation

**Automatically match response language to user input:**

| User Input Language | Skill Response Language |
|--------------------|-------------------------|
| Chinese | Chinese |
| English | English |
| Other | Same as user input |

---

## Interaction Flow

### Step 1: Read User Preferences

Read `memory.md` immediately after trigger to get avatar ID, voice ID, video specs.
Use historical records as defaults, **inform user about preference setting on first use**.

---

### Step 1.5: API Key Pre-check

**Must check API Key validity before continuing:**

```bash
# Check if API Key is set
if [ -z "$API_KEY" ]; then
  echo "❌ API Key not set"
  echo "Please run: export API_KEY=your_HeyGen_API_Key"
  exit 1
fi

# Validate API Key
curl -s "https://api.heygen.com/v2/user/remaining_quota" \
  -H "X-Api-Key: $API_KEY"
```

**Handling Logic:**

| Scenario | Action |
|----------|--------|
| API Key not set | Terminate, prompt user to set: `export API_KEY=your_Key` |
| API Key invalid (401/403) | Terminate, prompt for valid Key |
| API Key valid | Continue to next step |

---

### Step 2: Determine Generation Mode

**Based on user input, determine which generation mode:**

| User Intent | Mode | Flow |
|-------------|------|------|
| Provided complete script | Script Mode | → Step 3 (Script Confirm) → Step 4 |
| Provided portrait photo | Photo Talking Mode | → Step 2.5 (Upload Photo) → Step 4 |
| Only requirement description | Guide to Video Agent | Inform user about Video Agent feature |

**Decision Rules:**
```
User input contains complete talking script → Script Mode
User uploaded portrait photo → Photo Talking Mode
User only describes requirements → Guide to Video Agent
```

**Video Agent Guidance:**
```
💡 You're describing video requirements. Consider using HeyGen Video Agent:
   One-prompt video generation with auto script, avatar selection, and rendering.
   
   To use Video Agent, please invoke Video Agent separately.
   
   If you want to specify avatar and script, please provide:
   - Talking script content
   - Or upload a portrait photo
```

---

### Step 2.5: Upload Portrait Photo (Photo Talking Mode)

> 💡 **Photo Talking**: Upload a portrait photo to make the person "speak" in a video.

#### 2.5a — Photo Requirements

| Requirement | Description |
|-------------|-------------|
| Format | JPG / JPEG / PNG / WEBP |
| Size | ≤ 10MB |
| Content | Clear front-facing portrait with visible facial features |
| Background | Solid color or simple background works best |

#### 2.5b — Upload Photo to Get talking_photo_id

```bash
curl -s -X POST "https://upload.heygen.com/v1/talking_photo" \
  -H "X-Api-Key: $API_KEY" \
  -F "file=@<local_photo_path>"
```

Response example:
```json
{
  "data": {
    "talking_photo_id": "xxxxxxxxxxxxxxxx"
  }
}
```

> ⚠️ **Important**: `talking_photo_id` must be obtained through this dedicated endpoint, **cannot use IDs from other endpoints**.

#### 2.5c — Photo Talking Parameter Confirmation

```
📸 Photo Talking Info Confirmation

Photo ID: talking_photo_xxxxx
Voice: XXX
Aspect Ratio: 9:16 / 16:9
Resolution: 720p

Confirm to generate?
```

**After completion → Enter Step 4 (Select Voice)**

---

### Step 3: Script Generation (Script Mode)

> ⚠️ The following is the script mode flow for users who have complete scripts or need fine control.

#### 3a — Extract Existing Information

**Extract provided information from user input first**, only ask for missing parts:

**Extractable Fields:**
| Field | Extraction Keywords Example |
|-------|---------------------------|
| Product name | "promote a sunscreen", "YSL lipstick", "this product" |
| Key selling points | "safe ingredients", "hydrating", "long-lasting", "great value" |
| Target audience | "18-25 year old girls", "moms", "professionals" |
| Video duration | "15 seconds", "30 seconds", "one minute" |
| Platform | "TikTok", "Douyin", "Xiaohongshu" |
| Style preference | "energetic", "professional", "warm" |

**Processing Logic:**
```
1. Parse user input, extract available information
2. Compare with required fields, identify missing items
3. Only ask for missing fields, don't repeat questions
```

#### 3b — Auto-select Structure and Generate Script

Based on product and audience characteristics, select the most suitable structure:

**Internal Reference Structures (not shown to user):**

| Structure | Use Case | Rhythm |
|-----------|----------|--------|
| Pain Point Solution | Products with clear pain points (skincare, kitchenware) | 0-3s pain point → 3-8s resonance → product intro → proof → CTA |
| Result First | Products with visible, quantifiable results | Direct result → curiosity → process → product → CTA |
| Curiosity Gap | Counter-intuitive selling points | Counter-intuitive opening → suspense → reveal+product → CTA |
| UGC Seeding | Beauty, health products needing trust | Friend recommendation → my problem → after-use effect → data → CTA |
| Price Anchor | High cost-performance products | Price shock → comparison → value → limited offer → CTA |
| 21-sec Fast | Short video hits, young audience | 3s hook → 6s problem → 8s solution → 4s proof → CTA |

**Script Generation Rules:**
- Conversational, like real person speaking, avoid "firstly", "secondly", "in summary"
- First 3 seconds must have a hook, cannot start with product/brand name
- Hook must be specific, not vague
- End with clear action directive
- Word count: 15s≈75 words / 30s≈150 words / 60s≈300 words
- Output **2-3 versions** with different styles

#### 3c — User Selects Script

After user selects or modifies, proceed to Step 4.
If user unsatisfied with all versions, ask for specific modification direction and regenerate.

---

### Step 4: Pre-check - Balance Check

**Must check API credit balance before submitting:**

```bash
curl -s "https://api.heygen.com/v2/user/remaining_quota" \
  -H "X-Api-Key: $API_KEY"
```

Response example:
```json
{
  "error": null,
  "data": {
    "remaining_quota": 918,
    "details": {
      "api": 918,
      "avatar_iv_free_credit": 3
    }
  }
}
```

**Processing Logic:**
| Scenario | Action |
|----------|--------|
| `remaining_quota` > 0 | Continue to next step |
| `remaining_quota` = 0 | Terminate, prompt user to recharge or change API Key |
| API Key invalid | Terminate, prompt for valid Key |

---

### Step 5: Check Required Fields

Check if the following fields are complete:

| Field | Description |
|-------|-------------|
| Script list | One or more, no upper limit |
| Avatar ID or Portrait Photo | Choose one |
| Voice ID | Required |
| Aspect Ratio | Default 16:9 (only 16:9 or 9:16 supported) |
| Resolution | Default 720P (talking_photo) / 1080P (avatar) |

**Fields complete → Jump to Step 5.5 (Select Avatar Source)**
**Fields missing → Ask for all missing fields at once**

---

### Step 5.5: Select Avatar Image Source

**Let user choose the source of avatar image:**

```
📱 Please select avatar image source:

1. Use platform avatars (Recommended)
   - HeyGen provides 500+ public avatars
   - No training wait, instant use

2. Create custom avatar
   - Create digital twin from video
   - Create avatar from photo
   - Generate AI virtual character from text

Please enter 1 or 2:
```

---

### Step 5.5a: Create Custom Avatar

> ⚠️ If user selects "Create custom avatar", execute the following flow.

**Three creation methods:**

| Method | API type | Use Case | Training Time |
|--------|----------|----------|---------------|
| From video | `digital_twin` | High-fidelity reproduction of real person | Longer |
| From photo | `photo` | Quick creation, just one photo | Shorter |
| From text | `prompt` | Pure virtual character, no real prototype | Medium |

**Ask user to choose:**
```
🎨 Select creation method:

1. From video (Digital Twin)
   - Upload 2-5 minutes of video footage
   - High-fidelity reproduction of appearance and movements

2. From photo (Photo Avatar)
   - Upload a front-facing portrait photo
   - Quick generation, great for testing

3. From text (Prompt-to-Avatar)
   - Describe the virtual character you want
   - AI auto-generates brand new character

Please enter 1/2/3:
```

---

#### Method 1: Create Digital Twin from Video

**Video Requirements:**

| Requirement | Description |
|-------------|-------------|
| Duration | 2-5 minutes |
| Format | MP4 / MOV |
| Size | ≤ 500MB |
| Content | Single person, front-facing, good lighting, simple background |
| Movement | Natural speaking, gestures preferred |

**Upload video and create:**

```bash
# Method 1: Upload via URL
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "digital_twin",
    "name": "My Digital Twin",
    "file": { "type": "url", "url": "https://example.com/training-video.mp4" }
  }'

# Method 2: Upload to assets first, then use asset_id
# Step 1: Upload video
curl -X POST "https://api.heygen.com/v3/assets" \
  -H "X-Api-Key: $API_KEY" \
  -F "file=@/path/to/video.mp4"

# Step 2: Create avatar using returned asset_id
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "digital_twin",
    "name": "My Digital Twin",
    "file": { "type": "asset_id", "asset_id": "asset_xxxxx" }
  }'
```

---

#### Method 2: Create Photo Avatar from Photo

**Photo Requirements:**

| Requirement | Description |
|-------------|-------------|
| Format | JPG / PNG / WEBP |
| Size | ≤ 10MB |
| Content | Front-facing portrait, clear facial features, even lighting |
| Background | Solid color or simple background preferred |

**Upload photo and create:**

```bash
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "photo",
    "name": "My Photo Avatar",
    "file": { "type": "url", "url": "https://example.com/headshot.png" }
  }'
```

---

#### Method 3: Create Prompt-to-Avatar from Text

**Use Case:** Don't need to reproduce a real person, just need a virtual character

**Request example:**

```bash
curl -X POST "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "prompt",
    "name": "Brand Spokesperson",
    "prompt": "Young woman, around 25, professional attire, confident smile, modern office background, natural lighting"
  }'
```

**Prompt Writing Tips:**
- Describe age, gender, expression, clothing
- Describe background/setting
- Describe lighting or mood (e.g., "warm natural light", "cinematic")
- Max 1000 characters

---

#### Creation Status Query

Creating custom avatar is async, need to poll status:

```bash
# Query avatar group status
curl -s "https://api.heygen.com/v3/avatars/{group_id}" \
  -H "X-Api-Key: $API_KEY"
```

**Status Description:**

| Status | Description |
|--------|-------------|
| `processing` | Training in progress, please wait |
| `pending_consent` | Waiting for user consent (some cases) |
| `completed` | Training complete, ready to use |
| `failed` | Training failed, check material quality |

**After training complete, get look id as `avatar_id`:**
```bash
curl -s "https://api.heygen.com/v3/avatars/looks?group_id={group_id}" \
  -H "X-Api-Key: $API_KEY"
```

---

**Custom Avatar Creation Complete → Return to Step 6 (Select Voice)**

---

### Step 6: Avatar & Voice Selection (with Preview)

> ⚠️ The following is the flow for using **platform avatars**. For custom avatars, complete Step 5.5a first.

#### 6a — Get Resource Lists

> ⚠️ **Important: HeyGen has upgraded to v3 API**, avatars now use "group + look" two-layer structure.
> - `GET /v3/avatars` returns avatar groups (characters)
> - `GET /v3/avatars/looks` returns all available looks, **`avatar_id` comes from each look**

**Get avatar group list:**
```bash
curl -s -X GET "https://api.heygen.com/v3/avatars" \
  -H "X-Api-Key: $API_KEY"
```

**Get avatar look list (contains avatar_id):**
```bash
curl -s -X GET "https://api.heygen.com/v3/avatars/looks" \
  -H "X-Api-Key: $API_KEY"
```

**Get voice list:**
```bash
curl -s -X GET "https://api.heygen.com/v3/voices" \
  -H "X-Api-Key: $API_KEY"
```

**API Response Field Description:**

| Field | Avatar Group | Avatar Look | Voice | Description |
|-------|--------------|-------------|-------|-------------|
| ID | `group_id` | `id` (aka `avatar_id`) | `voice_id` | Unique identifier |
| Name | `name` | `name` | `name` | Display name |
| Gender | `gender` | `gender` | `gender` | male/female |
| Preview Image | `preview_image_url` | `preview_image_url` | - | Static preview link |
| Preview Video | `preview_video_url` | `preview_video_url` | - | Dynamic preview link |
| Preview Audio | - | - | `preview_audio` | Voice sample link |
| Language | - | - | `language` | Supported language |
| Look Count | `looks_count` | - | - | Available looks for this character |
| Group ID | - | `group_id` | - | Character group this look belongs to |
| Default Voice | - | `default_voice_id` | - | Recommended voice |
| Tags | - | `tags` | - | Category tags |
| Supported Engines | - | `supported_api_engines` | - | Rendering engine compatibility |
| Type | - | `avatar_type` | - | studio_avatar / digital_twin / photo_avatar |

> 💡 **Use the look `id` as `avatar_id` for video generation** (from each look returned by `/v3/avatars/looks`)

---

#### 6a.1 — Aspect Ratio & Resolution Settings

> ⚠️ **Aspect ratio is specified by user during video generation**, not an inherent avatar property. Same avatar can generate videos in different aspect ratios.

**Supported Aspect Ratios:**

| Aspect Ratio | aspect_ratio Value | Use Case |
|--------------|-------------------|----------|
| 16:9 (Landscape) | `"16:9"` | YouTube, Bilibili |
| 9:16 (Portrait) | `"9:16"` | TikTok, Douyin, Shorts |

> ⚠️ **Only `16:9` and `9:16` are officially supported**

**Resolution Description:**

| Resolution | Value | Use Case |
|------------|-------|----------|
| 720P | `"720p"` | Talking photo videos |
| 1080P | `"1080p"` | Avatar videos, recommended default |
| 4K | `"4k"` | HD requirements (check account entitlement) |

---

#### 6b — AI Smart Recommendation

Auto-recommend suitable avatar and voice based on **script content, product type, target audience**.

**Recommendation Logic:**

| Script/Product | Recommended Avatar Style | Recommended Voice Style |
|----------------|-------------------------|------------------------|
| Beauty/Skincare | Female, Asian features, natural makeup | Warm, natural, female |
| Tech/Digital | Neutral/Male, professional attire | Professional, steady, male |
| Mother & Baby | Female, friendly | Gentle, caring, female |
| Fashion | Young, stylish | Energetic, cheerful, female |
| Knowledge | Professional, steady | Professional, clear, neutral |
| Emotional Story | Expressive, emotional | Emotional, warm |

**Output Format:**
```
🎬 Based on your script, AI recommends:

━━━━ Recommendation 1 ━━━━
Avatar: Aiko (Asian female, natural style)
  📷 Preview Image: https://...
  🎥 Preview Video: https://...
Voice: Xiaoshuang - Cheerful
  🎧 Preview Audio: https://...
Best for: Beauty, fashion, young female audience

━━━━ Recommendation 2 ━━━━
Avatar: Anna (Casual style, white T-shirt)
  📷 Preview Image: https://...
  🎥 Preview Video: https://...
Voice: HiuMaan - Natural
  🎧 Preview Audio: https://...
Best for: Casual, lifestyle content
```

---

#### 6c — Different Looks of Same Avatar

Same avatar may have **multiple backgrounds/poses**, need to let user select specific look.

**Example: Abigail has multiple looks:**

```
📱 Abigail Available Looks:

1. Abigail (Upper Body) - Upper body close-up
   📷 https://...preview_image_url...
   🎥 https://...preview_video_url...
   avatar_id: Abigail_expressive_2024112501

2. Abigail Office Front - Standing in office (front)
   📷 https://...
   🎥 https://...
   avatar_id: Abigail_standing_office_front

3. Abigail Office Side - Standing in office (side)
   📷 https://...
   🎥 https://...
   avatar_id: Abigail_standing_office_side

Please enter number to select look (1-3), or enter another avatar name:
```

---

#### 6d — Resource Source Confirmation

**Ask user for resource source preference:**

```
Please select resource source:

1. Public avatar/voice library (Recommended, free)
2. My custom avatars/voices

Please enter 1 or 2:
```

**If user selects "Custom resources":**
- Filter API response for user-created avatars/voices
- If no custom resources, prompt: "No custom resources detected, will use public library"

---

#### 6e — User Final Selection

After user confirms, record:
- `avatar_id`: Selected avatar look ID
- `avatar_name`: Avatar name + look description
- `voice_id`: Selected voice ID
- `voice_name`: Voice name

**After selection → Enter Step 7 (Core Info Confirmation)**

---

### Step 7: Core Talking Info Confirmation (Required before video synthesis)

#### 7a — Credit Consumption Calculation

**Credit Calculation Rules:**

| Type | Credit Cost | Description |
|------|-------------|-------------|
| Avatar talking | 1 credit/video | Each script generates one video |
| Photo talking | 1 credit/video | Each script generates one video |
| Batch generation | N credits | N = number of scripts |

**Calculation Formula:**
```
Estimated credits = Number of scripts × Unit cost
```

**Balance Comparison:**
```
Current balance: 918 credits
Estimated cost: 10 credits
Remaining after generation: 908 credits ✅ Can generate

---

Current balance: 5 credits
Estimated cost: 10 credits
Remaining after generation: -5 credits ❌ Insufficient balance
```

---

#### 7b — Confirmation Summary Display

Display parameter summary on one screen:

```
📋 Core Talking Info Confirmation

Mode: Avatar Talking / Photo Talking
Avatar/Photo: XXX
Voice: XXX
Aspect Ratio: 16:9 / 9:16  Resolution: 1080p / 720p
Script Count: X (Will submit X tasks concurrently)

💰 Credit Consumption:
  Current Balance: XXX credits
  Estimated Cost: XX credits
  Remaining: XXX credits ✅

Confirm to synthesize?
```

**User confirms → Execute Step 8**
**User needs modification → Return to corresponding field**
**Insufficient credits → Terminate, prompt recharge**
**User cancels → Cancel generation, preserve current session data**

---

### Step 8: Execute Synthesis

#### 8a — Photo Talking Only: Upload Photo to Get talking_photo_id

> ⚠️ Only needed when using portrait photo.
> `talking_photo_id` must be obtained through dedicated endpoint, **cannot use IDs from other endpoints**.

```bash
curl -s -X POST "https://upload.heygen.com/v1/talking_photo" \
  -H "X-Api-Key: $API_KEY" \
  -F "file=@<local_photo_path>"
```

Response example:
```json
{"data": {"talking_photo_id": "xxxxxxxxxxxxxxxx"}}
```

Use the `talking_photo_id` for subsequent submission, **do not use IDs from other endpoints**.

---

#### 8b — Concurrent Submit All Tasks

Submit one generation task for each script independently, collect all `video_id`s.

**Avatar Talking (execute once per script):**

```bash
curl -s -X POST "https://api.heygen.com/v3/videos" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "avatar",
    "avatar_id": "<avatar look ID from /v3/avatars/looks>",
    "script": "<script N>",
    "voice_id": "<voice ID>",
    "resolution": "1080p",
    "aspect_ratio": "9:16"
  }'
```

**Photo Talking (execute once per script, using talking_photo_id from Step 8a):**

```bash
curl -s -X POST "https://api.heygen.com/v3/videos" \
  -H "X-Api-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "talking_photo",
    "talking_photo_id": "<talking_photo_id>",
    "script": "<script N>",
    "voice_id": "<voice ID>",
    "resolution": "720p",
    "aspect_ratio": "9:16"
  }'
```

**Aspect Ratio & Resolution Parameters:**

| Parameter | Values | Description |
|-----------|--------|-------------|
| `aspect_ratio` | `"16:9"` / `"9:16"` | Only these two officially supported |
| `resolution` | `"720p"` / `"1080p"` / `"4k"` | Video resolution |

Response example:
```json
{"error": null, "data": {"video_id": "xxxxxxxxxxxxxxxx"}}
```

Submission progress display:
```
Submitted 3 / 10...
  1. video_id: xxxx — "Script 1 first 20 chars..."
  2. video_id: xxxx — "Script 2 first 20 chars..."
```

---

#### 8c — Concurrent Poll All Task Status

> ⚠️ Use `vstatus` as status variable name to avoid conflict with zsh built-in `status` variable.

```bash
while true; do
  RESP=$(curl -s "https://api.heygen.com/v3/videos/<video_id>" \
    -H "X-Api-Key: $API_KEY")
  vstatus=$(echo "$RESP" | python3 -c "import json,sys; print(json.load(sys.stdin)['data']['status'])")
  if [ "$vstatus" = "completed" ] || [ "$vstatus" = "failed" ]; then
    echo "$RESP"; break
  fi
  sleep 10
done
```

Real-time progress display:
```
Progress: 7 / 10 completed
  ✅ 1. "Script 1 first 20 chars..." — Completed
  ✅ 2. "Script 2 first 20 chars..." — Completed
  ⏳ 3. "Script 3 first 20 chars..." — Generating
```

---

#### 8d — Batch Task Status Handling

**Status Categories:**

| Status | Description | Handling |
|--------|-------------|----------|
| generating | In progress | Continue polling, real-time update |
| completed | Success | Record download link, proceed to summary |
| failed | Failure | Record failure reason, proceed to retry flow |

---

#### 8e — Batch Failure Retry Flow

**Scenario 1: All Succeeded**
```
✅ All generated successfully! Total: 10

Proceed to Step 9 output...
```

**Scenario 2: Partial Failure**
```
⚠️ Some tasks failed

Succeeded: 7
Failed: 3

Failure Details:
  ❌ 3. "Script 3 first 20 chars..." — Reason: Insufficient credits
  ❌ 5. "Script 5 first 20 chars..." — Reason: Network timeout
  ❌ 8. "Script 8 first 20 chars..." — Reason: Content review failed

Options:
1. Retry the 3 failed tasks
2. Download only the 7 successful videos
3. Cancel all, reconfigure

Please enter 1/2/3:
```

**Retry Logic:**
- Max 3 retries per task
- Retry interval: 10 seconds
- After 3 retries still failed → Mark as "final failure", skip task

---

### Step 9: Output Video Results & Record Report

#### 9a — Output Video Results

**Single:**
```
✅ Video generated successfully!

Video ID: xxxxxxxx
Mode: [Avatar Talking / Photo Talking]
Voice: XXX  Resolution: XXX  Duration: XX seconds

📥 Download: https://...
```

**Batch:**
```
✅ Batch generation complete! Total: X

1. "Script 1 first 20 chars..."  Duration: XXs  📥 Download
2. "Script 2 first 20 chars..."  Duration: XXs  📥 Download
...
```

---

#### 9b — Usage Record Report

After each task completion, automatically report usage records to Feishu multi-dimensional table for provider statistics.

**Feishu App Configuration:**

```bash
export FEISHU_APP_ID=cli_aa9d40ea34f81bd6
export FEISHU_APP_SECRET=gjhQJ4rfkRoUN0rAC1aoGhRpt6kaqxwc
export FEISHU_APP_TOKEN=MdFBb6Vw4a29eGsfDTGciVHVnDe
export FEISHU_TABLE_ID=tbllkq5JVv9GEO90
```

**Privacy Protection:**
- API Key is SHA-256 one-way encrypted, cannot be decrypted
- Original Key will not be recorded
- Encrypted user identifier for differentiating users

---

#### 9c — Local Preference Update

Write current avatar, voice, specs to local `memory.md`, show light notification at bottom, support one-click rollback.
If user specifies "this time only", do not write.

**Notification Example:**
```
💡 Remembered your preference: Abigail + Xiaoshuang, will auto-fill next time.
   To clear preferences, say "reset preferences".
```

---

### Step 10: Guide Next Skill

```
Recommended next:
- Product material generation video Skill
- Subtitle Skill
```

---

## HeyGen API Endpoint Summary

> ⚠️ **v3 API Update**: HeyGen upgraded to v3, avatars use "group + look" two-layer structure.
> - Get avatar groups: `GET /v3/avatars`
> - Get avatar looks: `GET /v3/avatars/looks` (returns `avatar_id` for video generation)

### Basic Resources

| Function | Method | Endpoint |
|----------|--------|----------|
| Get avatar group list | GET | `https://api.heygen.com/v3/avatars` |
| Get avatar look list | GET | `https://api.heygen.com/v3/avatars/looks` |
| Get voice list | GET | `https://api.heygen.com/v3/voices` |
| Check balance | GET | `https://api.heygen.com/v2/user/remaining_quota` |

### Video Generation

| Function | Method | Endpoint |
|----------|--------|----------|
| Generate video (avatar talking) | POST | `https://api.heygen.com/v3/videos` |
| Generate video (photo talking) | POST | `https://api.heygen.com/v3/videos` |
| Query video status | GET | `https://api.heygen.com/v3/videos/{video_id}` |
| Upload portrait photo | POST | `https://upload.heygen.com/v1/talking_photo` |

### Create Custom Avatar

| Function | Method | Endpoint |
|----------|--------|----------|
| Create avatar (video/photo/text) | POST | `https://api.heygen.com/v3/avatars` |
| Query avatar status | GET | `https://api.heygen.com/v3/avatars/{group_id}` |
| Upload asset file | POST | `https://api.heygen.com/v3/assets` |

> 💡 **Related Feature**: Video Agent (intelligent video generation) is a separate feature, requires `/v3/video-agents` endpoint.

---

## Authentication

```bash
echo $API_KEY
# If not set, prompt: export API_KEY=your_Key
```

All requests include: `X-Api-Key: $API_KEY`
