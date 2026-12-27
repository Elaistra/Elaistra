# Hi, I'm Elaistra 👋

专注于 **AIGC 内容生产工作流**、**视频 / 3D 自动化质检** 与 **轻量命令行工具开发**。  
偏好把重复易错的制作环节沉淀成纯离线、可复用、零玄学的自动化脚本与静态安检工具。

---

## 🛠️ 开源工具 / Featured Projects

[个人工具箱](https://elaistra.github.io/) · [粘贴截图压缩或转格式](https://elaistra.github.io/#tool-compress) · [随手记草稿](https://elaistra.github.io/#tool-draft) · [共享屏幕或加入观看](https://elaistra.github.io/share/) · [网站源码](https://github.com/Elaistra/Elaistra.github.io)

| 想做什么 | 项目 | 直接上手 |
| :--- | :--- | :--- |
| 查 `AGENTS.md`、`CLAUDE.md` 和笔记里的过期记录、死链 | [memory-hygiene](https://github.com/Elaistra/memory-hygiene) | [打开网页版](https://elaistra.github.io/memory-hygiene/)，文件在本机检查 |
| 批量查成片的黑屏、闪帧和静音，按时间码回看 | [video-qc](https://github.com/Elaistra/video-qc) | [拖入多个视频或生成汇总](https://github.com/Elaistra/video-qc/blob/main/README.md#快速上手) |
| MMD 开渲前，查当前场景的缺图、漏绑和 Ray 设置 | [mmd-preflight](https://github.com/Elaistra/mmd-preflight) | [指定 PMM 或 EMM 文件](https://github.com/Elaistra/mmd-preflight/blob/main/README.md#快速上手) |
| 让 AI 按任务匹配本地技能，查看规则入选或跳过的原因 | [agent-skill-router](https://github.com/Elaistra/agent-skill-router) | [用示例试跑 `--explain`](https://github.com/Elaistra/agent-skill-router/blob/main/README.zh-CN.md#30-秒快速上手免安装) |
| 只看这次新增的 Markdown 坏链，移动笔记前预览引用变化 | [md-kb-guard](https://github.com/Elaistra/md-kb-guard) | [建立基线并筛选新增错误](https://github.com/Elaistra/md-kb-guard/blob/main/README.zh-CN.md#30-秒快速上手免安装) |
| 管理口琴曲库，按文件名搜收藏、找出失效记录 | [delta-harmonica](https://github.com/Elaistra/delta-harmonica) | [收藏夹用法](https://github.com/Elaistra/delta-harmonica/blob/main/README.md#曲库管理)（搜索需新版源码） |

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
