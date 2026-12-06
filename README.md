# 🐱 MoneyLens v2 — 本地优先的跨平台个人账单智能分析助手

[![PWA Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-4361ee?logo=googlechrome&logoColor=white)](https://yang79726.github.io/moneylens2/)
[![Build APK](https://img.shields.io/github/actions/workflow/status/yang79726/moneylens2/build-apk.yml?label=Android%20APK%20Build&logo=android)](https://github.com/yang79726/moneylens2/actions/workflows/build-apk.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

> 🏆 **2026 年中国大学生计算机设计大赛省级一等奖作品** · 兰州大学  
> 🔗 **在线体验（PWA 网页版）**：[https://yang79726.github.io/moneylens2/](https://yang79726.github.io/moneylens2/)  
> 📌 **初代原型**：从 Python + Flet 架构演进而来，v1 原型仓库见 [`yang79726/moneylens`](https://github.com/yang79726/moneylens)

---

## 📖 项目简介

**MoneyLens v2** 是一款坚持 **“本地优先（Local-First）与数据隐私零上传”** 理念的跨平台个人账单分析与消费行为洞察助手。支持一键导入 **微信支付**（`.xlsx` / `.xls` / `.csv`）与 **支付宝**（`.csv`）原始交易账单，全部解析、去重、分类与 IndexedDB 持久化均在用户设备本地完成，无需后端服务器即可通过浏览器 PWA 或离线 Android APK 使用。

### 为什么从 v1 (`moneylens`) 升级到 v2 (`moneylens2`)？

| 对比维度 | v1 (`moneylens`) | v2 (`moneylens2`) |
| :--- | :--- | :--- |
| **技术架构** | Python + Flet + Pandas + OpenPyXL | 纯前端 SPA/PWA (`index.html` + Service Worker + IndexedDB) + Android WebView |
| **交互可视化** | 文本/进度条模拟图表 | **ECharts 5.5** 8 大交互式专业图表（旭日图、桑葚图、日历热力图等） |
| **离线持久化** | 无持久化，每次重启需重新导入 | **IndexedDB 多会话历史管理** + 追加导入 + Service Worker 离线缓存 |
| **分发部署** | 需配置 Python / Flutter 环境 | **GitHub Pages 即开即用** + GitHub Actions 自动构建离线 **Android APK** |

---

## ✨ 核心功能

- **🔒 100% 本地解析与隐私保护**
  - 所有账单读取与计算均在浏览器 / 本地 WebView 中完成，**零数据上传服务器**。
  - 支持 **隐私脱敏模式**（自动掩码交易对方敏感名称）、**追加导入模式**与本地多会话历史记录切换（IndexedDB `MoneyLens` 数据库）。
- **📂 跨平台账单兼容与编码自适配**
  - **支付宝 `.csv`**：支持引号字段智能切分，自动适配 `UTF-8`（含 BOM）与 `GBK` 编码及表头定位。
  - **微信支付 `.xlsx` / `.xls` / `.csv`**：集成 SheetJS（`xlsx`）自动定位表头行与清洗金额字段。
  - **自动去重**：按交易时间、交易对方与金额去重；内置 **「🎮 体验演示数据」** 一键预览全套看板。
- **🏷️ 智能分类与多维行为洞察**
  - 内置覆盖 **8 大主类（交通出行、网购消费、餐饮美食、休闲娱乐、生活服务、教育培训、医疗健康、理财转账）** 的细粒度规则分类器。
  - 自动统计月度 / 总计 **总支出、日均支出、恩格尔系数、交易笔数**，结合深夜（22:00–04:00）消费占比生成消费画像（「食堂战神」「深夜购物狂」「精致利己」「稳健派」）。
- **🍚 “生理性”生存成本换算与 AI 猫猫理财官**
  - 将抽象金额换算为等效搬砖工时（按 ¥20/小时）与等价大米重量（按 ¥2.6/斤）及可维持口粮天数。
  - 根据消费基准线波动与画像生成动态情绪与幽默/理性消费建议。
- **📈 8 大 ECharts 交互式可视化图表**
  - **月度趋势**（折线/柱状变化）
  - **支出结构**（主分类饼图）
  - **分类排行**（子分类排行）
  - **商家排行**（消费 TOP 商家）
  - **穿透图**（Sunburst 旭日图：主类 → 子类多级下钻）
  - **流向图**（Sankey 桑葚图：支付平台 → 消费类别资金流向）
  - **大额分布**（大额消费定位）
  - **日历热力**（每日支出热力分布）
- **📄 独立报告导出与离线 Android App**
  - 一键生成独立 HTML 财务分析报告、导出/复制数据文件及调用系统分享。
  - `android/` 目录搭配 `android/bundle-offline.sh` 可将 ECharts 与 SheetJS 本地化打包为完全离线可用的 Android APK。

---

## 📁 目录结构

```text
moneylens2/
├── index.html                        # 核心应用（解析器、分类器、KPI 引擎、ECharts 与 UI）
├── manifest.json                     # PWA 清单配置
├── sw.js                             # Service Worker 离线缓存脚本
├── icons/                            # PWA 与桌面图标资源
├── android/
│   ├── bundle-offline.sh             # 离线资源本地化脚本（打包 ECharts & SheetJS 至 assets）
│   └── app/                          # Android WebView 工程源码
└── .github/workflows/build-apk.yml   # GitHub Actions 自动构建 Debug APK 工作流
```

---

## 🚀 使用与本地运行

### 1. 直接在线使用（PWA）
访问 **[https://yang79726.github.io/moneylens2/](https://yang79726.github.io/moneylens2/)**，在手机或桌面浏览器中点击「添加到主屏幕」即可作为独立应用离线使用。

### 2. 本地静态预览
```bash
git clone https://github.com/yang79726/moneylens2.git
cd moneylens2
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

### 3. Android APK 构建
每次推送到 `main` 分支会自动触发 [`.github/workflows/build-apk.yml`](./.github/workflows/build-apk.yml)，运行 `android/bundle-offline.sh` 下载离线依赖并使用 Gradle 构建 APK，产物可在 GitHub Actions 的 Artifacts（`MoneyLens-APK`）下载。

---

## 🌍 Overview (English)

**MoneyLens v2** is a local-first, privacy-preserving personal finance analyzer built as a zero-backend Progressive Web App (PWA) and offline Android WebView application. It parses Alipay (`.csv`) and WeChat Pay (`.xlsx`/`.csv`) statements entirely client-side, performs automatic deduplication and two-tier categorization, persists multi-session history via IndexedDB, and renders 8 interactive ECharts visualizations (including Sunburst, Sankey, and Calendar Heatmaps) alongside intuitive physiological cost conversions.

---

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
