# Web2LLM

一个可在本机运行的开源实验，把公开网页的正文转换为 Markdown、纯文本或 JSON，方便阅读、检索和构建 LLM/RAG 流程。没有官方托管端点、试用密钥或付费套餐。

## 本机运行

```sh
python -m pip install -r requirements.txt
python web2llm.py
```

打开 [本机工具页](http://127.0.0.1:9528/)。如果确实需要代理，可自行设置 `WEB2LLM_PROXY`；默认直连。优先用你有权处理的公开网页，遵守网站条款及访问频率限制。

这个原型默认只监听本机。不要将现有 URL 抓取服务直接暴露给不受信任的公网上的请求；它尚未经过生产安全审计。它也不保证能提取所有动态页面、登录内容或付费内容。

**English:** A local, open-source experiment for turning public web pages into Markdown, plain text, or JSON. No hosted service or subscription is offered.

[MIT License](LICENSE)
