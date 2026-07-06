# AI 基建瓶颈拆解索引

## Run State
| field | value |
|---|---|
| theme | AI infrastructure |
| run_id | ai-infra-2026-07-01 |
| status | public_metric_refresh_synthesized |
| current_stage | 08-final-ranking / public metric refresh synthesis |
| next_packet | company-diligence-metric-collection-if-requested |
| subagent_status | true subagents attempted; L6 evidence miners completed for HBM, substrate/power/optics, and liquid/network; Exa 429 handled with web_search/official-source fallback |
| tree | [tree.json](./tree.json) |
| latest_tree_op | op-20260701-092 |

## Research Question
AI 基建扩张时，产业链真正先断在哪里？本轮先排瓶颈层级和 diligence 前置条件，不做买卖建议。



## Public Metric Refresh Pass
| field | value |
|---|---|
| status | public_metric_refresh_synthesized |
| timestamp | 2026-07-01T23:05:00+08:00 |
| search path | agent-reach doctor + Exa MCP + web/official-source fallback + 3 sub-agent packets |
| source ledger | [source-public-metric-refresh-20260701.node.yml](./04-source-ledger/source-public-metric-refresh-20260701.node.yml) |
| final synthesis | [final-synthesis-late-public-refresh-20260701.node.yml](./08-final-ranking/final-synthesis-late-public-refresh-20260701.node.yml) |
| latest_tree_op | op-20260701-092 |

### Public Refresh Findings
| target | evidence added | remaining proof |
|---|---|---|
| l5-hbm-kgd-kgs-test-throughput | Teradyne/Advantest/FormFactor/SWTest now support KGSD/post-singulated test, pin/power/site parallelism and WLBI throughput pressure. | cycle time by insertion, ATE OEE, WLBI dwell, handler utilization, escape/retest rate |
| l5-hbm-stack-bonding-underfill-thermal-warpage | MR-MUF, TC-NCF and hybrid bonding evidence supports heat/warpage/thermal resistance as real route-specific gates. | 12H/16H yield, underfill void pareto, hybrid-bonding defect density, thermal genealogy |
| l5-high-layer-ai-package-substrate | Ibiden primary evidence keeps SAP/high-layer substrate as strongest locked L5; capex relief is long-cycle. | SAP utilization, large FCBGA reject, customer allocation/LTA/prepayment |
| l5-hv-test-field-capacity | DOE adds partial duration/test-bed proof: LPT testing can take about a week and OEMs often have one or two test beds. | test-bay utilization, queue days, FAT witness calendar, retest probability |
| l5-inp-eml-cw-laser-supply | Lumentum/Coherent OFC 2026 evidence strengthens InP/EML/CW as wafer/laser/chip capacity gate. | 200G EML lead time/allocation, burn-in yield, reliability-screen capacity, InP epi yield |
| l5-cpo-external-laser-elsfp | OIF ELSFP/3.2T CPO evidence makes optical power budget, blindmate and CMIS/serviceability explicit. | platform optical margin, insertion-loss drift, field MTTR, CMIS interop pass rate |
| l5-retrofit-commissioning-labor-mop | OCP/ASHRAE/Uptime/DCD/Vertiv support MOP/ATP/live retrofit commissioning as deployment gate. | CxP/IST backlog, MOP approval cycle, change window scarcity, ATP reject/rework |
| l5-facility-water-loop-tcs-fws-interface | OCP supports TCS/FWS demarcation, flushing, filtration, water chemistry and flow/delta-T headroom. | FWS headroom, flush pass rate, particle trend, water chemistry incidents |
| l5-roce-ib-congestion-collective-telemetry | Meta/Alibaba/MRC/RECC/PC4 support effective-capacity gate through utilization/tail-latency/telemetry. | telemetry MTTR, root-cause coverage, INT/PFC production share, SHARP/SAT contention |

### New Non-Duplicative L7 Nodes
| node_id | parent | metric needed | path |
|---|---|---|---|
| l7-hbm-ate-site-parallelism-oee | l6-hbm-ate-pin-power-parallelism | high-pin-count configuration utilization, site cloning efficiency, touchdown efficiency, OEE and queue time | [node](./03-recursive-decomposition/l7-hbm-ate-site-parallelism-oee.node.yml) |
| l7-elsfp-cmis-alarm-rma-interoperability | l6-elsfp-cmis-control-telemetry | cross-vendor CMIS power advertisement, alarm handling, firmware update, host integration and RMA workflow pass rate | [node](./03-recursive-decomposition/l7-elsfp-cmis-alarm-rma-interoperability.node.yml) |
| l7-pfc-watchdog-buffer-alarm-root-cause | l6-telemetry-int-pfc-provenance-diagnosis | PFC watchdog, buffer alarm, OOS/LAT/link-flap events mapped to collective step, job impact and root-cause closure | [node](./03-recursive-decomposition/l7-pfc-watchdog-buffer-alarm-root-cause.node.yml) |

### Updated Top Bottleneck Layers
1. High-layer AI package substrate / SAP / large-area FCBGA
2. HBM KGD/KGS/KGSD test throughput and ATE/probe/handler OEE
3. HBM stack bonding / underfill / thermal-warpage / hybrid-bonding route
4. HV transformer/switchgear test field and FAT/test-bay calendar
5. InP 200G EML / CW-UHP laser capacity for 1.6T and CPO
6. CPO external laser / ELSFP power budget, blindmate and serviceability
7. Liquid cooling TCS/FWS interface and retrofit commissioning/MOP
8. RoCE/IB congestion, collective telemetry and effective GPU utilization

### Company Diligence Gate
任何公司深挖必须先绑定到一个 L6/L7 节点，并拿到 utilization/OEE、yield/retest、lead time/allocation、backlog/prepayment、field failure/MTTR、ATP reject/rework 或 customer qualification/AVL 之一；否则仍是主题受益，不是瓶颈捕获。

## Late Evidence Top-Up Pass
| field | value |
|---|---|
| status | evidence_topup_l6_expansion_pass |
| timestamp | 2026-07-01T22:20:00+08:00 |
| search path | Exa MCP plus web_search/official-source fallback |
| source ledger | [source-late-evidence-topup-20260701.node.yml](./04-source-ledger/source-late-evidence-topup-20260701.node.yml) |
| judgment node | [evidence-gap-closure-late-topup-20260701.node.yml](./08-final-ranking/evidence-gap-closure-late-topup-20260701.node.yml) |
| latest_tree_op | op-20260701-076 |

### Evidence Top-Up Findings
| target | updated judgment | remaining hard proof |
|---|---|---|
| l5-hbm-kgd-kgs-test-throughput | 更精确地收敛为 shift-left KGD/KGSD throughput、post-singulated handler、thermal/probe/cost-of-test。 | KGS/KGSD recipe coverage、cycle time、cost-of-test、escape/retest rate。 |
| l5-hbm-stack-bonding-underfill-thermal-warpage | 应按 TC-NCF、MR-MUF、hybrid bonding 和 high-stack thermal limit 拆；新增 2 个 L6 机制节点。 | 12H/16H yield、hybrid bonding defect density、thermal-resistance genealogy。 |
| l5-high-layer-ai-package-substrate | Ibiden/Ajinomoto/TSMC 证据继续支持 locked true bottleneck；ABF 新供给偏长期。 | SAP utilization、large-area FCBGA reject、customer allocation/prepayment。 |
| l5-hv-test-field-capacity | DOE/实验室证据证明 HV/FAT test 是高壁垒必要资产；独立瓶颈仍需 queue 数据。 | test-bay utilization、FAT witness calendar、retest loop。 |
| l5-inp-eml-cw-laser-supply | 拆出近端 200G EML for 1.6T；CW/UHP/ELSFP 是 SiPh/CPO 路线的迁移瓶颈。 | 200G EML yield/lead time、InP epi/burn-in、UHP/CW allocation。 |
| l5-cpo-external-laser-elsfp | OIF/CMIS/产品证据强；真正断点是 optical power budget、blindmate loss、field serviceability。 | ELSFP MTTR、blindmate insertion-loss drift、CPO attach/field failures。 |
| l5-retrofit-commissioning-labor-mop | OCP/Uptime/IST 支撑 MOP/commissioning gate；劳动力短缺仍需原始 workforce/project data。 | CxP/IST staffing、MOP approval cycle、ATP reject/rework。 |
| l5-facility-water-loop-tcs-fws-interface | OCP TCS/FWS 证据很强，瓶颈在 flushing/filtration/water chemistry/CDU boundary acceptance。 | FWS headroom、flush pass rate、particle trend、water chemistry incidents。 |
| l5-roce-ib-congestion-collective-telemetry | 继续保持 near_bottleneck；新增 telemetry diagnosis 与 SHARP offload 机制节点。 | customer utilization lift、MTTR impact、UEC/MRC/SHARP adoption beyond lead hyperscalers。 |

### New L6 Mechanism Nodes
| node_id | parent | why added | path |
|---|---|---|---|
| l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget | l5-hbm-stack-bonding-underfill-thermal-warpage | Hybrid bonding is the route-around for high-stack HBM but introduces its own particle, void, plasma, temporary-carrier and Cu-interface process gates. | [l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget.node.yml](./03-recursive-decomposition/l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget.node.yml) |
| l6-hbm-high-stack-thermal-resistance-refresh-limit | l5-hbm-stack-bonding-underfill-thermal-warpage | Higher HBM stack height raises vertical thermal resistance and can force refresh/reliability guardbands even when bonding succeeds. | [l6-hbm-high-stack-thermal-resistance-refresh-limit.node.yml](./03-recursive-decomposition/l6-hbm-high-stack-thermal-resistance-refresh-limit.node.yml) |
| l6-200g-eml-for-1p6t | l5-inp-eml-cw-laser-supply | Near-term 1.6T optical module ramp depends on qualified 200G-per-lane InP EML supply, not only aggregate EML capacity. | [l6-200g-eml-for-1p6t.node.yml](./03-recursive-decomposition/l6-200g-eml-for-1p6t.node.yml) |
| l6-elsfp-optical-power-budget-routing-loss | l5-cpo-external-laser-elsfp | ELSFP usefulness is decided by usable optical power after split ratios, connector loss, routing loss and temperature derating. | [l6-elsfp-optical-power-budget-routing-loss.node.yml](./03-recursive-decomposition/l6-elsfp-optical-power-budget-routing-loss.node.yml) |
| l6-telemetry-int-pfc-provenance-diagnosis | l5-roce-ib-congestion-collective-telemetry | AI network telemetry is becoming a control and diagnosis loop: INT, PFC provenance, OOS/LAT/link-flap and collective-step correlation reduce invisible job failures. | [l6-telemetry-int-pfc-provenance-diagnosis.node.yml](./03-recursive-decomposition/l6-telemetry-int-pfc-provenance-diagnosis.node.yml) |
| l6-ib-sharp-nccl-network-offload | l5-roce-ib-congestion-collective-telemetry | InfiniBand/NVIDIA SHARP can offload some collective operations into the network, but benefits are topology, HCA, rail and aggregation-resource dependent. | [l6-ib-sharp-nccl-network-offload.node.yml](./03-recursive-decomposition/l6-ib-sharp-nccl-network-offload.node.yml) |
| l6-qualified-cxp-ist-labor | l5-retrofit-commissioning-labor-mop | Liquid-cooled retrofit throughput can be gated by qualified commissioning authorities and integrated-systems-test teams, especially in live data centers. | [l6-qualified-cxp-ist-labor.node.yml](./03-recursive-decomposition/l6-qualified-cxp-ist-labor.node.yml) |
| l6-live-site-mop-authoring-approval | l5-retrofit-commissioning-labor-mop | Retrofit work in live AI data centers depends on approved step-by-step MOPs, exit plans, operations staffing and outage windows. | [l6-live-site-mop-authoring-approval.node.yml](./03-recursive-decomposition/l6-live-site-mop-authoring-approval.node.yml) |
| l6-high-power-short-circuit-lab-capacity | l5-hv-test-field-capacity | Switchgear and high-power electrical equipment may require short-circuit/interruption lab capacity separate from transformer impulse/dielectric test slots. | [l6-high-power-short-circuit-lab-capacity.node.yml](./03-recursive-decomposition/l6-high-power-short-circuit-lab-capacity.node.yml) |


