# 历史学习助手 · 部署说明

[https://dashboard.render.com/web/srv-d93naohkh4rs73dlaua0](https://history-learning-jd6z.onrender.com)

一个整合了五个历史学习工具(章节笔记 / 材料题陪练 / 中外贯通 / 小论文陪练 / 辨析检查)的网页应用。
前端是单个 `index.html`;后端 `app.py` 是一个极简转发服务,用来解决浏览器直连大模型的跨域(CORS)问题,并让网站可以公开部署。

- 默认接入 **DeepSeek**(可在网页里切换 OpenAI / Kimi / 智谱 / 自定义)。
- **API Key 不会被服务器存储或记录**,仅在每次请求中用于转发。
- 支持流式回复、五色批注渲染、一键导出美观 PDF。

---

