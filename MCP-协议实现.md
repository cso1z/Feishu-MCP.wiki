# MCP 协议实现

## 目录

- [MCP 协议简介](#mcp-协议简介)
- [协议架构](#协议架构)
- [传输层实现](#传输层实现)
- [工具注册机制](#工具注册机制)
- [消息处理流程](#消息处理流程)

## MCP 协议简介

Model Context Protocol (MCP) 是由 Anthropic 开发的一种开放协议，用于 AI 模型与外部系统进行交互。它允许 AI 工具（如 Cursor、Windsurf）通过标准化的接口访问外部数据和服务。

### 核心特性

1. **标准化接口**: 统一的 JSON-RPC 2.0 协议
2. **双向通信**: 支持服务器推送和客户端请求
3. **工具调用**: AI 可以调用预定义的工具函数
4. **上下文管理**: 支持资源管理和上下文传递

### 协议版本

本项目使用 `@modelcontextprotocol/sdk` 版本 `^1.17.5`，实现 MCP 协议的最新规范。

## 协议架构

### 协议层次

```
┌─────────────────────────────────────┐
│      AI 工具层 (客户端)              │
│   (Cursor, Windsurf, Cline等)      │
└──────────────┬──────────────────────┘
               │ JSON-RPC 2.0
               │ (请求/响应)
               ▼
┌─────────────────────────────────────┐
│     传输层 (Transport Layer)        │
│  - SSE (Server-Sent Events)        │
│  - Stdio (标准输入输出)              │
│  - Streamable HTTP                  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│     MCP 服务器层 (Server Layer)      │
│  - 工具注册                         │
│  - 请求路由                         │
│  - 响应处理                         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│      应用层 (Application Layer)      │
│  - 飞书 API 调用                    │
│  - 业务逻辑处理                     │
└─────────────────────────────────────┘
```

## 传输层实现

### SSE (Server-Sent Events)

**用途**: HTTP 模式下的长连接通信

**实现**:
```typescript
// 文件位置: src/server.ts
app.get('/sse', async (req: Request, res: Response) => {
  const sseTransport = new SSEServerTransport('/messages', res);
  const server = new FeishuMcp();
  await server.connect(sseTransport);
});

app.post('/messages', async (req: Request, res: Response) => {
  const sessionId = req.query.sessionId as string;
  const transport = connectionManager.getTransport(sessionId);
  await transport.handlePostMessage(req, res);
});
```

**特点**:
- 服务器主动推送消息
- 客户端通过 POST 请求响应
- 支持会话管理
- 适合 Web 环境

### Stdio (标准输入输出)

**用途**: CLI 模式下的进程间通信

**实现**:
```typescript
// 文件位置: src/index.ts
if (isStdioMode) {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}
```

**特点**:
- 不占用网络端口
- 适合嵌入式场景
- 简单可靠
- 适合命令行工具

### Streamable HTTP

**用途**: HTTP 模式下的双向通信

**实现**:
```typescript
// 文件位置: src/server.ts
app.post('/mcp', async (req, res) => {
  const sessionId = req.headers['mcp-session-id'] as string;
  let transport: StreamableHTTPServerTransport;
  
  if (sessionId && transports[sessionId]) {
    transport = transports[sessionId];
  } else if (!sessionId && isInitializeRequest(req.body)) {
    transport = new StreamableHTTPServerTransport({
      sessionIdGenerator: () => randomUUID(),
      onsessioninitialized: (sessionId) => {
        transports[sessionId] = transport;
      }
    });
    const server = new FeishuMcp();
    await server.connect(transport);
  }
  
  await transport.handleRequest(req, res, req.body);
});
```

**特点**:
- 使用标准 HTTP POST
- 支持会话管理
- 适合 RESTful 环境

## 工具注册机制

### 工具定义

工具函数通过 `server.tool()` 方法注册：

```typescript
// 文件位置: src/mcp/tools/feishuTools.ts
server.tool(
  'create_feishu_document',
  '创建新的飞书文档',
  {
    title: z.string().describe('文档标题'),
    folderToken: z.string().describe('文件夹Token')
  },
  async ({ title, folderToken }) => {
    // 工具实现
    const result = await feishuService.createDocument(title, folderToken);
    return {
      content: [
        {
          type: 'text',
          text: JSON.stringify(result, null, 2)
        }
      ]
    };
  }
);
```

### 参数验证

使用 Zod 进行参数验证：

```typescript
import { z } from 'zod';

const DocumentIdSchema = z.string()
  .min(1, '文档ID不能为空')
  .describe('文档ID或URL');

server.tool(
  'get_feishu_document_info',
  '获取文档信息',
  {
    documentId: DocumentIdSchema
  },
  async ({ documentId }) => {
    // documentId 已经通过验证
  }
);
```

### 工具分类

工具函数按照功能分类到不同文件：

- `feishuTools.ts`: 基础文档操作
- `feishuBlockTools.ts`: 文档块操作
- `feishuFolderTools.ts`: 文件夹操作

### 工具注册流程

```typescript
// 文件位置: src/mcp/feishuMcp.ts
export class FeishuMcp extends McpServer {
  constructor() {
    super(serverInfo, serverOptions);
    this.initFeishuService();
    this.registerAllTools();
  }

  private registerAllTools(): void {
    registerFeishuTools(this, this.feishuService);
    registerFeishuBlockTools(this, this.feishuService);
    registerFeishuFolderTools(this, this.feishuService);
  }
}
```

## 消息处理流程

### 请求处理

```
1. AI 工具发起工具调用请求
   ↓
2. 传输层接收 JSON-RPC 请求
   ↓
3. MCP 服务器解析请求
   {
     "jsonrpc": "2.0",
     "id": 1,
     "method": "tools/call",
     "params": {
       "name": "create_feishu_document",
       "arguments": {
         "title": "我的文档",
         "folderToken": "folder_xxxxx"
       }
     }
   }
   ↓
4. 查找对应的工具函数
   ↓
5. 验证参数（使用 Zod）
   ↓
6. 执行工具函数
   ↓
7. 处理结果并返回
   {
     "jsonrpc": "2.0",
     "id": 1,
     "result": {
       "content": [
         {
           "type": "text",
           "text": "{...}"
         }
       ]
     }
   }
```

### 错误处理

```typescript
// 工具函数中的错误处理
server.tool('some_tool', '...', {...}, async (params) => {
  try {
    const result = await someOperation(params);
    return {
      content: [{ type: 'text', text: JSON.stringify(result) }]
    };
  } catch (error) {
    Logger.error('工具执行失败:', error);
    const errorMessage = formatErrorMessage(error);
    return {
      content: [
        {
          type: 'text',
          text: `工具执行失败: ${errorMessage}`
        }
      ],
      isError: true
    };
  }
});
```

### 日志系统集成

MCP 协议支持日志消息：

```typescript
// 文件位置: src/server.ts
Logger.info = (...args: any[]) => {
  server.server.sendLoggingMessage({
    level: 'info',
    data: args
  });
};

Logger.error = (...args: any[]) => {
  server.server.sendLoggingMessage({
    level: 'error',
    data: args
  });
};
```

## 协议细节

### JSON-RPC 2.0

MCP 基于 JSON-RPC 2.0 协议：

**请求格式**:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "tool_name",
    "arguments": {}
  }
}
```

**响应格式**:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "..."
      }
    ]
  }
}
```

**错误格式**:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32603,
    "message": "Internal error",
    "data": "..."
  }
}
```

### 初始化流程

```
1. 客户端发送 initialize 请求
   ↓
2. 服务器响应能力声明
   {
     "capabilities": {
       "tools": {},
       "logging": {}
     },
     "serverInfo": {
       "name": "Feishu MCP Server",
       "version": "0.1.6"
     }
   }
   ↓
3. 客户端发送 initialized 通知
   ↓
4. 服务器可以开始处理工具调用
```

---

**相关文档**:
- [架构设计](架构设计)
- [核心模块详解](核心模块详解)
- [开发者指南](开发者指南)