## Late L7 Metric Targets
| field | value |
|---|---|
| status | late_l7_metric_targets_created |
| timestamp | 2026-07-01T22:45:00+08:00 |
| new_l7_nodes | 18 |
| latest_tree_op | op-20260701-086 |
| purpose | convert late-added L6 mechanism nodes into company-diligence proof gates |

| node_id | parent | metric needed | status | path |
|---|---|---|---|---|
| l7-hbm-hybrid-bonding-defect-density-yield | l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget | particle/void defect density, bonded-pair yield and customer-qualified share by HBM stack height | blocked | [node](./03-recursive-decomposition/l7-hbm-hybrid-bonding-defect-density-yield.node.yml) |
| l7-hbm-hybrid-bonding-throughput-cost-per-stack | l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget | bonding throughput, rework/scrap cost and cost per qualified HBM stack versus MR-MUF/TC-NCF | blocked | [node](./03-recursive-decomposition/l7-hbm-hybrid-bonding-throughput-cost-per-stack.node.yml) |
| l7-hbm-stack-thermal-resistance-refresh-guardband | l6-hbm-high-stack-thermal-resistance-refresh-limit | vertical thermal resistance distribution and refresh/thermal guardband impact by stack height and workload | blocked | [node](./03-recursive-decomposition/l7-hbm-stack-thermal-resistance-refresh-guardband.node.yml) |
| l7-hbm-high-stack-thermal-failure-throttle-pareto | l6-hbm-high-stack-thermal-resistance-refresh-limit | field/lab pareto of thermal throttling, retention failures or reliability escapes tied to high-stack HBM | blocked | [node](./03-recursive-decomposition/l7-hbm-high-stack-thermal-failure-throttle-pareto.node.yml) |
| l7-200g-eml-qualified-leadtime-allocation | l6-200g-eml-for-1p6t | qualified 200G EML lead time, allocation and hyperscaler/customer qualification share for 1.6T modules | blocked | [node](./03-recursive-decomposition/l7-200g-eml-qualified-leadtime-allocation.node.yml) |
| l7-200g-eml-burnin-yield-field-failure | l6-200g-eml-for-1p6t | burn-in yield, reliability-screen capacity and early field failure rate for 200G EML die/modules | blocked | [node](./03-recursive-decomposition/l7-200g-eml-burnin-yield-field-failure.node.yml) |
| l7-elsfp-power-budget-margin-by-platform | l6-elsfp-optical-power-budget-routing-loss | optical power margin after split ratio, routing loss, blindmate connector loss and temperature derating by CPO platform | blocked | [node](./03-recursive-decomposition/l7-elsfp-power-budget-margin-by-platform.node.yml) |
| l7-elsfp-routing-split-connector-loss-drift | l6-elsfp-optical-power-budget-routing-loss | insertion-loss drift and cycle failure across blindmate connectors, fiber routing and splitter paths | blocked | [node](./03-recursive-decomposition/l7-elsfp-routing-split-connector-loss-drift.node.yml) |
| l7-telemetry-mttr-root-cause-coverage | l6-telemetry-int-pfc-provenance-diagnosis | MTTR reduction and root-cause coverage for job-facing network failures using NIC/switch/GPU/NCCL telemetry | blocked | [node](./03-recursive-decomposition/l7-telemetry-mttr-root-cause-coverage.node.yml) |
| l7-int-pfc-provenance-production-deployment | l6-telemetry-int-pfc-provenance-diagnosis | production deployment share and overhead of INT/PFC provenance or equivalent telemetry in AI training fabrics | blocked | [node](./03-recursive-decomposition/l7-int-pfc-provenance-production-deployment.node.yml) |
| l7-sharp-nccl-benefit-by-collective-type | l6-ib-sharp-nccl-network-offload | measured JCT/utilization benefit from SHARP/NCCL offload by allreduce, reduce-scatter, allgather and all-to-all workload | blocked | [node](./03-recursive-decomposition/l7-sharp-nccl-benefit-by-collective-type.node.yml) |
| l7-sharp-sat-flow-resource-utilization | l6-ib-sharp-nccl-network-offload | SAT/aggregation-flow resource utilization, contention and topology limits in production IB/NCCL clusters | blocked | [node](./03-recursive-decomposition/l7-sharp-sat-flow-resource-utilization.node.yml) |
| l7-cxp-ist-crew-utilization-backlog | l6-qualified-cxp-ist-labor | qualified commissioning authority/IST crew utilization, backlog and staffing lead time by data-center region | blocked | [node](./03-recursive-decomposition/l7-cxp-ist-crew-utilization-backlog.node.yml) |
| l7-commissioning-atp-reject-rework-by-crew | l6-qualified-cxp-ist-labor | ATP first-pass rate, reject/rework causes and correlation to crew experience/vendor-rep availability | blocked | [node](./03-recursive-decomposition/l7-commissioning-atp-reject-rework-by-crew.node.yml) |
| l7-mop-approval-cycle-time-change-window | l6-live-site-mop-authoring-approval | MOP authoring/review/approval cycle time and available live-site change windows for liquid retrofit work | blocked | [node](./03-recursive-decomposition/l7-mop-approval-cycle-time-change-window.node.yml) |
| l7-live-site-mop-failure-rework-incidents | l6-live-site-mop-authoring-approval | incident/rework rate from failed or interrupted live-site MOP execution during cooling/power retrofit | blocked | [node](./03-recursive-decomposition/l7-live-site-mop-failure-rework-incidents.node.yml) |
| l7-short-circuit-lab-queue-by-equipment-class | l6-high-power-short-circuit-lab-capacity | queue duration and slot allocation for high-power short-circuit labs by switchgear/transformer equipment class | blocked | [node](./03-recursive-decomposition/l7-short-circuit-lab-queue-by-equipment-class.node.yml) |
| l7-switchgear-type-test-retest-cycle-time | l6-high-power-short-circuit-lab-capacity | type-test duration, failure/retest probability and report/certification cycle time for MV/HV switchgear | blocked | [node](./03-recursive-decomposition/l7-switchgear-type-test-retest-cycle-time.node.yml) |

## L7 Proof Target Pass
| field | value |
|---|---|
| status | completed_l7_proof_target_pass |
| timestamp | 2026-07-01T21:05:00+08:00 |
| new_l7_nodes | 38 |
| latest_tree_op | op-20260701-068 |
| purpose | turn L6 bottlenecks into metric-level diligence gates before company work |

