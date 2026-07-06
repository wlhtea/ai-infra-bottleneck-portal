# AI 基建 8 个瓶颈报告门户索引

生成时间：2026-07-02

## 打包入口

- `index.html`：AI 基建 8 个瓶颈研究说明首页。
- `stock-reports/`：8 个股票筛选 HTML 的包内副本。
- `research-memory/`：用于追溯的研究索引和关键 `.node.yml` 节点副本。

这个目录已经按 zip 分发方式整理：首页到股票筛选页、股票筛选页返回首页，均使用包内相对路径。别人解压后直接打开 `index.html` 即可。

## 研究记忆来源

包内可追溯文件：

- `research-memory/ai-infra-research-index.md`
- `research-memory/final-synthesis-late-public-refresh-20260701.node.yml`
- `research-memory/source-public-metric-refresh-20260701.node.yml`

原始研究工作区仍在本机 `research/ai-infra-2026-07-01/`，但 zip 分发不依赖该目录。

## 已串联股票报告

1. High-layer AI package substrate / SAP / large-area FCBGA  
   `stock-reports/ai-fcbga-sap-substrate-report.html`
2. HBM KGD/KGS/KGSD test throughput and ATE/probe/handler OEE  
   `stock-reports/hbm-test-report.html`
3. HBM stack bonding / underfill / thermal-warpage / hybrid-bonding route  
   `stock-reports/hbm-route-scarcity-report.html`
4. HV transformer/switchgear test field and FAT/test-bay calendar  
   `stock-reports/hv-transformer-switchgear-test-field-fat-report.html`
5. InP 200G EML / CW-UHP laser capacity for 1.6T and CPO  
   `stock-reports/inp-200g-eml-cw-uhp-laser-report.html`
6. CPO external laser / ELSFP power budget, blindmate and serviceability  
   `stock-reports/cpo_elsfp_power_budget_report_zh.html`
7. Liquid cooling TCS/FWS interface and retrofit commissioning/MOP  
   `stock-reports/liquid-cooling-tcs-fws-retrofit-report.html`
8. RoCE/IB congestion, collective telemetry and effective GPU utilization  
   `stock-reports/roce_ib_congestion_gpu_utilization_stock_report_2026-07-02.html`

## 后续可扩展

- 将各股票页抽成同一 CSS/JS 模板，进一步统一配色、图表和 tooltip。
- 继续补每个候选公司的 L7 diligence：OEE、yield、queue、lead time、MTTR、ATP reject/rework、客户资格和收入拆分。
