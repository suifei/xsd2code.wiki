# 项目架构 (Architecture)

本页面详细介绍XSD2Code项目的实际架构设计和设计原理，帮助开发者理解项目的技术实现。

## 目录

- [系统概述](#系统概述)
- [整体架构](#整体架构)
- [核心模块](#核心模块)
- [数据流处理](#数据流处理)
- [多语言支持机制](#多语言支持机制)
- [扩展设计](#扩展设计)
- [设计原则](#设计原则)

## 系统概述

XSD2Code是一个用Go语言编写的命令行工具，采用模块化架构设计，主要功能是将XML Schema Definition (XSD)文件转换为多种编程语言的类型定义和数据结构。

### 核心特性

- **统一解析器架构**: 采用单一解析器处理所有XSD特性
- **插件化语言支持**: 通过LanguageMapper接口支持多种目标语言
- **模块化设计**: 清晰分离解析、转换、生成三个核心步骤
- **类型安全**: 完整的类型系统和验证机制

### 技术栈

- **主语言**: Go 1.22.3+
- **XML处理**: 内置encoding/xml包
- **模板引擎**: text/template
- **文件操作**: 标准库io/ioutil、os、path/filepath
- **测试框架**: Go内置testing包

## 整体架构

XSD2Code采用分层架构，从上到下分为以下几层：

```text
┌─────────────────────────────────────────────┐
│                CLI Layer                    │  命令行接口层
├─────────────────────────────────────────────┤
│              Parser Layer                   │  解析器层
├─────────────────────────────────────────────┤
│            Code Generator Layer             │  代码生成层
├─────────────────────────────────────────────┤
│            Language Adapter Layer           │  语言适配层
├─────────────────────────────────────────────┤
│              Output Layer                   │  输出处理层
└─────────────────────────────────────────────┘
```

### 架构层次说明

1. **CLI Layer (命令行接口层)**
   - 入口点：`cmd/main.go`
   - 配置管理：`XSDConverterConfig`
   - 参数解析和验证

2. **Parser Layer (解析器层)**
   - 核心模块：`pkg/xsdparser/`
   - XSD文件解析和类型定义

3. **Code Generator Layer (代码生成层)**
   - 核心模块：`pkg/generator/`
   - 工厂模式和模板生成

4. **Language Adapter Layer (语言适配层)**
   - 接口定义：`LanguageMapper`
   - 多语言类型映射

5. **Output Layer (输出处理层)**
   - 文件生成和格式化
   - 验证代码生成

## 核心模块

### 1. 命令行接口层 (cmd/)

#### 主入口 (main.go)

负责应用程序的启动和配置管理：

```go
type XSDConverterConfig struct {
    XSDPath                string
    OutputPath             string
    PackageName            string
    EnableJSON             bool
    DebugMode              bool
    StrictMode             bool
    IncludeComments        bool
    GenerateValidation     bool
    GenerateTests          bool
    GenerateBenchmarks     bool
    TestOutputPath         string
    ValidationOutputPath   string
    TargetLanguage         string
    EnableCustomTypes      bool
    ShowTypeMappings       bool
    ValidateXML            string
    CreateSampleXML        bool
}
```

### 2. XSD解析器层 (pkg/xsdparser/)

#### 核心解析器 (parser.go)

```go
type XSDParser struct {
    schema          *types.XSDSchema
    filePath        string
    outputPath      string
    packageName     string
    targetNamespace string
    imports         map[string]*types.XSDSchema
    goTypes         []types.GoType
    debugMode       bool
    strictMode      bool
    jsonCompatible  bool
    includeComments bool
}
```

主要功能：

- **XSD文件解析**: 使用encoding/xml解析XSD文件
- **命名空间处理**: 管理XSD命名空间和导入
- **类型推断**: 将XSD类型映射为目标语言类型
- **验证规则提取**: 从XSD约束生成验证逻辑

### 3. 类型定义层 (pkg/types/)

#### XSD类型系统 (xsd_types.go)

定义了完整的XSD类型系统：

```go
type XSDSchema struct {
    XMLName              xml.Name            `xml:"http://www.w3.org/2001/XMLSchema schema"`
    TargetNamespace      string              `xml:"targetNamespace,attr"`
    ElementFormDefault   string              `xml:"elementFormDefault,attr"`
    AttributeFormDefault string              `xml:"attributeFormDefault,attr"`
    Xmlns                map[string]string   `xml:"-"`
    Elements             []XSDElement        `xml:"element"`
    ComplexTypes         []XSDComplexType    `xml:"complexType"`
    SimpleTypes          []XSDSimpleType     `xml:"simpleType"`
    Groups               []XSDGroup          `xml:"group"`
    AttributeGroups      []XSDAttributeGroup `xml:"attributeGroup"`
    Imports              []XSDImport         `xml:"import"`
    Includes             []XSDInclude        `xml:"include"`
    Annotations          []XSDAnnotation     `xml:"annotation"`
}
```

支持的XSD构造：

- **复杂类型**: ComplexType with sequence, choice, all
- **简单类型**: SimpleType with restrictions
- **元素定义**: Element declarations
- **属性定义**: Attribute declarations
- **组定义**: Group and AttributeGroup

### 4. 代码生成层 (pkg/generator/)

#### 多语言支持架构

##### LanguageMapper接口

```go
type LanguageMapper interface {
    GetBuiltinTypeMappings() []TypeMapping
    GetCustomTypeMappings() []TypeMapping
    GetLanguage() TargetLanguage
    FormatTypeName(typeName string) string
    GetFileExtension() string
    GetImportStatements() []string
    GetStructTemplate() string
    GetEnumTemplate() string
}
```

##### 目标语言支持

```go
const (
    LanguageGo     TargetLanguage = "go"
    LanguageJava   TargetLanguage = "java"
    LanguageCSharp TargetLanguage = "csharp"
    LanguagePython TargetLanguage = "python"
)
```

#### 工厂模式实现 (factory.go)

代码生成器采用工厂模式创建特定语言的生成器：

```go
type GeneratorFactory interface {
    CreateGenerator(language TargetLanguage) (LanguageMapper, error)
    GetSupportedLanguages() []TargetLanguage
}
```

### 5. 验证器层 (pkg/validator/)

负责生成的代码验证和XSD约束检查：

```go
type Validator interface {
    ValidateSchema(schema *types.XSDSchema) []ValidationError
    ValidateGeneration(code string, language TargetLanguage) []ValidationError
    ValidateXMLAgainstXSD(xmlContent string, xsdPath string) error
}
```

## 数据流处理

### 处理流程图

```text
XSD文件输入 → XML解析 → 类型提取 → 语言映射 → 代码生成 → 文件输出
     ↓           ↓         ↓         ↓         ↓         ↓
   文件读取   →  DOM构建  →  类型分析  →  模板应用 →  代码格式化 → 文件写入
     ↓           ↓         ↓         ↓         ↓         ↓
   验证XSD   →  命名空间  →  依赖分析  →  语言特性  →  验证生成  → 完成输出
```

### 详细数据流

1. **输入阶段**
   - 读取XSD文件
   - 验证XML格式
   - 解析命令行参数

2. **解析阶段**
   - XML DOM构建
   - 命名空间解析
   - 类型定义提取
   - 依赖关系分析

3. **转换阶段**
   - XSD类型到目标语言类型映射
   - 约束规则转换
   - 模板变量准备

4. **生成阶段**
   - 应用语言特定模板
   - 代码格式化
   - 验证代码生成
   - 测试代码生成

5. **输出阶段**
   - 文件写入
   - 目录结构创建
   - 附加文件生成

## 多语言支持机制

### 类型映射系统

每种目标语言都实现了`LanguageMapper`接口，提供：

1. **内置类型映射**
   - XSD基本类型到目标语言类型的映射
   - 例如：`xs:string` → `string` (Go), `String` (Java)

2. **自定义类型映射**
   - PLC等特殊领域类型
   - 用户定义的复杂映射规则

3. **模板系统**
   - 结构体/类生成模板
   - 枚举生成模板
   - 验证代码模板

### Go语言映射器示例

```go
type GoLanguageMapper struct {
    BaseLanguageMapper
}

func (g *GoLanguageMapper) GetBuiltinTypeMappings() []TypeMapping {
    return []TypeMapping{
        {"xs:string", "string"},
        {"xs:int", "int"},
        {"xs:boolean", "bool"},
        {"xs:decimal", "float64"},
        {"xs:dateTime", "time.Time"},
    }
}
```

## 扩展设计

### 添加新语言支持

1. **实现LanguageMapper接口**
2. **定义类型映射规则**
3. **创建代码生成模板**
4. **注册到GeneratorFactory**

### 扩展点

- **类型映射扩展**: 添加新的XSD到目标语言类型映射
- **模板扩展**: 自定义代码生成模板
- **验证器扩展**: 添加特定语言的验证逻辑
- **后处理器扩展**: 代码生成后的自定义处理

## 设计原则

### 1. 单一职责原则

每个模块都有明确的职责：

- **xsdparser**: 只负责XSD解析
- **generator**: 只负责代码生成
- **types**: 只负责类型定义
- **validator**: 只负责验证逻辑

### 2. 开闭原则

- **对扩展开放**: 通过接口支持新语言
- **对修改封闭**: 核心解析逻辑保持稳定

### 3. 依赖倒置原则

- 高层模块不依赖低层模块
- 通过接口定义抽象依赖

### 4. 接口隔离原则

- **LanguageMapper**: 专注于语言映射
- **Validator**: 专注于验证逻辑
- **GeneratorFactory**: 专注于生成器创建

### 5. 组合优于继承

- 使用组合模式构建复杂功能
- 避免深层继承关系

## 性能考虑

### 内存管理

- **流式处理**: 大文件采用流式解析
- **对象池**: 复用频繁创建的对象
- **延迟加载**: 按需加载模板和映射

### 并发处理

- **并行解析**: 支持多文件并行处理
- **异步生成**: 代码生成异步执行
- **资源管理**: 协程池管理并发数量

### 缓存策略

- **解析缓存**: 缓存解析结果
- **模板缓存**: 缓存编译后的模板
- **类型缓存**: 缓存类型映射结果

这个架构设计确保了XSD2Code具有良好的可扩展性、可维护性和性能表现，能够满足不同场景下的XSD到代码转换需求。
