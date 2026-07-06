# AI Infra Bottleneck Portal 2026-07-02

一个用于展示 AI 基础设施瓶颈研究的静态门户页面，包含首页、股票报告页面、研究记忆文件和 Vercel 静态部署配置。

## 页面入口

- 首页：`index.html`
- 股票报告：`stock-reports/`
- 研究记忆：`research-memory/`

## 内容结构

```text
.
├── index.html
├── index.md
├── vercel.json
├── portal-preview.png
├── portal-preview-final.png
├── stock-reports/
│   ├── ai-fcbga-sap-substrate-report.html
│   ├── cpo_elsfp_power_budget_report_zh.html
│   ├── hbm-route-scarcity-report.html
│   ├── hbm-test-report.html
│   ├── hv-transformer-switchgear-test-field-fat-report.html
│   ├── inp-200g-eml-cw-uhp-laser-report.html
│   ├── liquid-cooling-tcs-fws-retrofit-report.html
│   └── roce_ib_congestion_gpu_utilization_stock_report_2026-07-02.html
└── research-memory/
    ├── ai-infra-research-index.md
    ├── final-synthesis-late-public-refresh-20260701.node.yml
    └── source-public-metric-refresh-20260701.node.yml
```

> 说明：`research-memory/ai-infra-research-index.md` 保留了原始研究索引中的追溯链接；原始压缩包只包含其中部分 `.node.yml` 文件，因此部分深层研究节点链接可能不会随本仓库一起存在。

## 本地预览

```bash
python3 -m http.server 3000
```

然后打开：

```text
http://localhost:3000
```

## Vercel 部署

```bash
vercel deploy --prod
```

或者把本仓库导入 Vercel，由 Vercel 自动识别为静态站点。

## GitHub 初始化并推送

```bash
git init
git add .
git commit -m "Initial public portal"
git branch -M main
git remote add origin https://github.com/<your-username>/ai-infra-bottleneck-portal-2026-07-02.git
git push -u origin main
```
