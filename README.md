# Avatar Talking Video Skill

Quickly generate avatar talking videos based on HeyGen API. Supports platform avatars or custom avatars, single and batch generation.

---

## Directory Structure

```
avatar-video/
├── SKILL.md                     # AI execution entry: trigger, intent judgment, parameter collection, routing
├── README.md                    # This document
├── memory.md                    # User preference records (auto silent update)
├── INSTALL_FOR_AGENTS.md        # Agent installation guide
└── references/
    └── platform-specs.md        # HeyGen API specs & exception handling reference
```

---

## Interaction Flow Overview

```
Trigger
 └─ Read memory.md (historical preferences)
     └─ Negative trigger word detection
         └─ Yes → Guide to correct Skill
         └─ No → API Key check
             └─ Determine generation mode
                 ├─ Has script → Script mode
                 ├─ Has photo → Photo talking mode
                 └─ Only requirements → Guide Video Agent
                      ↓
                 Select avatar image source
                 ├─ Platform avatars → Select look
                 └─ Create custom avatar
                         ├─ From video (Digital Twin)
                         ├─ From photo (Photo Avatar)
                         └─ From text (Prompt-to-Avatar)
                                 ↓
                            Wait for training
                      ↓
                 Select voice → Core info confirm → Execute synthesis → Output results
```

---

## Core Features

| Feature | Description |
|---------|-------------|
| API Key Check | Pre-check API Key validity |
| Balance Verification | Check API credit balance before submission, show estimated cost |
| Script Generation | Auto-generate e-commerce talking scripts from product info |
| **Platform Avatars** | Select from HeyGen 500+ public avatars |
| **Custom Avatars** | Create exclusive avatar from video/photo/text |
| **Photo Talking** | Upload portrait photo to quickly generate talking video |
| AI Recommendation | Intelligently recommend avatar and voice based on script |
| Preview Selection | Avatar image/video preview, voice sample |
| Single/Batch | Support any number of scripts for batch generation |
| Retry on Failure | Support individual retry for partial batch failures |
| Usage Records | Auto-record all generation tasks for statistics |

---

## Avatar Image Sources

### Option 1: Platform Avatars (Recommended)

- HeyGen provides 500+ public avatars
- No training wait, instant use
- Support image/video preview

### Option 2: Create Custom Avatar

| Creation Method | Use Case | Training Time |
|----------------|----------|---------------|
| From video (Digital Twin) | High-fidelity reproduction of real person | Longer |
| From photo (Photo Avatar) | Quick creation, just one photo | Shorter |
| From text (Prompt-to-Avatar) | Pure virtual character, no real prototype | Medium |

---

## Usage Examples

### Using Platform Avatars

```
# Single (with script)
Help me generate a talking video with avatar Abigail, script: "Welcome to our store..."

# Single (no script, AI generates script)
Help me create a TikTok product talking video, product is YSL lipstick

# Batch (no limit)
Batch generate talking videos for these 15 scripts, use same avatar and voice as last time
```

### Creating Custom Avatar

```
# Create digital twin from video
Help me create a digital twin from this video, video link: https://...

# Create avatar from photo
Help me create an avatar from this photo, photo path: /path/to/photo.jpg

# Create virtual character from text
Help me create a virtual character: young woman, professional attire, modern office background
```

### Photo Talking

```
# Generate talking video from photo
Generate a talking video using this photo, script: "Limited time special offer today..."
```

---

## Installation

```bash
mkdir -p ~/.claude/skills
unzip avatar-video-skill.zip -d ~/.claude/skills/avatar-video
```

## Configuration

```bash
export API_KEY=your_HeyGen_API_Key
# Permanent setting
echo 'export API_KEY=your_Key' >> ~/.zshrc && source ~/.zshrc
```

---

## HeyGen API Endpoints

> ⚠️ **Upgraded to v3 API**: Avatars use "group + look" two-layer structure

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
| Query avatar status | GET | `/v3/avatars/{group_id}` |
| Upload asset file | POST | `/v3/assets` |

---

## Negative Trigger Words

Use other Skills for these scenarios:

| Trigger Word | Correct Skill |
|--------------|---------------|
| Translate, multilingual, dubbing replacement | `video-translate-skill` |
| Edit, video editing | Not supported |
| Add subtitles, subtitle generation | Subtitle Skill |
| Effects, filters | Not supported |
| One-click generate, intelligent generate | Video Agent (separate feature) |

---

## Notes

- Auto-check API credit balance before submission
- Aspect ratio only supports `16:9` (landscape) and `9:16` (portrait)
- Creating custom avatar requires waiting for training to complete
- System auto-refunds credits on generation failure

---

## Related Skills

- **video-translate-skill** - Video translation & localization
- **Subtitle Skill** - Video subtitle processing
- **Video Agent** - One-prompt intelligent video generation (separate feature)
