# AI Form Assistant

面向 ITSM / ERP / CRM / OA 的独立 Tampermonkey 智能填单助手。

## 安装
1. 在浏览器安装 Tampermonkey。
2. [打开脚本](https://raw.githubusercontent.com/qingfeng7512-lab/ai-form-assistant/main/ai-form-assistant.user.js)，确认安装。
3. 建议在 Tampermonkey 设置中将脚本匹配范围限制为经授权的业务域名。当前默认匹配 HTTPS 页面和本机 HTTP。
4. 打开目标页面，点击右下角「AI 填单」。

## 使用
- 在模型配置中填写 Base URL（例如 https://api.openai.com/v1）、模型名称和 API Key。地址末尾无需填写 /chat/completions。
- 保存地址和模型；Key 仅当前页面会话内使用，刷新后重新输入。
- 选择目标表单，扫描字段。
- 输入自然语言任务或导入 CSV / JSON 数据。
- 点击生成填写方案，确认数据发送授权，检查模型输出并勾选字段。
- 应用填写方案并检查回读结果，最后人工保存。
- 批量模式逐条切换记录；新页面可能需要重新导入数据。

## 数据格式
CSV（UTF-8，可由 Excel 另存为 CSV）：

```csv
标题,描述
打印机异常,无法连接办公室打印机
网络异常,无法访问内部系统
```

JSON：

```json
[{"标题":"打印机异常","描述":"无法连接办公室打印机"}]
```

## 安全与限制
- 不执行模型生成的代码；仅校验并应用白名单字段 ID 与类型。
- 默认不会点击保存或提交，但目标网页自己的事件处理可能触发自动保存。请先在测试环境验证。
- 模型服务会收到字段标签、选项、任务和当前导入记录，不主动采集已有字段值；选项和标签也可能包含敏感数据，发送前必须确认授权。
- 当前版本使用 GM_xmlhttpRequest 并允许自定义服务域名（@connect *）；建议按实际部署缩小 @connect 与 @match 范围。HTTPS 为默认，允许本机 HTTP 调试。
- 不保存 API Key，不在仓库提交凭据。企业部署推荐受控 API 代理与域名白名单。
- 目前支持标准 HTML input / select / textarea；React/Vue 的原生控件需要实际验证。Ant Design、Element Plus 等自定义下拉框、iframe、Shadow DOM 业务表单尚未适配。
- 尚未进行真实浏览器 E2E、模型连通性和业务系统测试。

## 版本规划
- 0.1：表单扫描、模型连接、结构化预览、CSV/JSON 导入及人工逐条应用。
- 0.2：自定义控件适配、域名授权管理、字段规则与本地映射模板、Playwright 回归测试。
- 0.3：XLSX 导入、批量任务队列、失败重试、审计记录与显式提交授权。