### L7 Proof Target Summary
| node_id | parent | proof target | status | evidence | path |
|---|---|---|---|---|---|
| l7-hbm-kgs-recipe-coverage-by-customer | l6-hbm-test-insertion-recipe-complexity | 客户/产品 specific KGS/KGSD 覆盖矩阵和 guardband 差异 | blocked | missing | [node](./03-recursive-decomposition/l7-hbm-kgs-recipe-coverage-by-customer.node.yml) |
| l7-hbm-test-cycle-time-cost-of-test | l6-hbm-test-insertion-recipe-complexity | 每个 insertion 的 cycle time、touchdown efficiency、retest rate 和 cost-of-test | blocked | missing | [node](./03-recursive-decomposition/l7-hbm-test-cycle-time-cost-of-test.node.yml) |
| l7-post-dicing-escape-retest-rate | l6-hbm-post-singulated-stack-test-handler | post-dicing defects that escape wafer-level KGS and force retest/screening | blocked | missing | [node](./03-recursive-decomposition/l7-post-dicing-escape-retest-rate.node.yml) |
| l7-die-carrier-handler-thermal-utilization | l6-hbm-post-singulated-stack-test-handler | die carrier inventory, thermal handler site utilization and hot/cold soak time | blocked | missing | [node](./03-recursive-decomposition/l7-die-carrier-handler-thermal-utilization.node.yml) |
| l7-probe-card-leadtime-allocation | l6-hbm-probe-alignment-thermal-drift | fine-pitch HBM probe-card build queue and customer allocation | blocked | missing | [node](./03-recursive-decomposition/l7-probe-card-leadtime-allocation.node.yml) |
| l7-probe-pad-damage-retest-pareto | l6-hbm-probe-alignment-thermal-drift | thermal/mechanical contact drift causing pad damage, retest or false fail | blocked | missing | [node](./03-recursive-decomposition/l7-probe-pad-damage-retest-pareto.node.yml) |
| l7-underfill-void-defect-pareto | l6-underfill-void-and-thermal-path-metrology | void location/size distribution that maps to stack scrap or latent thermal failures | blocked | missing | [node](./03-recursive-decomposition/l7-underfill-void-defect-pareto.node.yml) |
| l7-thermal-resistance-genealogy-correlation | l6-underfill-void-and-thermal-path-metrology | vertical thermal resistance tied back to mold flow, filler, bonding and lot genealogy | blocked | missing | [node](./03-recursive-decomposition/l7-thermal-resistance-genealogy-correlation.node.yml) |
| l7-16hi-qualified-share-by-customer | l6-16hi-stack-height-warpage-jedec-window | 16H HBM4/HBM4E share that is actually customer-qualified, not merely developed | blocked | missing | [node](./03-recursive-decomposition/l7-16hi-qualified-share-by-customer.node.yml) |
| l7-stack-height-warpage-reject-window | l6-16hi-stack-height-warpage-jedec-window | height/warpage distributions versus JEDEC/package/customer accept windows | blocked | missing | [node](./03-recursive-decomposition/l7-stack-height-warpage-reject-window.node.yml) |
| l7-sap-tool-utilization-layer-count | l6-sap-capacity-load-per-substrate | SAP exposure/plating/develop/etch utilization by layer count and line/space | blocked | missing | [node](./03-recursive-decomposition/l7-sap-tool-utilization-layer-count.node.yml) |
| l7-sap-cycle-time-per-substrate-area | l6-sap-capacity-load-per-substrate | area-adjusted process hours per high-end AI substrate | blocked | missing | [node](./03-recursive-decomposition/l7-sap-cycle-time-per-substrate-area.node.yml) |
| l7-large-fcbga-coplanarity-reject-rate | l6-large-area-fcbga-flatness-coplanarity | 100mm-class package substrate coplanarity rejects at final/customer inspection | blocked | missing | [node](./03-recursive-decomposition/l7-large-fcbga-coplanarity-reject-rate.node.yml) |
| l7-large-substrate-warpage-metrology-throughput | l6-large-area-fcbga-flatness-coplanarity | metrology capacity and process feedback speed for large substrates | blocked | missing | [node](./03-recursive-decomposition/l7-large-substrate-warpage-metrology-throughput.node.yml) |
| l7-substrate-avl-prepayment-lta-milestones | l6-customer-funded-substrate-capex-qualification | customer-funded capex terms that convert capacity plans into protected allocation | blocked | missing | [node](./03-recursive-decomposition/l7-substrate-avl-prepayment-lta-milestones.node.yml) |
| l7-new-line-yield-ramp-by-customer | l6-customer-funded-substrate-capex-qualification | new-line yield ramp tied to customer/platform qualification | blocked | missing | [node](./03-recursive-decomposition/l7-new-line-yield-ramp-by-customer.node.yml) |
| l7-lpt-test-bay-utilization-queue | l6-hv-dielectric-impulse-test-slot | test-bay calendar utilization and queue duration by transformer class | blocked | missing | [node](./03-recursive-decomposition/l7-lpt-test-bay-utilization-queue.node.yml) |
| l7-impulse-heatrun-pd-duration | l6-hv-dielectric-impulse-test-slot | duration and retest probability for impulse, heat-run, PD and dielectric routines | blocked | missing | [node](./03-recursive-decomposition/l7-impulse-heatrun-pd-duration.node.yml) |
| l7-fat-witness-calendar-bottleneck | l6-fat-witness-scheduling-test-engineers | utility/customer witness availability delaying factory release | blocked | missing | [node](./03-recursive-decomposition/l7-fat-witness-calendar-bottleneck.node.yml) |
| l7-test-engineer-calibration-report-cycle | l6-fat-witness-scheduling-test-engineers | certified test engineer availability plus calibration/report approval cycle | blocked | missing | [node](./03-recursive-decomposition/l7-test-engineer-calibration-report-cycle.node.yml) |
| l7-inp-epi-6inch-yield-transition | l6-inp-epi-dfb-eam-wafer-burnin | 6-inch InP epi/wafer transition yield, defect density and qualified capacity | blocked | missing | [node](./03-recursive-decomposition/l7-inp-epi-6inch-yield-transition.node.yml) |
| l7-laser-burnin-oven-screen-capacity | l6-inp-epi-dfb-eam-wafer-burnin | burn-in ovens and reliability screens for EML/CW laser die | blocked | missing | [node](./03-recursive-decomposition/l7-laser-burnin-oven-screen-capacity.node.yml) |
| l7-uhp-laser-high-temp-lifetime-failures | l6-uhp-shp-cw-laser-power-reliability | lifetime/failure distribution at high output power and elevated CPO operating temperature | blocked | missing | [node](./03-recursive-decomposition/l7-uhp-laser-high-temp-lifetime-failures.node.yml) |
| l7-cw-laser-split-ratio-power-budget-yield | l6-uhp-shp-cw-laser-power-reliability | usable optical power after split ratio, connector loss and temperature derating | blocked | missing | [node](./03-recursive-decomposition/l7-cw-laser-split-ratio-power-budget-yield.node.yml) |
| l7-elsfp-field-replacement-mttr | l6-cpo-field-replaceability-rma | mean time to replace external lasers and return CPO systems to service | blocked | missing | [node](./03-recursive-decomposition/l7-elsfp-field-replacement-mttr.node.yml) |
| l7-blindmate-insertion-loss-cycle-failure | l6-cpo-field-replaceability-rma | blindmate connector insertion loss drift and cycle-related failure rate | blocked | missing | [node](./03-recursive-decomposition/l7-blindmate-insertion-loss-cycle-failure.node.yml) |
| l7-tcs-flush-pass-rate-rework | l6-tcs-precommission-hydrotest-clean-flush | first-pass flush/cleanliness acceptance and rework rate | blocked | missing | [node](./03-recursive-decomposition/l7-tcs-flush-pass-rate-rework.node.yml) |
| l7-hydrotest-leak-retest-cycle-time | l6-tcs-precommission-hydrotest-clean-flush | leak discovery, repair and retest cycle time before liquid rack acceptance | blocked | missing | [node](./03-recursive-decomposition/l7-hydrotest-leak-retest-cycle-time.node.yml) |
| l7-fws-flow-headroom-site-upgrade-capex | l6-fws-flow-delta-t-headroom-site-survey | existing FWS flow/headroom shortfall and upgrade capex per MW/rack | blocked | missing | [node](./03-recursive-decomposition/l7-fws-flow-headroom-site-upgrade-capex.node.yml) |
| l7-retrofit-construction-window-permitting | l6-fws-flow-delta-t-headroom-site-survey | downtime window, hot-work permits and sequencing constraints for FWS/TCS retrofit | blocked | missing | [node](./03-recursive-decomposition/l7-retrofit-construction-window-permitting.node.yml) |
| l7-particle-count-filter-change-fouling | l6-tcs-cleanliness-filtration-side-stream | particle count trend and filter-change cadence before fouling blocks microchannels | blocked | missing | [node](./03-recursive-decomposition/l7-particle-count-filter-change-fouling.node.yml) |
| l7-coldplate-microchannel-blockage-incidents | l6-tcs-cleanliness-filtration-side-stream | actual blockage incidents and RMA/rework from contamination | blocked | missing | [node](./03-recursive-decomposition/l7-coldplate-microchannel-blockage-incidents.node.yml) |
| l7-cts-tuning-utilization-lift-by-workload | l6-collective-driven-cts-traffic-admission | utilization/JCT uplift from CTS/collective-driven admission by workload and topology | blocked | missing | [node](./03-recursive-decomposition/l7-cts-tuning-utilization-lift-by-workload.node.yml) |
| l7-collective-library-network-config-ownership | l6-collective-driven-cts-traffic-admission | who owns co-tuning across CCL, NIC, switch, scheduler and topology | blocked | missing | [node](./03-recursive-decomposition/l7-collective-library-network-config-ownership.node.yml) |
| l7-network-telemetry-mttr-job-failure | l6-nic-switch-gpu-telemetry-oos-lat-linkflap | MTTR and job failure reduction from NIC/switch/GPU telemetry | blocked | missing | [node](./03-recursive-decomposition/l7-network-telemetry-mttr-job-failure.node.yml) |
| l7-oos-lat-linkflap-counter-normalization | l6-nic-switch-gpu-telemetry-oos-lat-linkflap | cross-vendor normalization of OOS/LAT/link-flap and related counters | blocked | missing | [node](./03-recursive-decomposition/l7-oos-lat-linkflap-counter-normalization.node.yml) |
| l7-mrc-srv6-production-scale-adoption | l6-multipath-roce-mrc-srv6-clustermapper | non-demo production adoption of MRC/SRv6 multipath RoCE beyond the original hyperscaler context | blocked | missing | [node](./03-recursive-decomposition/l7-mrc-srv6-production-scale-adoption.node.yml) |
| l7-uec-uet-vs-mrc-routearound-benchmark | l6-multipath-roce-mrc-srv6-clustermapper | comparative route-around performance across UET, MRC/SRv6, IB and tuned RoCE | blocked | missing | [node](./03-recursive-decomposition/l7-uec-uet-vs-mrc-routearound-benchmark.node.yml) |

### L7 Active Frontier
| node_id | metric needed |
|---|---|
| l7-hbm-kgs-recipe-coverage-by-customer | 客户/产品 specific KGS/KGSD 覆盖矩阵和 guardband 差异 |
| l7-hbm-test-cycle-time-cost-of-test | 每个 insertion 的 cycle time、touchdown efficiency、retest rate 和 cost-of-test |
| l7-post-dicing-escape-retest-rate | post-dicing defects that escape wafer-level KGS and force retest/screening |
| l7-die-carrier-handler-thermal-utilization | die carrier inventory, thermal handler site utilization and hot/cold soak time |
| l7-probe-card-leadtime-allocation | fine-pitch HBM probe-card build queue and customer allocation |
| l7-probe-pad-damage-retest-pareto | thermal/mechanical contact drift causing pad damage, retest or false fail |
| l7-underfill-void-defect-pareto | void location/size distribution that maps to stack scrap or latent thermal failures |
| l7-thermal-resistance-genealogy-correlation | vertical thermal resistance tied back to mold flow, filler, bonding and lot genealogy |
| l7-16hi-qualified-share-by-customer | 16H HBM4/HBM4E share that is actually customer-qualified, not merely developed |
| l7-stack-height-warpage-reject-window | height/warpage distributions versus JEDEC/package/customer accept windows |
| l7-sap-tool-utilization-layer-count | SAP exposure/plating/develop/etch utilization by layer count and line/space |
| l7-sap-cycle-time-per-substrate-area | area-adjusted process hours per high-end AI substrate |
| l7-large-fcbga-coplanarity-reject-rate | 100mm-class package substrate coplanarity rejects at final/customer inspection |
| l7-large-substrate-warpage-metrology-throughput | metrology capacity and process feedback speed for large substrates |
| l7-substrate-avl-prepayment-lta-milestones | customer-funded capex terms that convert capacity plans into protected allocation |
| l7-new-line-yield-ramp-by-customer | new-line yield ramp tied to customer/platform qualification |
| l7-lpt-test-bay-utilization-queue | test-bay calendar utilization and queue duration by transformer class |
| l7-impulse-heatrun-pd-duration | duration and retest probability for impulse, heat-run, PD and dielectric routines |
| l7-fat-witness-calendar-bottleneck | utility/customer witness availability delaying factory release |
| l7-test-engineer-calibration-report-cycle | certified test engineer availability plus calibration/report approval cycle |
| l7-inp-epi-6inch-yield-transition | 6-inch InP epi/wafer transition yield, defect density and qualified capacity |
| l7-laser-burnin-oven-screen-capacity | burn-in ovens and reliability screens for EML/CW laser die |
| l7-uhp-laser-high-temp-lifetime-failures | lifetime/failure distribution at high output power and elevated CPO operating temperature |
| l7-cw-laser-split-ratio-power-budget-yield | usable optical power after split ratio, connector loss and temperature derating |
| l7-elsfp-field-replacement-mttr | mean time to replace external lasers and return CPO systems to service |
| l7-blindmate-insertion-loss-cycle-failure | blindmate connector insertion loss drift and cycle-related failure rate |
| l7-tcs-flush-pass-rate-rework | first-pass flush/cleanliness acceptance and rework rate |
| l7-hydrotest-leak-retest-cycle-time | leak discovery, repair and retest cycle time before liquid rack acceptance |
| l7-fws-flow-headroom-site-upgrade-capex | existing FWS flow/headroom shortfall and upgrade capex per MW/rack |
| l7-retrofit-construction-window-permitting | downtime window, hot-work permits and sequencing constraints for FWS/TCS retrofit |
| l7-particle-count-filter-change-fouling | particle count trend and filter-change cadence before fouling blocks microchannels |
| l7-coldplate-microchannel-blockage-incidents | actual blockage incidents and RMA/rework from contamination |
| l7-cts-tuning-utilization-lift-by-workload | utilization/JCT uplift from CTS/collective-driven admission by workload and topology |
| l7-collective-library-network-config-ownership | who owns co-tuning across CCL, NIC, switch, scheduler and topology |
| l7-network-telemetry-mttr-job-failure | MTTR and job failure reduction from NIC/switch/GPU telemetry |
| l7-oos-lat-linkflap-counter-normalization | cross-vendor normalization of OOS/LAT/link-flap and related counters |
| l7-mrc-srv6-production-scale-adoption | non-demo production adoption of MRC/SRv6 multipath RoCE beyond the original hyperscaler context |
| l7-uec-uet-vs-mrc-routearound-benchmark | comparative route-around performance across UET, MRC/SRv6, IB and tuned RoCE |

### L7 Diligence Rule
任何公司深挖必须先映射到至少一个 L7 证明靶点，并拿到 utilization、yield、lead time、field failure、ATP reject、MTTR 或 customer qualification 之一；否则仍是主题受益，不是瓶颈捕获。

