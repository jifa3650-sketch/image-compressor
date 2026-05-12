# Image Compressor

免费在线图片压缩器，支持 JPEG、PNG、WebP、HEIC 格式批量压缩。

## 技术栈

- 纯前端静态应用（无需构建）
- PWA 支持（Service Worker）
- 多语言支持（zh-CN, en, ja, ko）
- Vercel 部署

## 项目文件

| 文件 | 说明 |
|------|------|
| `index.html` | 主应用文件 |
| `manifest.json` | PWA 清单 |
| `sw.js` | Service Worker |
| `vercel.json` | Vercel 配置 |
| `CLAUDE.md` | 本文件 |
| `PRD_v2.6.md` | 产品需求文档 |
| `QA_Review_v2.6.md` | QA 评审报告 |
| `Tech_Review_v2.6.md` | 技术评审报告 |
| `Development_Plan_v1.0.md` | 开发计划与排期（10轮迭代规划） |

## 部署

推送到 GitHub 后 Vercel 会自动部署。访问：https://image-compressor-kappa-pearl.vercel.app/