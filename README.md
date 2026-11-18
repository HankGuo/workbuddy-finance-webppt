# WorkBuddy 财务课件（WebPPT 翻页版）

> 📌 **课件源文件 · 静态部署** —— 本仓库是线下工作坊课件的源码：**代码基本冻结，内容随课程版本更新**。
> 课件随 WorkBuddy 财务工作坊交付；主站与更多内容见 [aichi.food](https://aichi.food)。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> 财务人用 WorkBuddy 工作坊课件 · 浏览器翻页版（HTML 单页）

## 这是什么

这是 [WorkBuddy](https://webppt.aichi.food/workbuddy-finance/) 财务工作坊的**课堂演示翻页版**。

- 整本课件做在一个 HTML 文件里
- 双击 `index.html` 即可在浏览器打开，**无需任何后端 / 任何依赖**
- 翻页、目录、键盘快捷键全部内置

## 文件结构

```
workbuddy-finance-webppt/
├── index.html          ← 课件主文件（79 KB，单页全量）
├── demo-live/          ← 真实任务的原始数据
│   ├── accrual.csv
│   ├── ap_aging.csv
│   ├── bank_side.csv
│   ├── book_side.csv
│   ├── live-demo-full.html
│   ├── live-demo-output.html
│   ├── rollforward.csv
│   ├── tb.csv
│   ├── variance.csv
│   ├── voucher.csv
│   ├── run_demo.py
│   └── run_demo_full.py
└── README.md
```

## 在线访问

> 注意：这是独立仓库的版本，跟 [webppt 聚合站](https://webppt.aichi.food/workbuddy-finance/) 下的同名主题是**独立维护**的两份内容。如有出入，以聚合站版本为准。

## 使用方式

1. 直接双击 `index.html`，浏览器打开即可
2. 课堂演示时建议用 `live-demo-full.html`（完整交互版）
3. 配套数据放在 `demo-live/` 目录，配合 `run_demo.py` 可重新跑出结果

## License

[MIT](LICENSE) — 自由使用、修改、转发。
