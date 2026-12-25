# PR 图片托管 · 请勿删除 pr-assets/antigravity-steps 分支

> [!WARNING]
> **请长期保留此分支及其提交历史。** 即使相关 PR 已合并或关闭，也请勿删除此分支、强制推送或重写历史。这样可以让历史 PR 中的截图持续可用。
>
> **Do not delete this branch, even after the PR is closed or merged.** It hosts screenshots embedded in upstream pull requests. Deleting the branch or rewriting its history may break those links.

本分支专门为 [BytePioneer-AI/codex-host](https://github.com/BytePioneer-AI/codex-host) 的 PR 托管脱敏演示图。它与源码分支独立，无需合并到 `main` 或跟随上游同步。

## 图片索引

| 用途 | 演示图 |
| --- | --- |
| [上游 PR #2980](https://github.com/BytePioneer-AI/codex-host/pull/2980) · Antigravity 会话中的 `update_steps` 步骤显示 | [修复前](antigravity-steps/before.png) · [修复后](antigravity-steps/after.png) · [窄屏深色模式](antigravity-steps/after-mobile.png) |

## 后续维护

- 添加新演示时使用独立目录，提交前检查图片中是否包含账号、路径、令牌或私有项目内容。
- 在 PR 正文中使用固定提交 SHA 的图片链接。更新演示时追加提交，并按需更新对应 PR 的链接。
- 清理已合并的功能分支时，保留 `pr-assets/antigravity-steps` 和已有图片。
