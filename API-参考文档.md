# API 参考文档

## 目录

- [工具概览](#工具概览)
- [文档管理工具](#文档管理工具)
- [内容编辑工具](#内容编辑工具)
- [文件夹管理工具](#文件夹管理工具)
- [搜索功能工具](#搜索功能工具)
- [工具功能工具](#工具功能工具)
- [高级功能工具](#高级功能工具)

## 工具概览

飞书 MCP 服务器提供了丰富的工具函数，涵盖文档创建、编辑、搜索等各个方面。所有工具都遵循 MCP 协议规范。

### 工具分类

| 类别 | 工具数量 | 说明 |
|------|---------|------|
| 文档管理 | 3 | 创建、查询、信息获取 |
| 内容编辑 | 6 | 块创建、更新、删除、批量操作 |
| 文件夹管理 | 2 | 列表获取、创建 |
| 搜索功能 | 1 | 文档搜索 |
| 工具功能 | 3 | Wiki转换、图片获取、画板内容 |
| 高级功能 | 4 | 表格、流程图、图片插入、公式 |

## 文档管理工具

### create_feishu_document

创建新的飞书文档。

**参数**:
- `title` (string, 必需): 文档标题
- `folderToken` (string, 必需): 文件夹 Token

**返回**: 创建的文档信息（包含 `objToken`、`document_id`、`url` 等）

**示例**:
```typescript
// AI 工具调用
const result = await callTool('create_feishu_document', {
  title: '我的新文档',
  folderToken: 'folder_token_xxxxx'
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

### get_feishu_document_info

获取文档基本信息，用于验证文档存在性和权限。

**参数**:
- `documentId` (string, 必需): 文档 ID 或 URL（支持完整 URL 和纯 ID）

**返回**: 文档信息（标题、类型、创建时间等）

**示例**:
```typescript
const result = await callTool('get_feishu_document_info', {
  documentId: 'https://xxx.feishu.cn/docx/xxxxx'
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

### get_feishu_document_blocks

获取文档的块结构，用于了解文档层级结构。

**参数**:
- `documentId` (string, 必需): 文档 ID 或 URL

**返回**: 文档块数组，包含完整的块层级结构

**示例**:
```typescript
const blocks = await callTool('get_feishu_document_blocks', {
  documentId: 'docx_xxxxx'
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

## 内容编辑工具

### batch_create_feishu_blocks

批量创建多个文档块，高效创建连续内容。

**参数**:
- `documentId` (string, 必需): 文档 ID
- `parentBlockId` (string, 必需): 父块 ID（通常是文档 ID）
- `blocks` (array, 必需): 块配置数组
  - `blockType` (string): 块类型（text、code、heading1-9、list、image、mermaid）
  - `options` (object): 块选项（根据类型不同而不同）
- `index` (number, 可选): 插入位置索引，默认为 0

**块类型说明**:

**文本块 (text)**:
```typescript
{
  blockType: 'text',
  options: {
    text: {
      textStyles: [
        { text: '普通文本' },
        { text: '粗体文本', style: { bold: true } },
        { equation: '1+2=3' }  // 公式元素
      ],
      align: 1  // 1=左对齐, 2=居中, 3=右对齐
    }
  }
}
```

**代码块 (code)**:
```typescript
{
  blockType: 'code',
  options: {
    code: {
      code: 'console.log("Hello");',
      language: 1,  // 语言代码，0=普通文本, 1=JavaScript, ...
      wrap: false    // 是否自动换行
    }
  }
}
```

**标题块 (heading1-9)**:
```typescript
{
  blockType: 'heading1',  // 或 heading2, heading3, ...
  options: {
    heading: {
      content: '标题文本',
      level: 1,     // 标题级别 1-9
      align: 1      // 对齐方式
    }
  }
}
```

**列表块 (list)**:
```typescript
{
  blockType: 'list',
  options: {
    list: {
      content: '列表项文本',
      isOrdered: false,  // true=有序列表, false=无序列表
      align: 1
    }
  }
}
```

**示例**:
```typescript
const result = await callTool('batch_create_feishu_blocks', {
  documentId: 'docx_xxxxx',
  parentBlockId: 'docx_xxxxx',
  blocks: [
    {
      blockType: 'heading1',
      options: {
        heading: { content: '第一章', level: 1, align: 1 }
      }
    },
    {
      blockType: 'text',
      options: {
        text: {
          textStyles: [{ text: '这是正文内容' }],
          align: 1
        }
      }
    }
  ],
  index: 0
});
```

**实现位置**: `src/mcp/tools/feishuBlockTools.ts`

### update_feishu_block_text

更新块文本内容，支持普通文本和公式元素。

**参数**:
- `documentId` (string, 必需): 文档 ID
- `blockId` (string, 必需): 块 ID
- `textElements` (array, 必需): 文本元素数组
  - `text` (string, 可选): 普通文本
  - `equation` (string, 可选): LaTeX 公式
  - `style` (object, 可选): 文本样式

**示例**:
```typescript
await callTool('update_feishu_block_text', {
  documentId: 'docx_xxxxx',
  blockId: 'block_xxxxx',
  textElements: [
    { text: '这是普通文本' },
    { equation: '\\frac{a}{b}' },  // 数学公式
    { text: '继续文本', style: { bold: true } }
  ]
});
```

**实现位置**: `src/mcp/tools/feishuBlockTools.ts`

### delete_feishu_document_blocks

删除文档块，支持批量删除。

**参数**:
- `documentId` (string, 必需): 文档 ID
- `parentBlockId` (string, 必需): 父块 ID
- `startIndex` (number, 必需): 起始索引
- `endIndex` (number, 必需): 结束索引（不包含）

**示例**:
```typescript
// 删除单个块（索引 0）
await callTool('delete_feishu_document_blocks', {
  documentId: 'docx_xxxxx',
  parentBlockId: 'docx_xxxxx',
  startIndex: 0,
  endIndex: 1
});

// 删除多个块（索引 1-3）
await callTool('delete_feishu_document_blocks', {
  documentId: 'docx_xxxxx',
  parentBlockId: 'docx_xxxxx',
  startIndex: 1,
  endIndex: 4
});
```

**实现位置**: `src/mcp/tools/feishuBlockTools.ts`

## 文件夹管理工具

### get_feishu_folder_files

获取文件夹中的文件列表。

**参数**:
- `folderToken` (string, 必需): 文件夹 Token
- `orderBy` (string, 可选): 排序方式，默认 `EditedTime`
- `direction` (string, 可选): 排序方向，默认 `DESC`

**返回**: 文件列表，包含文件信息和元数据

**示例**:
```typescript
const files = await callTool('get_feishu_folder_files', {
  folderToken: 'folder_token_xxxxx',
  orderBy: 'CreatedTime',
  direction: 'DESC'
});
```

**实现位置**: `src/mcp/tools/feishuFolderTools.ts`

### create_feishu_folder

创建新文件夹。

**参数**:
- `parentFolderToken` (string, 必需): 父文件夹 Token
- `name` (string, 必需): 文件夹名称

**返回**: 创建的文件夹信息（包含 `token`、`url` 等）

**示例**:
```typescript
const folder = await callTool('create_feishu_folder', {
  parentFolderToken: 'folder_token_xxxxx',
  name: '新文件夹'
});
```

**实现位置**: `src/mcp/tools/feishuFolderTools.ts`

## 搜索功能工具

### search_feishu_documents

搜索飞书文档。

**参数**:
- `searchKey` (string, 必需): 搜索关键字
- `count` (number, 可选): 每页数量，默认 50，最大 200

**返回**: 搜索结果数组

**示例**:
```typescript
const results = await callTool('search_feishu_documents', {
  searchKey: 'API设计',
  count: 50
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

## 工具功能工具

### convert_feishu_wiki_to_document_id

将飞书 Wiki 链接转换为文档 ID。

**参数**:
- `wikiUrl` (string, 必需): Wiki 链接或 Token

**返回**: 文档 ID

**示例**:
```typescript
const docId = await callTool('convert_feishu_wiki_to_document_id', {
  wikiUrl: 'https://xxx.feishu.cn/wiki/xxxxx'
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

### get_feishu_image_resource

获取图片资源。

**参数**:
- `mediaId` (string, 必需): 图片媒体 ID
- `extra` (string, 可选): 额外参数

**返回**: 图片的 Base64 编码

**示例**:
```typescript
const imageBase64 = await callTool('get_feishu_image_resource', {
  mediaId: 'media_id_xxxxx'
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

### get_feishu_whiteboard_content

获取画板内容，包括流程图、思维导图等。

**参数**:
- `whiteboardId` (string, 必需): 画板 ID 或 URL

**返回**: 画板节点数据

**示例**:
```typescript
const content = await callTool('get_feishu_whiteboard_content', {
  whiteboardId: 'https://xxx.feishu.cn/board/xxxxx'
});
```

**实现位置**: `src/mcp/tools/feishuTools.ts`

## 高级功能工具

### create_feishu_table

创建表格，支持复杂的单元格内容。

**参数**:
- `documentId` (string, 必需): 文档 ID
- `parentBlockId` (string, 必需): 父块 ID
- `columnSize` (number, 必需): 列数
- `rowSize` (number, 必需): 行数
- `cells` (array, 可选): 单元格配置数组
  - `coordinate` (object): 坐标 `{row: number, column: number}`
  - `content` (object): 单元格内容（支持所有块类型）
- `index` (number, 可选): 插入位置索引

**单元格内容示例**:
```typescript
{
  coordinate: { row: 0, column: 0 },
  content: {
    blockType: 'text',
    options: {
      text: {
        textStyles: [{ text: '单元格内容' }],
        align: 1
      }
    }
  }
}
```

**示例**:
```typescript
const table = await callTool('create_feishu_table', {
  documentId: 'docx_xxxxx',
  parentBlockId: 'docx_xxxxx',
  columnSize: 3,
  rowSize: 2,
  cells: [
    {
      coordinate: { row: 0, column: 0 },
      content: {
        blockType: 'text',
        options: {
          text: {
            textStyles: [{ text: '标题1' }],
            align: 1
          }
        }
      }
    },
    {
      coordinate: { row: 0, column: 1 },
      content: {
        blockType: 'text',
        options: {
          text: {
            textStyles: [{ text: '标题2' }],
            align: 1
          }
        }
      }
    }
  ]
});
```

**实现位置**: `src/mcp/tools/feishuBlockTools.ts`

### upload_and_bind_image_to_block

上传图片并绑定到块。

**参数**:
- `documentId` (string, 必需): 文档 ID
- `parentBlockId` (string, 必需): 父块 ID
- `imagePathOrUrl` (string, 必需): 图片路径或 URL
- `fileName` (string, 可选): 图片文件名
- `width` (number, 可选): 图片宽度
- `height` (number, 可选): 图片高度
- `index` (number, 可选): 插入位置索引

**说明**:
- 本地运行：支持本地绝对路径和 HTTP/HTTPS URL
- 服务器环境：仅支持 HTTP/HTTPS URL（由于参数长度限制）

**示例**:
```typescript
const result = await callTool('upload_and_bind_image_to_block', {
  documentId: 'docx_xxxxx',
  parentBlockId: 'docx_xxxxx',
  imagePathOrUrl: 'https://example.com/image.png',
  fileName: 'example.png',
  width: 500,
  height: 300,
  index: 0
});
```

**实现位置**: `src/mcp/tools/feishuBlockTools.ts`

### 公式支持

在文本块中可以混合使用普通文本和公式元素。

**公式语法**: LaTeX 语法

**示例**:
```typescript
{
  blockType: 'text',
  options: {
    text: {
      textStyles: [
        { text: '公式示例：' },
        { equation: '1+2=3' },
        { text: '，分数：' },
        { equation: '\\frac{a}{b}' },
        { text: '，根号：' },
        { equation: '\\sqrt{x}' }
      ],
      align: 1
    }
  }
}
```

### Mermaid 图表支持

支持创建 Mermaid 图表（流程图、时序图、思维导图等）。

**参数**:
- `documentId` (string, 必需): 文档 ID
- `parentBlockId` (string, 必需): 父块 ID
- `mermaidCode` (string, 必需): Mermaid 代码
- `index` (number, 可选): 插入位置索引

**示例**:
```typescript
const result = await callTool('create_feishu_mermaid_block', {
  documentId: 'docx_xxxxx',
  parentBlockId: 'docx_xxxxx',
  mermaidCode: `
    graph TD
      A[开始] --> B{判断}
      B -->|是| C[操作1]
      B -->|否| D[操作2]
      C --> E[结束]
      D --> E
  `,
  index: 0
});
```

**实现位置**: `src/mcp/tools/feishuBlockTools.ts`

## 样式支持

### 文本样式

支持以下文本样式：

- **粗体** (`bold: true`)
- **斜体** (`italic: true`)
- **下划线** (`underline: true`)
- **删除线** (`strikethrough: true`)
- **行内代码** (`code_inline: true`)

### 文本颜色

支持以下颜色：
- 0: 默认颜色
- 1: 灰色
- 2: 棕色
- 3: 橙色
- 4: 黄色
- 5: 绿色
- 6: 蓝色
- 7: 紫色

### 对齐方式

- 1: 左对齐
- 2: 居中
- 3: 右对齐

## 错误处理

所有工具函数都包含错误处理机制：

1. **参数验证**: 使用 Zod 进行参数验证
2. **API 错误**: 捕获并格式化飞书 API 错误
3. **日志记录**: 记录详细的错误日志
4. **友好提示**: 返回用户友好的错误消息

---

**相关文档**:
- [核心模块详解](核心模块详解)
- [最佳实践](最佳实践)
- [开发者指南](开发者指南)

