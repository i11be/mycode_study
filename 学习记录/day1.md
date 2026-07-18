# 初识coding agent
## 选择 coding agent
写的代码非常方便验证正确性，可以自己验证自己的输出，可以循环优化；
学习agent架构最理想的沙盘

##  spec模式

##  给opencode新增MCP服务
- 在项目目录创建opencode.jsonc文件
- 写入配置：
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}

**已经接入的MCP：**
- context7：一个面向AI编程助手的实时文档检索服务

# LLM API与对话管理器
##  使用postman独自调用大模型的接口
1，@ai-sdk/openai-compatible，说明是 OpenAI 兼容格式，认证就用 Authorization: Bearer；
标注了 @ai-sdk/anthropic 的（如 Qwen）才用 X-Api-Key。

2，Body 的字段（messages、model、max_tokens 等）
遵循 OpenAI Chat Completions API 标准格式。任何一个 "OpenAI-compatible" 的端点都用这套字段；
**OpenAI的官方文档：**
- Chat Completions API：https://platform.openai.com/docs/api-reference/chat/create
- Message Object：https://platform.openai.com/docs/api-reference/chat/object

3，详细内容
- POST：https://opencode.ai/zen/go/v1/chat/completions
- Headers:**请求头，描述这个请求怎么处理**
Content-Type: application/json，告诉服务器"我发给你的 Body 数据是 JSON 格式"
Authorization：Bearer your key，服务器收到后从 header 里取出你的 Key，验证你有没有权限调用这个接口
- body:**raw表示原样发送**
{
    "max_tokens": 1024,
    "messages": [
        {
            "content": "Hello, world",
            "role": "user"
        }
    ],
    "model": "deepseek-v4-pro"
}

4，模型返回的字段有些值得注意
- message.role：assistant表示模型回复
- message.content
- message.reasoning_content：模型的思考链

**OpenAI API的标准中，content有两种类型：**字符串和数组，deepseek纯文本，默认返回的是字符串
**调用工具时不走content字段，走tool_calls字段，并且此时content字段为null**

5，加入其他字段
- system
- stream:true
使用流式输出，最后一段返回的字段中有finish_reason表示输出完成

##  对LLM做一层封装
- 上层代码定义自己的类型，消息，流式事件等
- 底层代码选择LLM

## 从单轮到多轮
每次调用API发送历史对话；
在客户端维护完整的消息列表




