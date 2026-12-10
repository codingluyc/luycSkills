# 图表语法速查（diagram-as-code）

可运行示例，照着改即可。所有 Mermaid 代码块用 ` ```mermaid ` 包裹、PlantUML 用 ` ```plantuml ` 包裹。

## 一、Mermaid（首选）

### 流程图 flowchart

```
flowchart TD
    A[源报文] --> B{识别格式}
    B -- JSON --> C[归一化 JSON]
    B -- XML --> D[XML→JSON]
    C --> E[JSONata 求值]
    D --> E
    E --> F[目标格式序列化]
    F --> G[输出]
```

要点：`TD` 自上而下（可用 `LR`）；`{菱形}` 判断、`[方框]` 步骤、`-->` 箭头、`-- 标签 -->` 带标签箭头。

### 时序图 sequenceDiagram

```
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant B as 后端
    U->>F: 粘贴报文
    F->>B: POST /api/format/detect
    B-->>F: {format: JSON}
    F->>B: POST /api/convert
    B-->>F: {result}
    F-->>U: 显示结果
```

要点：`->>` 实线调用、`-->>` 虚线返回；`participant X as 别名` 起别名。

### 思维导图 mindmap

```
mindmap
  root((协议转换工具))
    输入
      格式识别
        JSON
        XML
    转换
      JSONata 引擎
      可视化映射
    输出
      JSON
      XML
```

要点：缩进表示层级；`root((...))` 根节点用双圆括号。

### UML 类图 classDiagram

```
classDiagram
    class FormatDetector {
        +detect(String content) Format
    }
    class ConvertService {
        +convert(ConvertRequest) ConvertResponse
    }
    class XmlJsonConverter {
        +toJson(String) Map
        +toXml(Map) String
    }
    ConvertService --> FormatDetector : 使用
    ConvertService --> XmlJsonConverter : 使用
```

要点：`+方法(参数) 返回`；`-->` 关联、`<|--` 继承、`*--` 组合。

### 状态图 stateDiagram-v2

```
stateDiagram-v2
    [*] --> 识别格式
    识别格式 --> 归一化JSON
    归一化JSON --> JSONata求值
    JSONata求值 --> 序列化输出
    序列化输出 --> [*]
```

### ER 图 erDiagram

```
erDiagram
    CONVERSION_RULE {
        bigint id PK
        string name
        string jsonata
        string mapping
    }
```

要点：字段 `类型 名 约束`；关系 `A ||--o{ B : 说明`。

### 甘特图 gantt

```
gantt
    title 开发计划
    dateFormat YYYY-MM-DD
    section 后端
    格式识别 :a1, 2026-12-01, 2d
    转换服务 :a2, after a1, 3d
    section 前端
    页面    :a3, after a2, 2d
```

### 饼图 pie

```
pie title 测试分布
    "单元测试" : 20
    "接口测试" : 5
    "集成测试" : 2
```

## 二、PlantUML（补完整 UML，需渲染器）

### 用例图

```
@startuml
left to right direction
actor 用户
rectangle 协议转换工具 {
  usecase (识别格式)
  usecase (转换)
  usecase (保存规则)
}
用户 --> (识别格式)
用户 --> (转换)
用户 --> (保存规则)
@enduml
```

### 活动图

```
@startuml
start
:输入报文;
:识别格式;
if (是 JSON?) then (是)
  :JSON 解析;
else (否)
  :XML 归一化;
endif
:JSONata 求值;
:序列化输出;
stop
@enduml
```

### 组件图

```
@startuml
component [前端 Vue3]
component [后端 Spring Boot]
database [MySQL 8.2]
[前端 Vue3] --> [后端 Spring Boot] : REST /api
[后端 Spring Boot] --> [MySQL 8.2] : JPA
@enduml
```

### 部署图

```
@startuml
node "应用服务器" {
  component [后端 Spring Boot]
  component [前端静态资源]
}
database "MySQL 8.2"
[后端 Spring Boot] --> "MySQL 8.2"
@enduml
```

### 时序图（比 Mermaid 更丰富的样式）

```
@startuml
actor 用户
participant 前端
participant 后端
database MySQL
用户 -> 前端: 粘贴报文
前端 -> 后端: /api/convert
后端 -> 后端: JSONata 求值
后端 -> MySQL: 保存规则
后端 --> 前端: 结果
前端 --> 用户: 显示
@enduml
```

## 三、Graphviz dot（通用有向图）

```
digraph G {
  rankdir=LR;
  识别 -> 归一化;
  归一化 -> 求值;
  求值 -> 序列化;
}
```

## 四、渲染方式

1. **内嵌 markdown**（首选）：` ```mermaid ` 代码块，GitHub/GitLab/Typora/VSCode 直接渲染。
2. **要图片**（SVG/PNG）：用 Kroki 服务渲染后落盘到 `docs/`：
   - Mermaid：`https://kroki.io/mermaid/svg/<压缩编码后的图文本>`
   - PlantUML：`https://kroki.io/plantuml/svg/<...>`
   - 也可本地起 Kroki（Docker）离线渲染。
3. **PlantUML 离线**：本地有 `plantuml.jar` 时 `java -jar plantuml.jar file.puml` 生成 PNG。
