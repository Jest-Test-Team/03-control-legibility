# Control Legibility

**中文名稱：** 控制系統可理解性稽核  
**建築學來源：** Building Management System Legibility（建築控制可理解性）

## 核心問題

> 系統為什麼處於目前狀態，且操作人員能否在壓力下解釋、修改與回滾？

## Problem statement

feature flags、IAM、WAF、service mesh、Kubernetes operators 與應用設定相互疊加，造成控制因果不可見。

## Inputs

- IAM policies
- feature flags
- Kubernetes resources
- WAF/API gateway rules
- IaC state
- audit logs


## Outputs

- Causal Explanation Graph
- Policy conflict list
- 控制深度與 bus factor
- 可回滾性評分


## Primary metrics

| Metric ID | 初始用途 |
|---|---|
| `control_depth` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `policy_overlap` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `unknown_override_count` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `rollback_steps` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `explanation_coverage` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |


## MVP scope

1. 匯入多層 policy
2. 正規化 allow/deny/override
3. 建立因果圖
4. 回答 why/why-not query


## Out of scope for MVP

- 自動執行高風險變更
- 以單一分數取代專業審查
- 未經授權蒐集個人、員工、病患或客戶敏感資料
- 宣稱已建立普遍適用的因果關係

## Repository contract

- `project.yaml`：machine-readable project manifest
- `api/openapi.yaml`：最小 ingestion / assessment API
- `schemas/event.schema.json`：事件資料契約
- `docs/architecture.md`：邊界、資料流與 implementation slices
- `docs/threat-model.md`：安全、隱私與濫用風險
- `examples/sample-event.json`：合成資料範例

## First implementation milestone

先完成 **single-tenant, synthetic-data, read-only analysis**。在證據追溯、權限、資料保留與人工覆核尚未建立前，不進入真實組織或個人資料環境。
