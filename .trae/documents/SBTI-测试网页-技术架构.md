## 1. 架构设计

```mermaid
flowchart TB
  U["用户(浏览器)"] --> UI["静态前端(HTML/CSS/JS)"]
  UI --> R["规则引擎(前端 JS)"]
  UI --> S["本地存储(localStorage)"]
  UI --> D["下载导出(JSON 文件)"]
```

## 2. 技术说明
- 前端：原生 HTML5 + CSS3 + Vanilla JavaScript（无构建、无依赖）
- 数据：浏览器内存态 + localStorage（可选）
- 后端：无
- 外部服务：无（离线可用）

## 3. 路由定义
| 路由 | 目的 |
|---|---|
| /index.html | 单页自测与结果展示 |

## 4. API 定义
无（纯前端离线应用）。

## 5. 数据模型（前端）
### 5.1 数据模型定义

```mermaid
erDiagram
  SBTI_ASSESSMENT {
    string companyName
    string sector
    int baseYear
    int targetYear
    string targetType
    float scope1
    float scope2
    float scope3
    float reductionPercent
    string unit
    string notes
  }
```

### 5.2 导出文件结构（JSON）
- 顶层字段：meta（版本、生成时间）、input（用户输入）、result（结论、命中规则、建议）
- 兼容性：字段命名采用小驼峰，便于后续接入其它系统

