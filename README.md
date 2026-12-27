# Hi, I'm Elaistra 👋

专注于 **AIGC 内容生产工作流**、**视频 / 3D 自动化质检** 与 **轻量命令行工具开发**。  
偏好把重复易错的制作环节沉淀成纯离线、可复用、零玄学的自动化脚本与静态安检工具。

---

## 🛠️ 开源工具 / Featured Projects

想直接在浏览器里用？[个人工具箱](https://elaistra.github.io/)可以压缩图片、转换格式和暂存草稿，也能[发起屏幕共享](https://elaistra.github.io/share/)。[查看网站源码](https://github.com/Elaistra/Elaistra.github.io)

| 项目 | 一句话说明 | 技术特点 |
| :--- | :--- | :--- |
| **[agent-skill-router](https://github.com/Elaistra/agent-skill-router)** ([中文上手](https://github.com/Elaistra/agent-skill-router/blob/main/README.zh-CN.md)) | 只在任务匹配时提醒 AI 读取对应的本地技能 | Node.js 免装第三方依赖，支持中英文讨论识别、会话去重和单轮提醒上限 |
| **[md-kb-guard](https://github.com/Elaistra/md-kb-guard)** ([中文上手](https://github.com/Elaistra/md-kb-guard/blob/main/README.zh-CN.md)) | 检查笔记里的失效链接，移动文件时预览并更新引用 | Python 标准库，支持标题锚点、历史基线和 Git 提交前检查 |
| **[memory-hygiene](https://github.com/Elaistra/memory-hygiene)** ([在线体验](https://elaistra.github.io/memory-hygiene/)) | AI 记忆库与规则体检仪（面向 `CLAUDE.md` / `AGENTS.md` / Obsidian AI 笔记） | 零依赖 Python CLI + **100% 本地浏览器拖放网页版（零上传、中英双语）** · 拦住状态污染、补丁空纸条、超期未核对与死链 |
| **[video-qc](https://github.com/Elaistra/video-qc)** | 本地视频自动化质检与抽帧接触表工具（面向短视频、CG/MMD 成片、AIGC 批量验收） | Python + FFmpeg/FFprobe · 逐帧检测黑屏/闪烁/冻帧/跳帧、CFR/VFR、LUFS/真峰值/削波与音画时长差 |
| **[mmd-preflight](https://github.com/Elaistra/mmd-preflight)** | 原生 MMD + Ray-MMD 渲前静态安检器 | 零第三方依赖 Python 3.12+ · 离线解析 PMM/EMM/PMX/VMD/Ray 宏，一键拦截缺图、漏绑、抗锯齿误配与开头静音 |
| **[delta-harmonica](https://github.com/Elaistra/delta-harmonica)** | 自动化口琴演奏工具与社区 MIDI 资源支持 | 桌面自动化辅助工具 |

### 效果预览（`memory-hygiene` 零服务器本地网页版）

<p align="center">
  <a href="https://elaistra.github.io/memory-hygiene/">
    <img src="https://raw.githubusercontent.com/Elaistra/memory-hygiene/main/docs/preview.png" alt="memory-hygiene offline web app" width="760" />
  </a>
</p>

### 效果预览（`video-qc` 自动生成抽帧接触表）

<p align="center">
  <img src="https://raw.githubusercontent.com/Elaistra/video-qc/main/docs/demo_contact_sheet.jpg" alt="video-qc contact sheet demo" width="760" />
</p>

---

## ⚙️ 常用技术与工作流方向

- **视频与 3D 自动化**：Python 命令行工具、FFmpeg / FFprobe 批处理、MMD + Ray-MMD 工程解析与渲染管线、RIFE 补帧
- **AIGC 工业化控质**：多模态生图一致性控制（双参考图锁景 + 控制变量消融实验）、自动化质量门禁与多 Agent 异步任务编排
- **开发偏好**：能用标准库就不堆重依赖、优先离线可复现、用自动质检替代肉眼抽查

---

> 个人开源项目随缘更新，欢迎在对应仓库提 Issue 或 PR。
