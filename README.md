# Vocab Studio (Static Web Edition)

纯静态部署版 **1K–20K 大范围无水分英语词汇诊断与语境微阅读工作台**（零后端，直接托管于 GitHub Pages）。

## 功能特点

- **1K–20K 大范围词汇量测试**：基于清洗后的 10,362 个 COCA/BNC 标定原形词，支持 **英英释义（Monolingual）** 与 **英中释义（Bilingual）** 双模式、60/100/140/200 四档题量、四选一猜测校正与 95% 置信区间。
- **语境微阅读 & 自由粘贴英文文章**：支持点词即查（英英 + 中文 + 词频）、手滑一键撤销标记。
- **隐私友好持久化**：个人历史记录与生词账本默认仅保存在本地浏览器 `localStorage`，支持一键导出/导入 JSON 备份及可选的私有 GitHub Gist 跨设备同步。

## 数据致谢

- 词库由开源项目 [ECDICT](https://github.com/skywind3000/ECDICT)（MIT License）经词频与主流词性清洗生成，不包含任何个人数据。