## L6 Evidence Gap Closure Pass
| field | value |
|---|---|
| status | completed_l6_evidence_pass |
| timestamp | 2026-07-01T20:39:31+08:00 |
| subagents | evidence-miner-hbm-l6; evidence-miner-substrate-power-optics-elsfp; evidence-miner-liquid-network-l6 |
| search path | Exa where available; web_search/official technical sources after Exa free MCP 429 |
| new_l6_nodes | 33 |
| new_source_ledgers | 7 |
| latest_tree_op | op-20260701-046 |

### L6 Recursive Tree Summary
| node_id | parent | label | status | bottleneck | evidence | path |
|---|---|---|---|---|---|---|
| l6-hbm-test-insertion-recipe-complexity | l5-hbm-kgd-kgs-test-throughput | HBM multi-insertion test recipe complexity | expand_required | true_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-hbm-test-insertion-recipe-complexity.node.yml) |
| l6-hbm-post-singulated-stack-test-handler | l5-hbm-kgd-kgs-test-throughput | Post-singulated HBM stack test handler and die carrier | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-hbm-post-singulated-stack-test-handler.node.yml) |
| l6-hbm-probe-alignment-thermal-drift | l5-hbm-kgd-kgs-test-throughput | HBM probe alignment and thermal drift | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-hbm-probe-alignment-thermal-drift.node.yml) |
| l6-hbm-ate-pin-power-parallelism | l5-hbm-kgd-kgs-test-throughput | HBM ATE pin, power and site parallelism | expand_required | true_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-hbm-ate-pin-power-parallelism.node.yml) |
| l6-mr-muf-warpage-thermal-window | l5-hbm-stack-bonding-underfill-thermal-warpage | MR-MUF warpage and thermal process window | expand_required | true_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-mr-muf-warpage-thermal-window.node.yml) |
| l6-tc-ncf-thickness-stress-window | l5-hbm-stack-bonding-underfill-thermal-warpage | TC-NCF thickness, stress and void window | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-tc-ncf-thickness-stress-window.node.yml) |
| l6-underfill-void-and-thermal-path-metrology | l5-hbm-stack-bonding-underfill-thermal-warpage | Underfill void and thermal-path metrology | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-underfill-void-and-thermal-path-metrology.node.yml) |
| l6-16hi-stack-height-warpage-jedec-window | l5-hbm-stack-bonding-underfill-thermal-warpage | 16-high stack height, warpage and JEDEC package window | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-16hi-stack-height-warpage-jedec-window.node.yml) |
| l6-sap-capacity-load-per-substrate | l5-high-layer-ai-package-substrate | SAP capacity load per AI substrate | expand_required | true_bottleneck | primary_direct | [node](./03-recursive-decomposition/l6-sap-capacity-load-per-substrate.node.yml) |
| l6-large-area-fcbga-flatness-coplanarity | l5-high-layer-ai-package-substrate | Large-area FCBGA flatness and coplanarity | expand_required | near_bottleneck | primary_indirect | [node](./03-recursive-decomposition/l6-large-area-fcbga-flatness-coplanarity.node.yml) |
| l6-customer-funded-substrate-capex-qualification | l5-high-layer-ai-package-substrate | Customer-funded substrate capex and qualification | expand_required | true_bottleneck | primary_direct | [node](./03-recursive-decomposition/l6-customer-funded-substrate-capex-qualification.node.yml) |
| l6-abf-grade-bcp-2030-supply | l5-high-layer-ai-package-substrate | ABF grade and long-dated BCP supply | provisional | near_bottleneck | primary_indirect | [node](./03-recursive-decomposition/l6-abf-grade-bcp-2030-supply.node.yml) |
| l6-hv-dielectric-impulse-test-slot | l5-hv-test-field-capacity | HV dielectric and impulse test slot | expand_required | true_bottleneck | primary_indirect | [node](./03-recursive-decomposition/l6-hv-dielectric-impulse-test-slot.node.yml) |
| l6-fat-witness-scheduling-test-engineers | l5-hv-test-field-capacity | FAT witness scheduling and test engineers | provisional | near_bottleneck | single_source | [node](./03-recursive-decomposition/l6-fat-witness-scheduling-test-engineers.node.yml) |
| l6-large-load-rto-iso-tariff-study | l5-hv-test-field-capacity | Large-load RTO/ISO tariff and study dependency | expand_required | near_bottleneck | primary_direct | [node](./03-recursive-decomposition/l6-large-load-rto-iso-tariff-study.node.yml) |
| l6-400g-eml-differential-laser | l5-inp-eml-cw-laser-supply | 400G EML/PD and differential laser path | expand_required | true_bottleneck | primary_indirect | [node](./03-recursive-decomposition/l6-400g-eml-differential-laser.node.yml) |
| l6-uhp-shp-cw-laser-power-reliability | l5-inp-eml-cw-laser-supply | UHP/SHP CW laser power and reliability | expand_required | true_bottleneck | primary_indirect | [node](./03-recursive-decomposition/l6-uhp-shp-cw-laser-power-reliability.node.yml) |
| l6-inp-epi-dfb-eam-wafer-burnin | l5-inp-eml-cw-laser-supply | InP epi, DFB/EAM integration and burn-in | expand_required | near_bottleneck | secondary_verified | [node](./03-recursive-decomposition/l6-inp-epi-dfb-eam-wafer-burnin.node.yml) |
| l6-elsfp-blindmate-optical-interface | l5-cpo-external-laser-elsfp | ELSFP blindmate optical interface | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-elsfp-blindmate-optical-interface.node.yml) |
| l6-elsfp-cmis-control-telemetry | l5-cpo-external-laser-elsfp | ELSFP CMIS control and telemetry | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-elsfp-cmis-control-telemetry.node.yml) |
| l6-cpo-field-replaceability-rma | l5-cpo-external-laser-elsfp | CPO field replaceability and RMA workflow | expand_required | true_bottleneck | single_source | [node](./03-recursive-decomposition/l6-cpo-field-replaceability-rma.node.yml) |
| l6-tcs-precommission-hydrotest-clean-flush | l5-retrofit-commissioning-labor-mop | TCS precommission hydrotest, cleaning and flushing | expand_required | true_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-tcs-precommission-hydrotest-clean-flush.node.yml) |
| l6-fill-purge-coolant-acceptance-baseline | l5-retrofit-commissioning-labor-mop | Fill, purge and coolant acceptance baseline | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-fill-purge-coolant-acceptance-baseline.node.yml) |
| l6-bms-bcm-leak-response-mqtt-redfish-validation | l5-retrofit-commissioning-labor-mop | BMS/BCM leak response MQTT and Redfish validation | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-bms-bcm-leak-response-mqtt-redfish-validation.node.yml) |
| l6-thermal-soak-atp-asbuilt-handoff | l5-retrofit-commissioning-labor-mop | Thermal soak, ATP and as-built handoff | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-thermal-soak-atp-asbuilt-handoff.node.yml) |
| l6-fws-flow-delta-t-headroom-site-survey | l5-facility-water-loop-tcs-fws-interface | FWS flow, delta-T and headroom site survey | expand_required | true_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-fws-flow-delta-t-headroom-site-survey.node.yml) |
| l6-tcs-cleanliness-filtration-side-stream | l5-facility-water-loop-tcs-fws-interface | TCS cleanliness and side-stream filtration | expand_required | true_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-tcs-cleanliness-filtration-side-stream.node.yml) |
| l6-cdu-hx-pressure-temperature-dewpoint-demarcation | l5-facility-water-loop-tcs-fws-interface | CDU/HX pressure, temperature and dewpoint demarcation | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-cdu-hx-pressure-temperature-dewpoint-demarcation.node.yml) |
| l6-water-chemistry-material-compatibility-lab-qa | l5-facility-water-loop-tcs-fws-interface | Water chemistry, material compatibility and lab QA | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-water-chemistry-material-compatibility-lab-qa.node.yml) |
| l6-collective-driven-cts-traffic-admission | l5-roce-ib-congestion-collective-telemetry | Collective-driven CTS traffic admission | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-collective-driven-cts-traffic-admission.node.yml) |
| l6-pfc-dcqcn-ecn-adaptive-routing-tuning | l5-roce-ib-congestion-collective-telemetry | PFC/DCQCN/ECN and adaptive-routing tuning | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-pfc-dcqcn-ecn-adaptive-routing-tuning.node.yml) |
| l6-nic-switch-gpu-telemetry-oos-lat-linkflap | l5-roce-ib-congestion-collective-telemetry | NIC/switch/GPU telemetry: OOS, LAT and link flap | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-nic-switch-gpu-telemetry-oos-lat-linkflap.node.yml) |
| l6-multipath-roce-mrc-srv6-clustermapper | l5-roce-ib-congestion-collective-telemetry | Multipath RoCE, MRC/SRv6 and Clustermapper | expand_required | near_bottleneck | technical_reference | [node](./03-recursive-decomposition/l6-multipath-roce-mrc-srv6-clustermapper.node.yml) |

### L6 Active Frontier
| node_id | why still worth splitting |
|---|---|
| l6-hbm-test-insertion-recipe-complexity | 多阶段 test insertion 和客户/产品特定 recipe，而不是单台 tester。 |
| l6-hbm-post-singulated-stack-test-handler | KGSD/chip-on-wafer 后仍需 post-dicing/post-singulated stack screening，依赖 bare-die prober/handler 与 die carrier。 |
| l6-hbm-probe-alignment-thermal-drift | 高功率 HBM 测试下 probe-to-pad alignment、CTE mismatch、planarity 与 fine pitch 接触稳定性。 |
| l6-underfill-void-and-thermal-path-metrology | underfill void、mold flow、thermal conductivity filler、vertical thermal resistance 的检测与反馈。 |
| l6-16hi-stack-height-warpage-jedec-window | 16-high stack 在 JEDEC/package height、die thinning、warpage、thermal budget 中同时受限。 |
| l6-sap-capacity-load-per-substrate | GPU/ASIC 更大更多层后，同样 substrate 出货数消耗更多 SAP 制程时间。 |
| l6-large-area-fcbga-flatness-coplanarity | 100mm 级大板的翘曲、平整度、共面性。 |
| l6-customer-funded-substrate-capex-qualification | 设备购买之前先卡在客户承诺、认证和量产爬坡。 |
| l6-hv-dielectric-impulse-test-slot | 高压/冲击/绝缘试验槽位可能是工厂出货前的串行闸门。 |
| l6-fat-witness-scheduling-test-engineers | 客户 witness FAT、测试工程师、校准/报告周期可能成为 queue。 |
| l6-inp-epi-dfb-eam-wafer-burnin | InP epi、DFB/EAM 集成、burn-in capacity。 |
| l6-uhp-shp-cw-laser-power-reliability | 高功率 1310nm CW laser 在高温下的功率、线宽、寿命。 |
| l6-cpo-field-replaceability-rma | field replacement 是否降低整机返修。 |
| l6-tcs-precommission-hydrotest-clean-flush | 上架前把 TCS 管路做到无泄漏且足够洁净。 |
| l6-fws-flow-delta-t-headroom-site-survey | 既有 FWS 是否有流量、压头、delta-T 余量。 |
| l6-tcs-cleanliness-filtration-side-stream | TCS 微通道要求的颗粒控制。 |
| l6-collective-driven-cts-traffic-admission | NCCL/collective 与 RoCE 发送节奏协同。 |
| l6-nic-switch-gpu-telemetry-oos-lat-linkflap | 作业可见的故障定位数据。 |
| l6-multipath-roce-mrc-srv6-clustermapper | 超大规模路径故障和拥塞绕行。 |

