# Markdown转Notion转换器 Markdown To Notion

一个将Markdown内容转换为Notion API兼容格式的MCP服务器，适用于内容管理和开发集成。
An MCP server that converts Markdown content to Notion API-compatible formats, suitable for content management and development integration.## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| markdown-to-notion | Convert markdown content to notion json page content |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777316659401731](https://mcp.xiaobenyang.com/inspector/1777316659401731)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777316659401731](https://mcp.xiaobenyang.com/inspector/1777316659401731)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "Markdown转Notion转换器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777316659401731/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "Markdown转Notion转换器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777316659401731/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "Markdown转Notion转换器": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777316659401731",
          },
          "transport": "stdio"
        }
      }
}

```
