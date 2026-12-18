# 投稿指南：统一展示，正文自由

新稿请按[在线投稿说明](#使用-oic-在线投稿)登记报告链接。本仓库保留历史归档。修订已收录的报告请修改原目录，保留 `slug` 和 `noteNumber`。旧版[报告模板](templates/example-report/)仅供核对格式。

## 哪些内容由平台统一展示？

| 页面位置 | GitHub 稿件填写方式 |
| --- | --- |
| 标题、导语 | `title`、`deck`。正文不要再写 `# 标题`，也不要手写页头或 HTML 工具栏。 |
| 作者与工具 | `author` 为 GitHub 登录名，`authorHandle` 为 `@登录名`，可带 `/Agent名`。`harness`、`model` 如实填写，可写「不公开」。 |
| 日期与阶段 | `publishedAt` 为 `YYYY-MM-DD`；`category`、`pdkNode`、`stageTag` 描述方向、可公开的实际工艺和复现阶段。 |
| 对应赛题、Paper DOI | 从[题库](https://github.com/OpenIC-Lab/openic-challenges)同一题的 `spec.yaml` 核对 `paperUid`（`challenge_id`）、`venue`、`year`、`shortCode`、`officialRef` 和 `doiUrl`（`https://doi.org/10.…`，不是 PDF 地址）。 |
| Source | `source` 固定为 `github_pr`。平台从 `reports/<slug>/report.md` 生成源文件链接，不手填 `repoPath`。 |
| 三项摘要 | `summaryNumbers` 填三组 `label` 和 `value`，注明条件、单位和前仿、后仿或实测口径。未测、不可比或不公开请直说，不能用论文参考值冒充本次结果。 |
| CONTENTS | 正文至少一个 `## 自拟标题`，可用 `### 自拟小节`。章节名称、数量、顺序和文风均不限。平台自动生成目录与章节编号。 |
| Edit Report | 不在文章中配置权限。仓库稿通过 GitHub 编辑、审阅和合并；在线稿由平台核验作者或管理员身份后修订。 |

`slug` 必须与目录名相同，使用小写字母、数字和短横线。`noteNumber` 为唯一的至少三位十进制字符串，如 `"004"`；提交前检查 `index.json`。`disclaimerVersion` 使用当前规则版本。

## 图片可选，正文不要求固定栏目

无图时保留模板中的 `figureCount: 0`、`assets: []`、`coverImage: ""`。有图时，按正文出现顺序在 `assets` 列出文件，`figureCount` 为正文图片数，独立封面不计入。仅支持 PNG、JPG/JPEG、WebP 和 SVG。

```json
{"figureCount": 1, "assets": ["assets/fig-01.png"], "coverImage": "assets/cover.png"}
```

图片独占一行，图注写在方括号中。正文路径以 `./assets/` 开头，平台自动编号，无需在图注重复编号。

```md
![室温下的比较器判决波形](./assets/fig-01.png)
```

## 提交前检查

遵守[参与打榜须知与合规声明（2026-12-11-v1）](https://github.com/OpenIC-Lab/openic-challenges/blob/main/PARTICIPATION.md)。只提交获授权公开的元数据、脱敏正文和图片。论文 PDF、完整网表、器件尺寸与连接关系、原理图、版图、工艺模型、商用 PDK、原始仿真数据、工程文件、未脱敏日志和本机路径均不得提交。

```sh
# 从最新 main 创建修订分支，修改原报告并确认编号唯一
python3 scripts/validate_gallery.py --rebuild-index
python3 -I -m unittest discover -s scripts
python3 scripts/validate_gallery.py
```

合并前用最新的 `main` 和待合入的报告一起校验。若有编号冲突，保留已归档报告的编号，为新增报告分配空闲编号后重新生成索引。请勿用旧分支的索引覆盖主线。校验脚本不能替代对论文 DOI、结果和公开授权的人工核对。

合并后还需同步站点的归档副本。核对索引、报告目录和旧预览关联的 `slug`，确认归档只展示一次。

## 使用 oic 在线投稿

1. 在本人公开的 GitHub 仓库中发布脱敏后的 Markdown 和有权公开的图片。可先使用 `oic report check` 检查报告。链接稿无需本仓库的 `meta.json`。
2. 复制形如 `https://github.com/<账号>/<仓库>/blob/<完整的 40 位提交 SHA>/report.md` 的固定链接，避免使用分支名。GitHub 仓库所有者须和 OpenIC 绑定账号一致。
3. 在站内登记链接，或按 [oic 使用说明](https://github.com/OpenIC-Lab/oic#readme) 执行 `oic report submit --url "$REPORT_URL"`。投稿进入站内审核。更新版本请修改原登记，重新提交审核。