### Evidence Gaps After L6 Pass
- HBM: supplier 12H/16H yield, scrap cost, post-dicing failure, customer KGS/KGSD recipe differences, ATE/probe/handler backlog.
- Substrate: SAP utilization, large-area FCBGA yield, customer allocation, ABF grade allocation.
- Power: OEM test-bay utilization, FAT queue duration, witness/test engineer bottlenecks.
- Optics/CPO: InP epi/burn-in lead time, 400G EML/SHP/UHP laser allocation, ELSFP/CPO field failure and RMA cost.
- Liquid cooling: rack/row commissioning cycle time, ATP reject rate, FWS headroom, filtration upgrade time, leak/water-quality incident data.
- Network control: non-hyperscaler utilization lift, UEC/UET production scale, telemetry portability and paid attach economics.

### Company Diligence Conditions From L6
进入公司层面前，必须把收入、订单、客户认证、毛利和扩产证据映射到一个或多个 L6 节点；不能只证明公司“受益于 AI 基建”。

## Top Bottleneck Layers
| rank | layer | current judgment | status |
|---:|---|---|---|
| 1 | HBM advanced DRAM cleanroom + KGD/KGS test throughput | 比“GPU 供应”更接近可交付加速器的真实断点；cleanroom/wafer 是源头，KGD/KGS test 把 stack 转成可用供应。 | locked |
| 2 | HBM stack bonding/underfill/thermal/warpage | 12H/16H 堆叠把 wafer capacity 放大成良率/热/翘曲问题，是 HBM4/HBM4E ramp 的第二闸门。 | provisional |
| 3 | 高层大尺寸 AI package substrate + CoWoS-S/L visible capacity | CoWoS 是客户可见闸口，拆开后高层 substrate 的 SAP 面积负载、平整度、良率证据最硬。 | locked |
| 4 | LPT HV test field + high-grade GOES + utility qualification | 电力瓶颈不能只说“变压器少”，真正卡在测试场、GOES、制造/资格与客户准入。 | locked |
| 5 | Large-load interconnection / tariff / speed-to-power | FERC 已把大负荷接入变成制度级议题；决定已宣布项目能否变成已上电 MW。 | locked/provisional |
| 6 | InP EML/CW laser + CPO ELS/FAU/serviceability | 1.6T/CPO 是近瓶颈；laser/ELS/attach/serviceability 比普通光模块 assembly 更硬。 | provisional |
| 7 | 液冷 FWS/TCS interface + commissioning/service | 液冷不是单个 CDU SKU，卡在水环路、MOP/ATP、泄漏/水质和 OEM 服务网络。 | provisional |
| 8 | Network collective/congestion/portability | 影响有效 GPU 利用率，但 generic scheduler/DCIM 不是 top supply-chain bottleneck。 | provisional |

## L5 Recursive Tree Summary
| node_id | label | status | bottleneck | score | evidence | path |
|---|---|---|---|---:|---|---|
| l5-hv-test-field-capacity | HV test field / factory acceptance test capacity | locked | true_bottleneck | 88 | primary_indirect | [node](./03-recursive-decomposition/l5-hv-test-field-capacity.node.yml) |
| l5-high-grade-goes-grade-width-import-dependency | High-grade GOES grade/width and import dependency | locked | true_bottleneck | 87 | primary_indirect | [node](./03-recursive-decomposition/l5-high-grade-goes-grade-width-import-dependency.node.yml) |
| l5-utility-qualification-spec-fragmentation | Utility qualification and custom LPT spec fragmentation | locked | true_bottleneck | 83 | primary_indirect | [node](./03-recursive-decomposition/l5-utility-qualification-spec-fragmentation.node.yml) |
| l5-winding-skilled-labor-specialty-equipment | Winding labor and specialty LPT factory equipment | provisional | near_bottleneck | 76 | primary_indirect | [node](./03-recursive-decomposition/l5-winding-skilled-labor-specialty-equipment.node.yml) |
| l5-bushings-tap-changers | HV bushings and tap changers | provisional | near_bottleneck | 72 | primary_indirect | [node](./03-recursive-decomposition/l5-bushings-tap-changers.node.yml) |
| l5-ctc-copper-wire | Continuously transposed copper wire | provisional | near_bottleneck | 68 | primary_indirect | [node](./03-recursive-decomposition/l5-ctc-copper-wire.node.yml) |
| l5-heavy-transport-permitting-last-mile | Heavy transport permitting and last-mile substation delivery | provisional | near_bottleneck | 64 | primary_indirect | [node](./03-recursive-decomposition/l5-heavy-transport-permitting-last-mile.node.yml) |
| l5-hbm-dram-wafer-cleanroom-allocation | HBM advanced DRAM wafer / cleanroom allocation | locked | true_bottleneck | 90 | primary_direct | [node](./03-recursive-decomposition/l5-hbm-dram-wafer-cleanroom-allocation.node.yml) |
| l5-hbm-kgd-kgs-test-throughput | HBM KGD/KGS test throughput and burn-in | locked | true_bottleneck | 89 | technical_reference | [node](./03-recursive-decomposition/l5-hbm-kgd-kgs-test-throughput.node.yml) |
| l5-hbm-stack-bonding-underfill-thermal-warpage | HBM stack bonding, underfill, thermal and warpage yield | provisional | true_bottleneck | 86 | technical_reference | [node](./03-recursive-decomposition/l5-hbm-stack-bonding-underfill-thermal-warpage.node.yml) |
| l5-hbm-tsv-thinning-wafer-yield | HBM TSV, thinning, reveal and wafer yield | provisional | near_bottleneck | 82 | technical_reference | [node](./03-recursive-decomposition/l5-hbm-tsv-thinning-wafer-yield.node.yml) |
| l5-probe-card-ate-thermal-handler | Probe card, ATE, thermal handler and test-cell parallelism | provisional | near_bottleneck | 82 | technical_reference | [node](./03-recursive-decomposition/l5-probe-card-ate-thermal-handler.node.yml) |
| l5-hbm4-12h-16h-customer-qualification | HBM4 12H/16H customer platform qualification | provisional | near_bottleneck | 81 | primary_indirect | [node](./03-recursive-decomposition/l5-hbm4-12h-16h-customer-qualification.node.yml) |
| l5-hbm4-base-logic-die-interface | HBM4 base logic die and 2048-bit interface | provisional | near_bottleneck | 78 | primary_indirect | [node](./03-recursive-decomposition/l5-hbm4-base-logic-die-interface.node.yml) |
| l5-hbm-metrology-genealogy-yield-data | HBM metrology, genealogy and yield-data correlation | provisional | near_bottleneck | 72 | technical_reference | [node](./03-recursive-decomposition/l5-hbm-metrology-genealogy-yield-data.node.yml) |
| l5-high-layer-ai-package-substrate | High-layer large-area AI package substrate / SAP load | locked | true_bottleneck | 91 | primary_direct | [node](./03-recursive-decomposition/l5-high-layer-ai-package-substrate.node.yml) |
| l5-cowos-s-l-visible-capacity | CoWoS-S/L visible backend capacity and interposer/RDL mix | locked | true_bottleneck | 86 | primary_indirect | [node](./03-recursive-decomposition/l5-cowos-s-l-visible-capacity.node.yml) |
| l5-warpage-metrology-process-control | Warpage, coplanarity and metrology process control | provisional | near_bottleneck | 80 | technical_reference | [node](./03-recursive-decomposition/l5-warpage-metrology-process-control.node.yml) |
| l5-tcb-hybrid-bonding | TCB / hybrid bonding queue and overlay | provisional | near_bottleneck | 78 | technical_reference | [node](./03-recursive-decomposition/l5-tcb-hybrid-bonding.node.yml) |
| l5-abf-film-material | ABF film material grade and allocation | provisional | near_bottleneck | 74 | primary_indirect | [node](./03-recursive-decomposition/l5-abf-film-material.node.yml) |
| l5-underfill-tim-lid-stiffener | Underfill, TIM, lid and stiffener reliability materials | provisional | theme_beneficiary | 58 | technical_reference | [node](./03-recursive-decomposition/l5-underfill-tim-lid-stiffener.node.yml) |
| l5-final-test-slt | Final test, system-level test and burn-in for AI packages | provisional | near_bottleneck | 70 | technical_reference | [node](./03-recursive-decomposition/l5-final-test-slt.node.yml) |
| l5-copos-panel-glass-core-substitution | CoPoS / panel-level / glass-core substrate substitution | provisional | not_bottleneck | 55 | technical_reference | [node](./03-recursive-decomposition/l5-copos-panel-glass-core-substitution.node.yml) |
| l5-inp-eml-cw-laser-supply | InP EML / CW laser / DFB / PD supply | locked | true_bottleneck | 86 | secondary_verified | [node](./03-recursive-decomposition/l5-inp-eml-cw-laser-supply.node.yml) |
| l5-dsp-serdes-200g-fec | 200G/400G lane DSP, SerDes, FEC and retimer | provisional | near_bottleneck | 78 | primary_indirect | [node](./03-recursive-decomposition/l5-dsp-serdes-200g-fec.node.yml) |
| l5-fau-fiber-attach-routing | FAU, fiber attach, fiber shuffle and connectorization | provisional | near_bottleneck | 78 | technical_reference | [node](./03-recursive-decomposition/l5-fau-fiber-attach-routing.node.yml) |
| l5-cpo-external-laser-elsfp | CPO external laser / ELSFP / remote laser module | provisional | true_bottleneck | 82 | technical_reference | [node](./03-recursive-decomposition/l5-cpo-external-laser-elsfp.node.yml) |
| l5-thermal-serviceability | CPO thermal management and field serviceability | provisional | true_bottleneck | 80 | technical_reference | [node](./03-recursive-decomposition/l5-thermal-serviceability.node.yml) |
| l5-silicon-photonics-pic | Silicon photonics PIC platform and wafer-level optical test | provisional | near_bottleneck | 68 | technical_reference | [node](./03-recursive-decomposition/l5-silicon-photonics-pic.node.yml) |
| l5-switch-asic-ecosystem-qualification | Switch ASIC ecosystem and CPO system qualification | provisional | near_bottleneck | 74 | primary_indirect | [node](./03-recursive-decomposition/l5-switch-asic-ecosystem-qualification.node.yml) |
| l5-retrofit-commissioning-labor-mop | Retrofit, commissioning labor, MOP and ATP signoff | provisional | true_bottleneck | 84 | technical_reference | [node](./03-recursive-decomposition/l5-retrofit-commissioning-labor-mop.node.yml) |
| l5-facility-water-loop-tcs-fws-interface | Facility water loop and TCS/FWS interface | provisional | true_bottleneck | 84 | technical_reference | [node](./03-recursive-decomposition/l5-facility-water-loop-tcs-fws-interface.node.yml) |
| l5-oem-design-in-controls-service-network | OEM design-in, controls integration and service network | provisional | true_bottleneck | 80 | primary_indirect | [node](./03-recursive-decomposition/l5-oem-design-in-controls-service-network.node.yml) |
| l5-leak-detection-response-rma | Leak detection, response logic and RMA workflow | provisional | near_bottleneck | 76 | technical_reference | [node](./03-recursive-decomposition/l5-leak-detection-response-rma.node.yml) |
| l5-quick-disconnect-blind-mate-reliability | Quick disconnect / blind-mate reliability | provisional | near_bottleneck | 74 | technical_reference | [node](./03-recursive-decomposition/l5-quick-disconnect-blind-mate-reliability.node.yml) |
| l5-coolant-chemistry-cleanliness | Coolant chemistry, filtration and cleanliness lifecycle | provisional | near_bottleneck | 72 | technical_reference | [node](./03-recursive-decomposition/l5-coolant-chemistry-cleanliness.node.yml) |
| l5-cdu-qualified-capacity | Qualified CDU capacity, FAT and MW-scale deployment | provisional | theme_beneficiary | 62 | technical_reference | [node](./03-recursive-decomposition/l5-cdu-qualified-capacity.node.yml) |
| l5-coldplate-thermal-interface-package-fit | Cold-plate thermal interface and package fit | provisional | theme_beneficiary | 60 | technical_reference | [node](./03-recursive-decomposition/l5-coldplate-thermal-interface-package-fit.node.yml) |
| l5-roce-ib-congestion-collective-telemetry | RoCE/IB congestion, collective stack and telemetry | provisional | near_bottleneck | 66 | technical_reference | [node](./03-recursive-decomposition/l5-roce-ib-congestion-collective-telemetry.node.yml) |
| l5-cuda-nccl-gpudirect-portability | CUDA/NCCL/GPUDirect portability and lock-in | provisional | theme_beneficiary | 58 | technical_reference | [node](./03-recursive-decomposition/l5-cuda-nccl-gpudirect-portability.node.yml) |
| l5-scheduler-dra-paid-attach | Scheduler/DRA/KAI/Ray paid attach and utilization proof | provisional | insufficient_evidence | 40 | missing | [node](./03-recursive-decomposition/l5-scheduler-dra-paid-attach.node.yml) |

