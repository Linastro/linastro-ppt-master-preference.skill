# 医学科研 PPT 制作偏好

[English](README.md) | **简体中文**

将胸外科医生的科研 PPT 偏好用于胸外科和医疗 AI 的答辩、基金汇报、课题启动和实践分享。

## 安装

运行命令后，按提示选择要安装到的智能体。技能所需的配套工具见下方说明。

```bash
npx skills add https://github.com/Linastro/linastro-ppt-master-preference.skill --skill linastro-ppt-master-preference
```

## 使用技能

配合 ppt-master 使用。提供汇报目的、听众、时长和素材，改稿时附上最新版 PPT。技能覆盖叙事主线、证据配图、完整截图、讲稿及批注复核。

```text
$linastro-ppt-master-preference 按我的科研 PPT 偏好修订这份底稿，并落实最新版里的批注。
```

完整流程见 [SKILL.md](SKILL.md)。
