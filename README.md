# Medical Research Presentation Preferences

**English** | [简体中文](README.zh-CN.md)

Applies a thoracic surgeon’s presentation preferences to thoracic surgery and medical AI slides, including research defenses, grant presentations, project kickoffs, and practice-sharing talks.

## Install

Run the command and select your agent when prompted. The skill’s workflow dependencies are listed below.

```bash
npx skills add https://github.com/Linastro/linastro-ppt-master-preference.skill --skill linastro-ppt-master-preference
```

## Use the skill

Use with ppt-master. Provide the talk purpose, audience, available time, source materials, and the latest slide draft if applicable. The skill covers narrative structure, evidence on slides, full screenshots, speaker notes, and revision checks.

```text
$linastro-ppt-master-preference Apply my presentation preferences to this draft and incorporate the latest slide comments.
```

See [SKILL.md](SKILL.md) for the full workflow.