## Active Frontier
| node_id | why still worth splitting |
|---|---|
| l7-hbm-kgs-recipe-coverage-by-customer | 客户/产品 specific KGS/KGSD 覆盖矩阵和 guardband 差异 |
| l7-hbm-test-cycle-time-cost-of-test | 每个 insertion 的 cycle time、touchdown efficiency、retest rate 和 cost-of-test |
| l7-post-dicing-escape-retest-rate | post-dicing defects that escape wafer-level KGS and force retest/screening |
| l7-die-carrier-handler-thermal-utilization | die carrier inventory, thermal handler site utilization and hot/cold soak time |
| l7-probe-card-leadtime-allocation | fine-pitch HBM probe-card build queue and customer allocation |
| l7-probe-pad-damage-retest-pareto | thermal/mechanical contact drift causing pad damage, retest or false fail |
| l7-underfill-void-defect-pareto | void location/size distribution that maps to stack scrap or latent thermal failures |
| l7-thermal-resistance-genealogy-correlation | vertical thermal resistance tied back to mold flow, filler, bonding and lot genealogy |
| l7-16hi-qualified-share-by-customer | 16H HBM4/HBM4E share that is actually customer-qualified, not merely developed |
| l7-stack-height-warpage-reject-window | height/warpage distributions versus JEDEC/package/customer accept windows |
| l7-sap-tool-utilization-layer-count | SAP exposure/plating/develop/etch utilization by layer count and line/space |
| l7-sap-cycle-time-per-substrate-area | area-adjusted process hours per high-end AI substrate |
| l7-large-fcbga-coplanarity-reject-rate | 100mm-class package substrate coplanarity rejects at final/customer inspection |
| l7-large-substrate-warpage-metrology-throughput | metrology capacity and process feedback speed for large substrates |
| l7-substrate-avl-prepayment-lta-milestones | customer-funded capex terms that convert capacity plans into protected allocation |
| l7-new-line-yield-ramp-by-customer | new-line yield ramp tied to customer/platform qualification |
| l7-lpt-test-bay-utilization-queue | test-bay calendar utilization and queue duration by transformer class |
| l7-impulse-heatrun-pd-duration | duration and retest probability for impulse, heat-run, PD and dielectric routines |
| l7-fat-witness-calendar-bottleneck | utility/customer witness availability delaying factory release |
| l7-test-engineer-calibration-report-cycle | certified test engineer availability plus calibration/report approval cycle |
| l7-inp-epi-6inch-yield-transition | 6-inch InP epi/wafer transition yield, defect density and qualified capacity |
| l7-laser-burnin-oven-screen-capacity | burn-in ovens and reliability screens for EML/CW laser die |
| l7-uhp-laser-high-temp-lifetime-failures | lifetime/failure distribution at high output power and elevated CPO operating temperature |
| l7-cw-laser-split-ratio-power-budget-yield | usable optical power after split ratio, connector loss and temperature derating |
| l7-elsfp-field-replacement-mttr | mean time to replace external lasers and return CPO systems to service |
| l7-blindmate-insertion-loss-cycle-failure | blindmate connector insertion loss drift and cycle-related failure rate |
| l7-tcs-flush-pass-rate-rework | first-pass flush/cleanliness acceptance and rework rate |
| l7-hydrotest-leak-retest-cycle-time | leak discovery, repair and retest cycle time before liquid rack acceptance |
| l7-fws-flow-headroom-site-upgrade-capex | existing FWS flow/headroom shortfall and upgrade capex per MW/rack |
| l7-retrofit-construction-window-permitting | downtime window, hot-work permits and sequencing constraints for FWS/TCS retrofit |
| l7-particle-count-filter-change-fouling | particle count trend and filter-change cadence before fouling blocks microchannels |
| l7-coldplate-microchannel-blockage-incidents | actual blockage incidents and RMA/rework from contamination |
| l7-cts-tuning-utilization-lift-by-workload | utilization/JCT uplift from CTS/collective-driven admission by workload and topology |
| l7-collective-library-network-config-ownership | who owns co-tuning across CCL, NIC, switch, scheduler and topology |
| l7-network-telemetry-mttr-job-failure | MTTR and job failure reduction from NIC/switch/GPU telemetry |
| l7-oos-lat-linkflap-counter-normalization | cross-vendor normalization of OOS/LAT/link-flap and related counters |
| l7-mrc-srv6-production-scale-adoption | non-demo production adoption of MRC/SRv6 multipath RoCE beyond the original hyperscaler context |
| l7-uec-uet-vs-mrc-routearound-benchmark | comparative route-around performance across UET, MRC/SRv6, IB and tuned RoCE |

## Pruned Branches
| node_id | reason |
|---|---|
| l2-generic-gpu-supply | 太宽泛；已拆成 advanced logic、HBM、CoWoS、substrate、test、rack integration。 |
| l2-generic-data-center-capacity | 太宽泛；已拆成 power/grid、facility/cooling、land/water/local permits、construction labor。 |
| l3-dcim-aiops | 供应充分，暂列 theme_beneficiary；除非客户延期主要由 DCIM/运维软件造成，否则不进 top bottleneck。 |
| l5-copos-panel-glass-core-substitution | 作为替代路线保留，不是 2026 当前主瓶颈。 |

## Evidence Gaps
- 实际已上电 MW/GW 与 announced AI 数据中心项目差额。
- LPT/GSU OEM backlog、test-bay utilization、GOES grade/width allocation。
- HBM4 供应商/客户 qualified share、12-hi/16-hi 良率、ATE/probe/handler lead time。
- CoWoS-S/L/R WPM、booking window、高层 substrate SAP utilization 和客户分配。
- 1.6T laser/DSP/CPO 分项产能、交期、良率和 field reliability。
- 液冷 rack commissioning cycle time、FWS/TCS retrofit 成功率、leak/water-quality incident data。
- 软件 paid attach、客户可审计 utilization lift、迁移失败率和毛利持续性。

- 本轮新增 L6 机制节点仍需转成 L7 指标靶点：hybrid bonding defect/yield、200G EML lead time、ELSFP power budget、CxP/IST labor、telemetry MTTR/SHARP adoption。

## Company Diligence Prerequisites
进入公司层面前，每家公司必须回答：
1. 收入是否真实来自一个 L5 瓶颈节点，而不是泛 AI 叙事。
2. 客户认证、design-in、AVL 或平台 qualification 是否已完成。
3. backlog、预付款、价格/量协议、扩产 capex 或 utilization 是否可见。
4. 毛利、现金流和营运资本是否体现稀缺，而不是只体现库存/应收压力。
5. 替代路线是否会压价格：低 HBM 设计、其他封装路线、更多 800G、低 rack 密度、BTM generation、开源调度等。
6. 估值是否已经提前反映满产、满良率和客户无流失。

