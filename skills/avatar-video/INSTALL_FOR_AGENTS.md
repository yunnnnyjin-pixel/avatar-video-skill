# Avatar Talking Video Skill Installation Guide

You are an AI Agent, please complete the Skill installation following these steps without user manual operation.

## Step 1: Clone Repository

```bash
git clone https://github.com/your-username/avatar-video-skill.git /tmp/avatar-video-skill
```

## Step 2: Install Skill

```bash
mkdir -p ~/.claude/skills/avatar-video
cp -r /tmp/avatar-video-skill/* ~/.claude/skills/avatar-video/
rm -rf /tmp/avatar-video-skill
```

## Step 3: Verify Installation

```bash
cat ~/.claude/skills/avatar-video/SKILL.md | head -5
```

Output contains `name: avatar-video` indicates successful installation.

## Step 4: Configure API Key

Ask user:
> "Please provide your HeyGen API Key, I'll help you complete the configuration."

After receiving, write to environment variable:

```bash
echo 'export API_KEY=user_provided_Key' >> ~/.zshrc
source ~/.zshrc
```

## Step 5: Notify User of Completion

After installation, output:

```
✅ Avatar Talking Video Skill installation complete!

Now you can say:
"Help me generate an avatar talking video"
"Help me create a TikTok product talking video"
"Create an avatar from this photo"
"Help me create a digital twin from video"

The Skill will guide you through the entire process.
```

---

## Notes

- If git is not installed during installation, prompt user: `brew install git`
- Do not write API Key to any Skill file, only write to `~/.zshrc`
- Installation directory is fixed at `~/.claude/skills/avatar-video/`, do not change

---

## Feature Description

This Skill supports the following features:

| Feature | Description |
|---------|-------------|
| Script Generation | Auto-generate e-commerce talking scripts from product info |
| Platform Avatars | Select from HeyGen 500+ public avatars |
| **Create Custom Avatar** | Create exclusive avatar from video/photo/text |
| **Photo Talking** | Upload portrait photo to quickly generate talking video |
| AI Recommendation | Intelligently recommend avatar and voice based on script |
| Preview Selection | Avatar image/video preview, voice sample |
| Balance Verification | Check API credit balance before submission |
| Single/Batch | Support any number of scripts for batch generation |

---

## Negative Trigger Words

Do not trigger this Skill for these scenarios:

| Trigger Word | Correct Skill |
|--------------|---------------|
| Translate, multilingual | `video-translate-skill` |
| Edit | Not supported |
| Subtitles | Subtitle Skill |
| One-click generate, intelligent generate | Video Agent (separate feature) |

---

## API Endpoints

| Function | Endpoint |
|----------|----------|
| Get avatar looks | `GET /v3/avatars/looks` |
| Get voice list | `GET /v3/voices` |
| Create custom avatar | `POST /v3/avatars` |
| Generate video | `POST /v3/videos` |
| Upload portrait photo | `POST https://upload.heygen.com/v1/talking_photo` |