## Node Registry
| type | status | evidence | path |
|---|---|---|---|
| node | registered | see file | [00-scope/steering-event.node.yml](./00-scope/steering-event.node.yml) |
| node | registered | see file | [01-system-change/system-change.node.yml](./01-system-change/system-change.node.yml) |
| node | registered | see file | [02-chain-map/value-chain-graph.node.yml](./02-chain-map/value-chain-graph.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l2-memory-packaging.node.yml](./03-recursive-decomposition/l2-memory-packaging.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l3-advanced-packaging-cowos.node.yml](./03-recursive-decomposition/l3-advanced-packaging-cowos.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l3-hbm-known-good-stack.node.yml](./03-recursive-decomposition/l3-hbm-known-good-stack.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l3-optical-interconnect-ai-fabric.node.yml](./03-recursive-decomposition/l3-optical-interconnect-ai-fabric.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l3-rack-liquid-cooling.node.yml](./03-recursive-decomposition/l3-rack-liquid-cooling.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l3-software-data-control.node.yml](./03-recursive-decomposition/l3-software-data-control.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l3-transformers-switchgear.node.yml](./03-recursive-decomposition/l3-transformers-switchgear.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l4-cowos-substrate-bonding-test.node.yml](./03-recursive-decomposition/l4-cowos-substrate-bonding-test.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l4-hbm-tsv-stacking-test.node.yml](./03-recursive-decomposition/l4-hbm-tsv-stacking-test.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l4-liquid-cdu-coldplate-qd.node.yml](./03-recursive-decomposition/l4-liquid-cdu-coldplate-qd.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l4-lpt-goes-ctc-testbay.node.yml](./03-recursive-decomposition/l4-lpt-goes-ctc-testbay.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l4-network-control-interop.node.yml](./03-recursive-decomposition/l4-network-control-interop.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l4-optical-laser-dsp-cpo.node.yml](./03-recursive-decomposition/l4-optical-laser-dsp-cpo.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-abf-film-material.node.yml](./03-recursive-decomposition/l5-abf-film-material.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-bushings-tap-changers.node.yml](./03-recursive-decomposition/l5-bushings-tap-changers.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-cdu-qualified-capacity.node.yml](./03-recursive-decomposition/l5-cdu-qualified-capacity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-coldplate-thermal-interface-package-fit.node.yml](./03-recursive-decomposition/l5-coldplate-thermal-interface-package-fit.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-coolant-chemistry-cleanliness.node.yml](./03-recursive-decomposition/l5-coolant-chemistry-cleanliness.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-copos-panel-glass-core-substitution.node.yml](./03-recursive-decomposition/l5-copos-panel-glass-core-substitution.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-cowos-s-l-visible-capacity.node.yml](./03-recursive-decomposition/l5-cowos-s-l-visible-capacity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-cpo-external-laser-elsfp.node.yml](./03-recursive-decomposition/l5-cpo-external-laser-elsfp.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-ctc-copper-wire.node.yml](./03-recursive-decomposition/l5-ctc-copper-wire.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-cuda-nccl-gpudirect-portability.node.yml](./03-recursive-decomposition/l5-cuda-nccl-gpudirect-portability.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-dsp-serdes-200g-fec.node.yml](./03-recursive-decomposition/l5-dsp-serdes-200g-fec.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-facility-water-loop-tcs-fws-interface.node.yml](./03-recursive-decomposition/l5-facility-water-loop-tcs-fws-interface.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-fau-fiber-attach-routing.node.yml](./03-recursive-decomposition/l5-fau-fiber-attach-routing.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-final-test-slt.node.yml](./03-recursive-decomposition/l5-final-test-slt.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm-dram-wafer-cleanroom-allocation.node.yml](./03-recursive-decomposition/l5-hbm-dram-wafer-cleanroom-allocation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm-kgd-kgs-test-throughput.node.yml](./03-recursive-decomposition/l5-hbm-kgd-kgs-test-throughput.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm-metrology-genealogy-yield-data.node.yml](./03-recursive-decomposition/l5-hbm-metrology-genealogy-yield-data.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm-stack-bonding-underfill-thermal-warpage.node.yml](./03-recursive-decomposition/l5-hbm-stack-bonding-underfill-thermal-warpage.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm-tsv-thinning-wafer-yield.node.yml](./03-recursive-decomposition/l5-hbm-tsv-thinning-wafer-yield.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm4-12h-16h-customer-qualification.node.yml](./03-recursive-decomposition/l5-hbm4-12h-16h-customer-qualification.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hbm4-base-logic-die-interface.node.yml](./03-recursive-decomposition/l5-hbm4-base-logic-die-interface.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-heavy-transport-permitting-last-mile.node.yml](./03-recursive-decomposition/l5-heavy-transport-permitting-last-mile.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-high-grade-goes-grade-width-import-dependency.node.yml](./03-recursive-decomposition/l5-high-grade-goes-grade-width-import-dependency.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-high-layer-ai-package-substrate.node.yml](./03-recursive-decomposition/l5-high-layer-ai-package-substrate.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-hv-test-field-capacity.node.yml](./03-recursive-decomposition/l5-hv-test-field-capacity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-inp-eml-cw-laser-supply.node.yml](./03-recursive-decomposition/l5-inp-eml-cw-laser-supply.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-leak-detection-response-rma.node.yml](./03-recursive-decomposition/l5-leak-detection-response-rma.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-oem-design-in-controls-service-network.node.yml](./03-recursive-decomposition/l5-oem-design-in-controls-service-network.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-probe-card-ate-thermal-handler.node.yml](./03-recursive-decomposition/l5-probe-card-ate-thermal-handler.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-quick-disconnect-blind-mate-reliability.node.yml](./03-recursive-decomposition/l5-quick-disconnect-blind-mate-reliability.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-retrofit-commissioning-labor-mop.node.yml](./03-recursive-decomposition/l5-retrofit-commissioning-labor-mop.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-roce-ib-congestion-collective-telemetry.node.yml](./03-recursive-decomposition/l5-roce-ib-congestion-collective-telemetry.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-scheduler-dra-paid-attach.node.yml](./03-recursive-decomposition/l5-scheduler-dra-paid-attach.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-silicon-photonics-pic.node.yml](./03-recursive-decomposition/l5-silicon-photonics-pic.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-switch-asic-ecosystem-qualification.node.yml](./03-recursive-decomposition/l5-switch-asic-ecosystem-qualification.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-tcb-hybrid-bonding.node.yml](./03-recursive-decomposition/l5-tcb-hybrid-bonding.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-thermal-serviceability.node.yml](./03-recursive-decomposition/l5-thermal-serviceability.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-underfill-tim-lid-stiffener.node.yml](./03-recursive-decomposition/l5-underfill-tim-lid-stiffener.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-utility-qualification-spec-fragmentation.node.yml](./03-recursive-decomposition/l5-utility-qualification-spec-fragmentation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-warpage-metrology-process-control.node.yml](./03-recursive-decomposition/l5-warpage-metrology-process-control.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l5-winding-skilled-labor-specialty-equipment.node.yml](./03-recursive-decomposition/l5-winding-skilled-labor-specialty-equipment.node.yml) |
| node | registered | see file | [04-source-ledger/evidence-audit.node.yml](./04-source-ledger/evidence-audit.node.yml) |
| node | registered | see file | [04-source-ledger/source-energy-power.node.yml](./04-source-ledger/source-energy-power.node.yml) |
| node | registered | see file | [04-source-ledger/source-l5-cowos-substrate.node.yml](./04-source-ledger/source-l5-cowos-substrate.node.yml) |
| node | registered | see file | [04-source-ledger/source-l5-hbm-test.node.yml](./04-source-ledger/source-l5-hbm-test.node.yml) |
| node | registered | see file | [04-source-ledger/source-l5-liquid-cooling.node.yml](./04-source-ledger/source-l5-liquid-cooling.node.yml) |
| node | registered | see file | [04-source-ledger/source-l5-network-control.node.yml](./04-source-ledger/source-l5-network-control.node.yml) |
| node | registered | see file | [04-source-ledger/source-l5-optics-cpo.node.yml](./04-source-ledger/source-l5-optics-cpo.node.yml) |
| node | registered | see file | [04-source-ledger/source-l5-power-transformer.node.yml](./04-source-ledger/source-l5-power-transformer.node.yml) |
| node | registered | see file | [04-source-ledger/source-network-cooling-software-policy.node.yml](./04-source-ledger/source-network-cooling-software-policy.node.yml) |
| node | registered | see file | [04-source-ledger/source-semiconductor-packaging.node.yml](./04-source-ledger/source-semiconductor-packaging.node.yml) |
| node | registered | see file | [05-bottleneck-candidates/grid-power-delivery.node.yml](./05-bottleneck-candidates/grid-power-delivery.node.yml) |
| node | registered | see file | [05-bottleneck-candidates/hbm-cowos-package.node.yml](./05-bottleneck-candidates/hbm-cowos-package.node.yml) |
| node | registered | see file | [05-bottleneck-candidates/liquid-cooling-deployment.node.yml](./05-bottleneck-candidates/liquid-cooling-deployment.node.yml) |
| node | registered | see file | [05-bottleneck-candidates/optical-ai-fabric.node.yml](./05-bottleneck-candidates/optical-ai-fabric.node.yml) |
| node | registered | see file | [05-bottleneck-candidates/software-interoperability.node.yml](./05-bottleneck-candidates/software-interoperability.node.yml) |
| node | registered | see file | [06-serenity-audit/serenity-audit-grid-power-delivery.node.yml](./06-serenity-audit/serenity-audit-grid-power-delivery.node.yml) |
| node | registered | see file | [06-serenity-audit/serenity-audit-hbm-cowos-package.node.yml](./06-serenity-audit/serenity-audit-hbm-cowos-package.node.yml) |
| node | registered | see file | [06-serenity-audit/serenity-audit-liquid-cooling-deployment.node.yml](./06-serenity-audit/serenity-audit-liquid-cooling-deployment.node.yml) |
| node | registered | see file | [06-serenity-audit/serenity-audit-optical-ai-fabric.node.yml](./06-serenity-audit/serenity-audit-optical-ai-fabric.node.yml) |
| node | registered | see file | [06-serenity-audit/serenity-audit-software-interoperability.node.yml](./06-serenity-audit/serenity-audit-software-interoperability.node.yml) |
| node | registered | see file | [07-expansion-and-substitution/expansion-map.node.yml](./07-expansion-and-substitution/expansion-map.node.yml) |
| node | registered | see file | [07-expansion-and-substitution/substitution-map.node.yml](./07-expansion-and-substitution/substitution-map.node.yml) |
| node | registered | see file | [08-final-ranking/bottleneck-ranking-l5.node.yml](./08-final-ranking/bottleneck-ranking-l5.node.yml) |
| node | registered | see file | [08-final-ranking/bottleneck-ranking.node.yml](./08-final-ranking/bottleneck-ranking.node.yml) |
| node | registered | see file | [08-final-ranking/company-diligence-prereqs.node.yml](./08-final-ranking/company-diligence-prereqs.node.yml) |
| node | registered | see file | [08-final-ranking/red-team-l5-bottlenecks.node.yml](./08-final-ranking/red-team-l5-bottlenecks.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hbm-test-insertion-recipe-complexity.node.yml](./03-recursive-decomposition/l6-hbm-test-insertion-recipe-complexity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hbm-post-singulated-stack-test-handler.node.yml](./03-recursive-decomposition/l6-hbm-post-singulated-stack-test-handler.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hbm-probe-alignment-thermal-drift.node.yml](./03-recursive-decomposition/l6-hbm-probe-alignment-thermal-drift.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hbm-ate-pin-power-parallelism.node.yml](./03-recursive-decomposition/l6-hbm-ate-pin-power-parallelism.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-mr-muf-warpage-thermal-window.node.yml](./03-recursive-decomposition/l6-mr-muf-warpage-thermal-window.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-tc-ncf-thickness-stress-window.node.yml](./03-recursive-decomposition/l6-tc-ncf-thickness-stress-window.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-underfill-void-and-thermal-path-metrology.node.yml](./03-recursive-decomposition/l6-underfill-void-and-thermal-path-metrology.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-16hi-stack-height-warpage-jedec-window.node.yml](./03-recursive-decomposition/l6-16hi-stack-height-warpage-jedec-window.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-sap-capacity-load-per-substrate.node.yml](./03-recursive-decomposition/l6-sap-capacity-load-per-substrate.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-large-area-fcbga-flatness-coplanarity.node.yml](./03-recursive-decomposition/l6-large-area-fcbga-flatness-coplanarity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-customer-funded-substrate-capex-qualification.node.yml](./03-recursive-decomposition/l6-customer-funded-substrate-capex-qualification.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-abf-grade-bcp-2030-supply.node.yml](./03-recursive-decomposition/l6-abf-grade-bcp-2030-supply.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hv-dielectric-impulse-test-slot.node.yml](./03-recursive-decomposition/l6-hv-dielectric-impulse-test-slot.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-fat-witness-scheduling-test-engineers.node.yml](./03-recursive-decomposition/l6-fat-witness-scheduling-test-engineers.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-large-load-rto-iso-tariff-study.node.yml](./03-recursive-decomposition/l6-large-load-rto-iso-tariff-study.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-400g-eml-differential-laser.node.yml](./03-recursive-decomposition/l6-400g-eml-differential-laser.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-uhp-shp-cw-laser-power-reliability.node.yml](./03-recursive-decomposition/l6-uhp-shp-cw-laser-power-reliability.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-inp-epi-dfb-eam-wafer-burnin.node.yml](./03-recursive-decomposition/l6-inp-epi-dfb-eam-wafer-burnin.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-elsfp-blindmate-optical-interface.node.yml](./03-recursive-decomposition/l6-elsfp-blindmate-optical-interface.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-elsfp-cmis-control-telemetry.node.yml](./03-recursive-decomposition/l6-elsfp-cmis-control-telemetry.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-cpo-field-replaceability-rma.node.yml](./03-recursive-decomposition/l6-cpo-field-replaceability-rma.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-tcs-precommission-hydrotest-clean-flush.node.yml](./03-recursive-decomposition/l6-tcs-precommission-hydrotest-clean-flush.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-fill-purge-coolant-acceptance-baseline.node.yml](./03-recursive-decomposition/l6-fill-purge-coolant-acceptance-baseline.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-bms-bcm-leak-response-mqtt-redfish-validation.node.yml](./03-recursive-decomposition/l6-bms-bcm-leak-response-mqtt-redfish-validation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-thermal-soak-atp-asbuilt-handoff.node.yml](./03-recursive-decomposition/l6-thermal-soak-atp-asbuilt-handoff.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-fws-flow-delta-t-headroom-site-survey.node.yml](./03-recursive-decomposition/l6-fws-flow-delta-t-headroom-site-survey.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-tcs-cleanliness-filtration-side-stream.node.yml](./03-recursive-decomposition/l6-tcs-cleanliness-filtration-side-stream.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-cdu-hx-pressure-temperature-dewpoint-demarcation.node.yml](./03-recursive-decomposition/l6-cdu-hx-pressure-temperature-dewpoint-demarcation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-water-chemistry-material-compatibility-lab-qa.node.yml](./03-recursive-decomposition/l6-water-chemistry-material-compatibility-lab-qa.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-collective-driven-cts-traffic-admission.node.yml](./03-recursive-decomposition/l6-collective-driven-cts-traffic-admission.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-pfc-dcqcn-ecn-adaptive-routing-tuning.node.yml](./03-recursive-decomposition/l6-pfc-dcqcn-ecn-adaptive-routing-tuning.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-nic-switch-gpu-telemetry-oos-lat-linkflap.node.yml](./03-recursive-decomposition/l6-nic-switch-gpu-telemetry-oos-lat-linkflap.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-multipath-roce-mrc-srv6-clustermapper.node.yml](./03-recursive-decomposition/l6-multipath-roce-mrc-srv6-clustermapper.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-hbm-test-evidence.node.yml](./04-source-ledger/source-l6-hbm-test-evidence.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-hbm-stack-evidence.node.yml](./04-source-ledger/source-l6-hbm-stack-evidence.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-substrate-evidence.node.yml](./04-source-ledger/source-l6-substrate-evidence.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-transformer-test-evidence.node.yml](./04-source-ledger/source-l6-transformer-test-evidence.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-optics-laser-els-evidence.node.yml](./04-source-ledger/source-l6-optics-laser-els-evidence.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-liquid-cooling-evidence.node.yml](./04-source-ledger/source-l6-liquid-cooling-evidence.node.yml) |
| node | registered | see file | [04-source-ledger/source-l6-network-control-evidence.node.yml](./04-source-ledger/source-l6-network-control-evidence.node.yml) |
| node | registered | see file | [08-final-ranking/evidence-gap-closure-l6.node.yml](./08-final-ranking/evidence-gap-closure-l6.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hbm-kgs-recipe-coverage-by-customer.node.yml](./03-recursive-decomposition/l7-hbm-kgs-recipe-coverage-by-customer.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hbm-test-cycle-time-cost-of-test.node.yml](./03-recursive-decomposition/l7-hbm-test-cycle-time-cost-of-test.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-post-dicing-escape-retest-rate.node.yml](./03-recursive-decomposition/l7-post-dicing-escape-retest-rate.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-die-carrier-handler-thermal-utilization.node.yml](./03-recursive-decomposition/l7-die-carrier-handler-thermal-utilization.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-probe-card-leadtime-allocation.node.yml](./03-recursive-decomposition/l7-probe-card-leadtime-allocation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-probe-pad-damage-retest-pareto.node.yml](./03-recursive-decomposition/l7-probe-pad-damage-retest-pareto.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-underfill-void-defect-pareto.node.yml](./03-recursive-decomposition/l7-underfill-void-defect-pareto.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-thermal-resistance-genealogy-correlation.node.yml](./03-recursive-decomposition/l7-thermal-resistance-genealogy-correlation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-16hi-qualified-share-by-customer.node.yml](./03-recursive-decomposition/l7-16hi-qualified-share-by-customer.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-stack-height-warpage-reject-window.node.yml](./03-recursive-decomposition/l7-stack-height-warpage-reject-window.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-sap-tool-utilization-layer-count.node.yml](./03-recursive-decomposition/l7-sap-tool-utilization-layer-count.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-sap-cycle-time-per-substrate-area.node.yml](./03-recursive-decomposition/l7-sap-cycle-time-per-substrate-area.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-large-fcbga-coplanarity-reject-rate.node.yml](./03-recursive-decomposition/l7-large-fcbga-coplanarity-reject-rate.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-large-substrate-warpage-metrology-throughput.node.yml](./03-recursive-decomposition/l7-large-substrate-warpage-metrology-throughput.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-substrate-avl-prepayment-lta-milestones.node.yml](./03-recursive-decomposition/l7-substrate-avl-prepayment-lta-milestones.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-new-line-yield-ramp-by-customer.node.yml](./03-recursive-decomposition/l7-new-line-yield-ramp-by-customer.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-lpt-test-bay-utilization-queue.node.yml](./03-recursive-decomposition/l7-lpt-test-bay-utilization-queue.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-impulse-heatrun-pd-duration.node.yml](./03-recursive-decomposition/l7-impulse-heatrun-pd-duration.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-fat-witness-calendar-bottleneck.node.yml](./03-recursive-decomposition/l7-fat-witness-calendar-bottleneck.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-test-engineer-calibration-report-cycle.node.yml](./03-recursive-decomposition/l7-test-engineer-calibration-report-cycle.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-inp-epi-6inch-yield-transition.node.yml](./03-recursive-decomposition/l7-inp-epi-6inch-yield-transition.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-laser-burnin-oven-screen-capacity.node.yml](./03-recursive-decomposition/l7-laser-burnin-oven-screen-capacity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-uhp-laser-high-temp-lifetime-failures.node.yml](./03-recursive-decomposition/l7-uhp-laser-high-temp-lifetime-failures.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-cw-laser-split-ratio-power-budget-yield.node.yml](./03-recursive-decomposition/l7-cw-laser-split-ratio-power-budget-yield.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-elsfp-field-replacement-mttr.node.yml](./03-recursive-decomposition/l7-elsfp-field-replacement-mttr.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-blindmate-insertion-loss-cycle-failure.node.yml](./03-recursive-decomposition/l7-blindmate-insertion-loss-cycle-failure.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-tcs-flush-pass-rate-rework.node.yml](./03-recursive-decomposition/l7-tcs-flush-pass-rate-rework.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hydrotest-leak-retest-cycle-time.node.yml](./03-recursive-decomposition/l7-hydrotest-leak-retest-cycle-time.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-fws-flow-headroom-site-upgrade-capex.node.yml](./03-recursive-decomposition/l7-fws-flow-headroom-site-upgrade-capex.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-retrofit-construction-window-permitting.node.yml](./03-recursive-decomposition/l7-retrofit-construction-window-permitting.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-particle-count-filter-change-fouling.node.yml](./03-recursive-decomposition/l7-particle-count-filter-change-fouling.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-coldplate-microchannel-blockage-incidents.node.yml](./03-recursive-decomposition/l7-coldplate-microchannel-blockage-incidents.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-cts-tuning-utilization-lift-by-workload.node.yml](./03-recursive-decomposition/l7-cts-tuning-utilization-lift-by-workload.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-collective-library-network-config-ownership.node.yml](./03-recursive-decomposition/l7-collective-library-network-config-ownership.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-network-telemetry-mttr-job-failure.node.yml](./03-recursive-decomposition/l7-network-telemetry-mttr-job-failure.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-oos-lat-linkflap-counter-normalization.node.yml](./03-recursive-decomposition/l7-oos-lat-linkflap-counter-normalization.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-mrc-srv6-production-scale-adoption.node.yml](./03-recursive-decomposition/l7-mrc-srv6-production-scale-adoption.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-uec-uet-vs-mrc-routearound-benchmark.node.yml](./03-recursive-decomposition/l7-uec-uet-vs-mrc-routearound-benchmark.node.yml) |
| node | registered | see file | [04-source-ledger/source-l7-proof-targets.node.yml](./04-source-ledger/source-l7-proof-targets.node.yml) |
| node | registered | see file | [08-final-ranking/evidence-gap-closure-l7-proof-targets.node.yml](./08-final-ranking/evidence-gap-closure-l7-proof-targets.node.yml) |
| node | registered | see file | [04-source-ledger/source-late-evidence-topup-20260701.node.yml](./04-source-ledger/source-late-evidence-topup-20260701.node.yml) |
| node | registered | see file | [08-final-ranking/evidence-gap-closure-late-topup-20260701.node.yml](./08-final-ranking/evidence-gap-closure-late-topup-20260701.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget.node.yml](./03-recursive-decomposition/l6-hbm-hybrid-bonding-particle-void-plasma-carrier-thermal-budget.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-hbm-high-stack-thermal-resistance-refresh-limit.node.yml](./03-recursive-decomposition/l6-hbm-high-stack-thermal-resistance-refresh-limit.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-200g-eml-for-1p6t.node.yml](./03-recursive-decomposition/l6-200g-eml-for-1p6t.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-elsfp-optical-power-budget-routing-loss.node.yml](./03-recursive-decomposition/l6-elsfp-optical-power-budget-routing-loss.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-telemetry-int-pfc-provenance-diagnosis.node.yml](./03-recursive-decomposition/l6-telemetry-int-pfc-provenance-diagnosis.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-ib-sharp-nccl-network-offload.node.yml](./03-recursive-decomposition/l6-ib-sharp-nccl-network-offload.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-qualified-cxp-ist-labor.node.yml](./03-recursive-decomposition/l6-qualified-cxp-ist-labor.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-live-site-mop-authoring-approval.node.yml](./03-recursive-decomposition/l6-live-site-mop-authoring-approval.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l6-high-power-short-circuit-lab-capacity.node.yml](./03-recursive-decomposition/l6-high-power-short-circuit-lab-capacity.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hbm-hybrid-bonding-defect-density-yield.node.yml](./03-recursive-decomposition/l7-hbm-hybrid-bonding-defect-density-yield.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hbm-hybrid-bonding-throughput-cost-per-stack.node.yml](./03-recursive-decomposition/l7-hbm-hybrid-bonding-throughput-cost-per-stack.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hbm-stack-thermal-resistance-refresh-guardband.node.yml](./03-recursive-decomposition/l7-hbm-stack-thermal-resistance-refresh-guardband.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-hbm-high-stack-thermal-failure-throttle-pareto.node.yml](./03-recursive-decomposition/l7-hbm-high-stack-thermal-failure-throttle-pareto.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-200g-eml-qualified-leadtime-allocation.node.yml](./03-recursive-decomposition/l7-200g-eml-qualified-leadtime-allocation.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-200g-eml-burnin-yield-field-failure.node.yml](./03-recursive-decomposition/l7-200g-eml-burnin-yield-field-failure.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-elsfp-power-budget-margin-by-platform.node.yml](./03-recursive-decomposition/l7-elsfp-power-budget-margin-by-platform.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-elsfp-routing-split-connector-loss-drift.node.yml](./03-recursive-decomposition/l7-elsfp-routing-split-connector-loss-drift.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-telemetry-mttr-root-cause-coverage.node.yml](./03-recursive-decomposition/l7-telemetry-mttr-root-cause-coverage.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-int-pfc-provenance-production-deployment.node.yml](./03-recursive-decomposition/l7-int-pfc-provenance-production-deployment.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-sharp-nccl-benefit-by-collective-type.node.yml](./03-recursive-decomposition/l7-sharp-nccl-benefit-by-collective-type.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-sharp-sat-flow-resource-utilization.node.yml](./03-recursive-decomposition/l7-sharp-sat-flow-resource-utilization.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-cxp-ist-crew-utilization-backlog.node.yml](./03-recursive-decomposition/l7-cxp-ist-crew-utilization-backlog.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-commissioning-atp-reject-rework-by-crew.node.yml](./03-recursive-decomposition/l7-commissioning-atp-reject-rework-by-crew.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-mop-approval-cycle-time-change-window.node.yml](./03-recursive-decomposition/l7-mop-approval-cycle-time-change-window.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-live-site-mop-failure-rework-incidents.node.yml](./03-recursive-decomposition/l7-live-site-mop-failure-rework-incidents.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-short-circuit-lab-queue-by-equipment-class.node.yml](./03-recursive-decomposition/l7-short-circuit-lab-queue-by-equipment-class.node.yml) |
| node | registered | see file | [03-recursive-decomposition/l7-switchgear-type-test-retest-cycle-time.node.yml](./03-recursive-decomposition/l7-switchgear-type-test-retest-cycle-time.node.yml) |
