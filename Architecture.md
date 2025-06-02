# 项目架构和设计原理 (Architecture)

本页面详细介绍XSD2Code的架构设计、核心组件和设计原理，帮助开发者理解项目的技术实现。

## 目录
- [总体架构](#总体架构)
- [核心组件](#核心组件)
- [设计原理](#设计原理)
- [数据流程](#数据流程)
- [扩展机制](#扩展机制)
- [性能优化](#性能优化)
- [安全设计](#安全设计)

## 总体架构

### 分层架构
```
┌─────────────────────────────────────────────┐
│                CLI/API Layer                │  用户接口层
├─────────────────────────────────────────────┤
│            Configuration Layer              │  配置管理层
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

### 核心架构模式

#### 1. 插件架构 (Plugin Architecture)
```typescript
interface LanguageGenerator {
  name: string;
  version: string;
  supportedFeatures: string[];
  
  generateCode(schema: XSDSchema, config: GeneratorConfig): GeneratedCode;
  validateConfig(config: GeneratorConfig): ValidationResult;
  getTemplates(): TemplateCollection;
}

class GeneratorRegistry {
  private generators = new Map<string, LanguageGenerator>();
  
  register(generator: LanguageGenerator): void {
    this.generators.set(generator.name, generator);
  }
  
  get(language: string): LanguageGenerator | undefined {
    return this.generators.get(language);
  }
  
  listSupported(): string[] {
    return Array.from(this.generators.keys());
  }
}
```

#### 2. 策略模式 (Strategy Pattern)
```typescript
interface ValidationStrategy {
  validate(element: XSDElement): ValidationRule[];
}

class LengthValidationStrategy implements ValidationStrategy {
  validate(element: XSDElement): ValidationRule[] {
    const rules: ValidationRule[] = [];
    
    if (element.minLength !== undefined) {
      rules.push(new MinLengthRule(element.minLength));
    }
    
    if (element.maxLength !== undefined) {
      rules.push(new MaxLengthRule(element.maxLength));
    }
    
    return rules;
  }
}

class NumericValidationStrategy implements ValidationStrategy {
  validate(element: XSDElement): ValidationRule[] {
    const rules: ValidationRule[] = [];
    
    if (element.minInclusive !== undefined) {
      rules.push(new MinValueRule(element.minInclusive));
    }
    
    if (element.maxInclusive !== undefined) {
      rules.push(new MaxValueRule(element.maxInclusive));
    }
    
    return rules;
  }
}
```

#### 3. 访问者模式 (Visitor Pattern)
```typescript
interface XSDVisitor<T> {
  visitSchema(schema: XSDSchema): T;
  visitComplexType(complexType: XSDComplexType): T;
  visitSimpleType(simpleType: XSDSimpleType): T;
  visitElement(element: XSDElement): T;
  visitAttribute(attribute: XSDAttribute): T;
}

class CodeGeneratorVisitor implements XSDVisitor<string> {
  constructor(private generator: LanguageGenerator) {}
  
  visitSchema(schema: XSDSchema): string {
    let code = this.generator.generateFileHeader(schema);
    
    for (const complexType of schema.complexTypes) {
      code += this.visitComplexType(complexType);
    }
    
    for (const simpleType of schema.simpleTypes) {
      code += this.visitSimpleType(simpleType);
    }
    
    return code + this.generator.generateFileFooter(schema);
  }
  
  visitComplexType(complexType: XSDComplexType): string {
    return this.generator.generateClass(complexType);
  }
  
  visitSimpleType(simpleType: XSDSimpleType): string {
    return this.generator.generateType(simpleType);
  }
}
```

## 核心组件

### 1. XSD解析器 (XSD Parser)
```typescript
class XSDParser {
  private xmlParser: XMLParser;
  private schemaValidator: SchemaValidator;
  
  constructor() {
    this.xmlParser = new XMLParser({
      ignoreAttributes: false,
      attributeNamePrefix: '@_',
      textNodeName: '#text'
    });
    this.schemaValidator = new SchemaValidator();
  }
  
  parse(xsdContent: string | Buffer): XSDSchema {
    // 1. 解析XML结构
    const xmlDoc = this.xmlParser.parse(xsdContent);
    
    // 2. 验证XSD格式
    this.schemaValidator.validate(xmlDoc);
    
    // 3. 构建内部表示
    return this.buildSchemaModel(xmlDoc);
  }
  
  private buildSchemaModel(xmlDoc: any): XSDSchema {
    const schema = new XSDSchema();
    
    // 解析命名空间
    schema.targetNamespace = xmlDoc.schema['@_targetNamespace'];
    schema.elementFormDefault = xmlDoc.schema['@_elementFormDefault'];
    
    // 解析复杂类型
    if (xmlDoc.schema.complexType) {
      const complexTypes = Array.isArray(xmlDoc.schema.complexType) 
        ? xmlDoc.schema.complexType 
        : [xmlDoc.schema.complexType];
        
      for (const ct of complexTypes) {
        schema.addComplexType(this.parseComplexType(ct));
      }
    }
    
    // 解析简单类型
    if (xmlDoc.schema.simpleType) {
      const simpleTypes = Array.isArray(xmlDoc.schema.simpleType)
        ? xmlDoc.schema.simpleType
        : [xmlDoc.schema.simpleType];
        
      for (const st of simpleTypes) {
        schema.addSimpleType(this.parseSimpleType(st));
      }
    }
    
    return schema;
  }
}
```

### 2. 配置管理器 (Configuration Manager)
```typescript
class ConfigurationManager {
  private static instance: ConfigurationManager;
  private config: XSD2CodeConfig;
  
  static getInstance(): ConfigurationManager {
    if (!ConfigurationManager.instance) {
      ConfigurationManager.instance = new ConfigurationManager();
    }
    return ConfigurationManager.instance;
  }
  
  loadConfig(configPath?: string): XSD2CodeConfig {
    if (configPath) {
      // 从文件加载配置
      this.config = this.loadFromFile(configPath);
    } else {
      // 使用默认配置
      this.config = this.getDefaultConfig();
    }
    
    // 验证配置
    this.validateConfig(this.config);
    
    return this.config;
  }
  
  private loadFromFile(configPath: string): XSD2CodeConfig {
    const fileContent = fs.readFileSync(configPath, 'utf8');
    
    if (configPath.endsWith('.yaml') || configPath.endsWith('.yml')) {
      return yaml.parse(fileContent) as XSD2CodeConfig;
    } else if (configPath.endsWith('.json')) {
      return JSON.parse(fileContent) as XSD2CodeConfig;
    } else {
      throw new Error(`Unsupported config file format: ${configPath}`);
    }
  }
  
  private validateConfig(config: XSD2CodeConfig): void {
    const validator = new ConfigValidator();
    const result = validator.validate(config);
    
    if (!result.isValid) {
      throw new Error(`Invalid configuration: ${result.errors.join(', ')}`);
    }
  }
}
```

### 3. 代码生成引擎 (Code Generation Engine)
```typescript
class CodeGenerationEngine {
  private generators: Map<string, LanguageGenerator>;
  private templateEngine: TemplateEngine;
  
  constructor() {
    this.generators = new Map();
    this.templateEngine = new TemplateEngine();
    this.initializeGenerators();
  }
  
  generate(schema: XSDSchema, config: XSD2CodeConfig): GenerationResult {
    const results: GenerationResult = {
      files: [],
      errors: [],
      warnings: []
    };
    
    for (const langConfig of config.languages) {
      try {
        const generator = this.getGenerator(langConfig.language);
        const langResult = generator.generate(schema, langConfig);
        
        results.files.push(...langResult.files);
        results.warnings.push(...langResult.warnings);
      } catch (error) {
        results.errors.push({
          language: langConfig.language,
          message: error.message,
          stack: error.stack
        });
      }
    }
    
    return results;
  }
  
  private getGenerator(language: string): LanguageGenerator {
    const generator = this.generators.get(language);
    if (!generator) {
      throw new Error(`Unsupported language: ${language}`);
    }
    return generator;
  }
  
  private initializeGenerators(): void {
    // 注册内置语言生成器
    this.generators.set('java', new JavaGenerator());
    this.generators.set('typescript', new TypeScriptGenerator());
    this.generators.set('csharp', new CSharpGenerator());
    this.generators.set('python', new PythonGenerator());
    this.generators.set('go', new GoGenerator());
    
    // 加载插件生成器
    this.loadPluginGenerators();
  }
}
```

### 4. 模板引擎 (Template Engine)
```typescript
class TemplateEngine {
  private handlebars: typeof Handlebars;
  
  constructor() {
    this.handlebars = Handlebars.create();
    this.registerHelpers();
  }
  
  render(templateName: string, context: any): string {
    const template = this.getTemplate(templateName);
    return template(context);
  }
  
  private registerHelpers(): void {
    // 注册常用模板助手
    this.handlebars.registerHelper('camelCase', (str: string) => {
      return str.replace(/-([a-z])/g, (g) => g[1].toUpperCase());
    });
    
    this.handlebars.registerHelper('pascalCase', (str: string) => {
      return str.charAt(0).toUpperCase() + 
             str.slice(1).replace(/-([a-z])/g, (g) => g[1].toUpperCase());
    });
    
    this.handlebars.registerHelper('snakeCase', (str: string) => {
      return str.replace(/([A-Z])/g, '_$1').toLowerCase();
    });
    
    this.handlebars.registerHelper('kebabCase', (str: string) => {
      return str.replace(/([A-Z])/g, '-$1').toLowerCase();
    });
    
    this.handlebars.registerHelper('ifEquals', function(arg1: any, arg2: any, options: any) {
      return (arg1 === arg2) ? options.fn(this) : options.inverse(this);
    });
    
    this.handlebars.registerHelper('join', (array: any[], separator: string) => {
      return array.join(separator);
    });
  }
  
  private getTemplate(templateName: string): HandlebarsTemplateDelegate {
    const templatePath = path.join(__dirname, 'templates', `${templateName}.hbs`);
    const templateContent = fs.readFileSync(templatePath, 'utf8');
    return this.handlebars.compile(templateContent);
  }
}
```

## 设计原理

### 1. 单一职责原则 (Single Responsibility Principle)
每个组件只负责一个特定的功能：
- **XSDParser**: 仅负责XSD文档的解析
- **CodeGenerator**: 仅负责代码生成逻辑
- **ConfigManager**: 仅负责配置管理
- **TemplateEngine**: 仅负责模板渲染

### 2. 开闭原则 (Open/Closed Principle)
系统对扩展开放，对修改封闭：
```typescript
// 新增语言支持无需修改核心代码
class KotlinGenerator implements LanguageGenerator {
  name = 'kotlin';
  version = '1.0.0';
  supportedFeatures = ['classes', 'data-classes', 'validation'];
  
  generateCode(schema: XSDSchema, config: GeneratorConfig): GeneratedCode {
    // Kotlin特定的代码生成逻辑
    return new GeneratedCode();
  }
}

// 注册新生成器
const engine = new CodeGenerationEngine();
engine.registerGenerator(new KotlinGenerator());
```

### 3. 依赖倒置原则 (Dependency Inversion Principle)
高层模块不依赖低层模块，都依赖于抽象：
```typescript
interface FileSystem {
  readFile(path: string): Promise<string>;
  writeFile(path: string, content: string): Promise<void>;
  exists(path: string): Promise<boolean>;
}

class LocalFileSystem implements FileSystem {
  async readFile(path: string): Promise<string> {
    return fs.promises.readFile(path, 'utf8');
  }
  
  async writeFile(path: string, content: string): Promise<void> {
    await fs.promises.writeFile(path, content, 'utf8');
  }
  
  async exists(path: string): Promise<boolean> {
    try {
      await fs.promises.access(path);
      return true;
    } catch {
      return false;
    }
  }
}

class CodeGenerator {
  constructor(private fileSystem: FileSystem) {}
  
  async generateFiles(results: GenerationResult): Promise<void> {
    for (const file of results.files) {
      await this.fileSystem.writeFile(file.path, file.content);
    }
  }
}
```

### 4. 接口隔离原则 (Interface Segregation Principle)
客户端不应该依赖它不需要的接口：
```typescript
// 分离不同的生成器能力
interface ClassGenerator {
  generateClass(complexType: XSDComplexType): string;
}

interface EnumGenerator {
  generateEnum(simpleType: XSDSimpleType): string;
}

interface ValidationGenerator {
  generateValidation(element: XSDElement): string;
}

// 语言生成器可以选择性实现需要的接口
class JavaGenerator implements ClassGenerator, EnumGenerator, ValidationGenerator {
  generateClass(complexType: XSDComplexType): string {
    // Java类生成
  }
  
  generateEnum(simpleType: XSDSimpleType): string {
    // Java枚举生成
  }
  
  generateValidation(element: XSDElement): string {
    // Java验证生成
  }
}
```

## 数据流程

### 1. 输入处理流程
```mermaid
graph TD
    A[XSD文件] --> B[XML解析器]
    B --> C[Schema验证器]
    C --> D[内部模型构建器]
    D --> E[XSDSchema对象]
    
    F[配置文件] --> G[配置解析器]
    G --> H[配置验证器]
    H --> I[XSD2CodeConfig对象]
    
    E --> J[代码生成引擎]
    I --> J
    J --> K[语言特定生成器]
    K --> L[模板引擎]
    L --> M[生成的代码文件]
```

### 2. 代码生成流程
```typescript
class GenerationPipeline {
  async execute(xsdPath: string, configPath?: string): Promise<GenerationResult> {
    try {
      // 1. 加载和解析配置
      const config = await this.loadConfiguration(configPath);
      
      // 2. 解析XSD文件
      const schema = await this.parseXSD(xsdPath);
      
      // 3. 预处理Schema
      const processedSchema = await this.preprocessSchema(schema, config);
      
      // 4. 生成代码
      const result = await this.generateCode(processedSchema, config);
      
      // 5. 后处理生成的代码
      const finalResult = await this.postprocessCode(result, config);
      
      // 6. 输出文件
      await this.outputFiles(finalResult);
      
      return finalResult;
    } catch (error) {
      throw new GenerationError(`Generation failed: ${error.message}`, error);
    }
  }
  
  private async preprocessSchema(schema: XSDSchema, config: XSD2CodeConfig): Promise<XSDSchema> {
    // 应用命名转换
    if (config.naming) {
      schema = this.applyNamingConventions(schema, config.naming);
    }
    
    // 解析继承关系
    schema = this.resolveInheritance(schema);
    
    // 优化Schema结构
    schema = this.optimizeSchema(schema);
    
    return schema;
  }
}
```

### 3. 错误处理流程
```typescript
class ErrorHandler {
  private static errorMap = new Map<string, ErrorType>([
    ['PARSE_ERROR', ErrorType.PARSE],
    ['VALIDATION_ERROR', ErrorType.VALIDATION],
    ['GENERATION_ERROR', ErrorType.GENERATION],
    ['IO_ERROR', ErrorType.IO]
  ]);
  
  static handle(error: Error): ProcessedError {
    const errorType = this.detectErrorType(error);
    const context = this.extractContext(error);
    
    return new ProcessedError({
      type: errorType,
      message: error.message,
      context: context,
      suggestions: this.generateSuggestions(errorType, context),
      stack: error.stack
    });
  }
  
  private static detectErrorType(error: Error): ErrorType {
    if (error instanceof XMLParseError) return ErrorType.PARSE;
    if (error instanceof SchemaValidationError) return ErrorType.VALIDATION;
    if (error instanceof CodeGenerationError) return ErrorType.GENERATION;
    if (error instanceof FileSystemError) return ErrorType.IO;
    
    return ErrorType.UNKNOWN;
  }
  
  private static generateSuggestions(errorType: ErrorType, context: ErrorContext): string[] {
    const suggestions: string[] = [];
    
    switch (errorType) {
      case ErrorType.PARSE:
        suggestions.push('检查XSD文件是否为有效的XML格式');
        suggestions.push('确认文件编码为UTF-8');
        break;
        
      case ErrorType.VALIDATION:
        suggestions.push('验证XSD文件是否符合W3C Schema标准');
        suggestions.push('检查命名空间定义是否正确');
        break;
        
      case ErrorType.GENERATION:
        suggestions.push('检查配置文件中的语言设置');
        suggestions.push('确认输出目录有写入权限');
        break;
    }
    
    return suggestions;
  }
}
```

## 扩展机制

### 1. 插件系统
```typescript
interface Plugin {
  name: string;
  version: string;
  description: string;
  
  initialize(context: PluginContext): void;
  destroy(): void;
}

class LanguagePlugin implements Plugin {
  name = 'custom-language-plugin';
  version = '1.0.0';
  description = 'Support for custom programming language';
  
  initialize(context: PluginContext): void {
    // 注册自定义语言生成器
    context.registerGenerator('customlang', new CustomLanguageGenerator());
    
    // 注册自定义模板助手
    context.registerTemplateHelper('customHelper', this.customHelper);
    
    // 注册自定义验证器
    context.registerValidator('customValidation', new CustomValidator());
  }
  
  destroy(): void {
    // 清理资源
  }
  
  private customHelper(value: any): string {
    // 自定义模板助手逻辑
    return value.toString().toUpperCase();
  }
}
```

### 2. 钩子系统
```typescript
enum HookType {
  BEFORE_PARSE = 'before-parse',
  AFTER_PARSE = 'after-parse',
  BEFORE_GENERATE = 'before-generate',
  AFTER_GENERATE = 'after-generate',
  BEFORE_OUTPUT = 'before-output',
  AFTER_OUTPUT = 'after-output'
}

class HookManager {
  private hooks = new Map<HookType, Array<HookFunction>>();
  
  register(hookType: HookType, hookFunction: HookFunction): void {
    if (!this.hooks.has(hookType)) {
      this.hooks.set(hookType, []);
    }
    this.hooks.get(hookType)!.push(hookFunction);
  }
  
  async execute(hookType: HookType, context: HookContext): Promise<HookContext> {
    const hookFunctions = this.hooks.get(hookType) || [];
    
    for (const hookFunction of hookFunctions) {
      context = await hookFunction(context);
    }
    
    return context;
  }
}

// 使用示例
const hookManager = new HookManager();

hookManager.register(HookType.BEFORE_GENERATE, async (context) => {
  // 在生成之前添加自定义处理
  context.schema = addCustomAnnotations(context.schema);
  return context;
});

hookManager.register(HookType.AFTER_GENERATE, async (context) => {
  // 在生成之后添加自定义后处理
  context.result = formatGeneratedCode(context.result);
  return context;
});
```

### 3. 中间件系统
```typescript
interface Middleware {
  process(context: ProcessingContext, next: () => Promise<ProcessingContext>): Promise<ProcessingContext>;
}

class LoggingMiddleware implements Middleware {
  async process(context: ProcessingContext, next: () => Promise<ProcessingContext>): Promise<ProcessingContext> {
    console.log(`Processing: ${context.currentStep}`);
    const startTime = Date.now();
    
    const result = await next();
    
    const duration = Date.now() - startTime;
    console.log(`Completed: ${context.currentStep} (${duration}ms)`);
    
    return result;
  }
}

class ValidationMiddleware implements Middleware {
  async process(context: ProcessingContext, next: () => Promise<ProcessingContext>): Promise<ProcessingContext> {
    // 在处理前验证
    this.validateContext(context);
    
    const result = await next();
    
    // 在处理后验证
    this.validateResult(result);
    
    return result;
  }
}

class MiddlewarePipeline {
  private middlewares: Middleware[] = [];
  
  use(middleware: Middleware): void {
    this.middlewares.push(middleware);
  }
  
  async execute(context: ProcessingContext, handler: ProcessingHandler): Promise<ProcessingContext> {
    let index = 0;
    
    const next = async (): Promise<ProcessingContext> => {
      if (index < this.middlewares.length) {
        const middleware = this.middlewares[index++];
        return middleware.process(context, next);
      } else {
        return handler(context);
      }
    };
    
    return next();
  }
}
```

## 性能优化

### 1. 内存管理
```typescript
class MemoryOptimizedParser {
  private static readonly CHUNK_SIZE = 1024 * 1024; // 1MB
  
  async parseStreamingXSD(filePath: string): Promise<XSDSchema> {
    const stream = fs.createReadStream(filePath, {
      encoding: 'utf8',
      highWaterMark: MemoryOptimizedParser.CHUNK_SIZE
    });
    
    const parser = new StreamingXMLParser();
    const schema = new XSDSchema();
    
    return new Promise((resolve, reject) => {
      stream.on('data', (chunk: string) => {
        try {
          const elements = parser.parseChunk(chunk);
          this.processElements(elements, schema);
        } catch (error) {
          reject(error);
        }
      });
      
      stream.on('end', () => {
        parser.finalize();
        resolve(schema);
      });
      
      stream.on('error', reject);
    });
  }
  
  private processElements(elements: ParsedElement[], schema: XSDSchema): void {
    for (const element of elements) {
      // 处理元素但不保留原始XML
      this.addToSchema(element, schema);
      
      // 立即释放元素内存
      element.dispose();
    }
  }
}
```

### 2. 并行处理
```typescript
class ParallelCodeGenerator {
  private workerPool: WorkerPool;
  
  constructor(maxWorkers: number = os.cpus().length) {
    this.workerPool = new WorkerPool(maxWorkers);
  }
  
  async generateConcurrently(schema: XSDSchema, configs: LanguageConfig[]): Promise<GenerationResult> {
    const tasks = configs.map(config => ({
      language: config.language,
      schema: schema.serialize(),
      config: config
    }));
    
    const results = await Promise.all(
      tasks.map(task => this.workerPool.execute('generateCode', task))
    );
    
    return this.mergeResults(results);
  }
  
  private mergeResults(results: GenerationResult[]): GenerationResult {
    const merged: GenerationResult = {
      files: [],
      errors: [],
      warnings: []
    };
    
    for (const result of results) {
      merged.files.push(...result.files);
      merged.errors.push(...result.errors);
      merged.warnings.push(...result.warnings);
    }
    
    return merged;
  }
}
```

### 3. 缓存机制
```typescript
class CacheManager {
  private static instance: CacheManager;
  private cache = new Map<string, CacheEntry>();
  private readonly maxCacheSize = 100;
  private readonly cacheExpiryMs = 30 * 60 * 1000; // 30分钟
  
  static getInstance(): CacheManager {
    if (!CacheManager.instance) {
      CacheManager.instance = new CacheManager();
    }
    return CacheManager.instance;
  }
  
  async get<T>(key: string): Promise<T | null> {
    const entry = this.cache.get(key);
    
    if (!entry) {
      return null;
    }
    
    if (Date.now() - entry.timestamp > this.cacheExpiryMs) {
      this.cache.delete(key);
      return null;
    }
    
    return entry.data as T;
  }
  
  async set<T>(key: string, data: T): Promise<void> {
    // LRU缓存清理
    if (this.cache.size >= this.maxCacheSize) {
      const oldestKey = this.cache.keys().next().value;
      this.cache.delete(oldestKey);
    }
    
    this.cache.set(key, {
      data,
      timestamp: Date.now()
    });
  }
  
  generateCacheKey(xsdPath: string, config: XSD2CodeConfig): string {
    const configHash = crypto.createHash('md5')
      .update(JSON.stringify(config))
      .digest('hex');
    
    const fileStats = fs.statSync(xsdPath);
    const fileHash = `${xsdPath}-${fileStats.mtime.getTime()}-${fileStats.size}`;
    
    return `${fileHash}-${configHash}`;
  }
}
```

## 安全设计

### 1. 输入验证
```typescript
class SecurityValidator {
  static validateXSDContent(content: string): ValidationResult {
    const result = new ValidationResult();
    
    // 检查文件大小
    if (content.length > 100 * 1024 * 1024) { // 100MB
      result.addError('XSD文件过大，超过100MB限制');
    }
    
    // 检查恶意XML结构
    if (this.containsXXEAttack(content)) {
      result.addError('检测到可能的XXE攻击');
    }
    
    if (this.containsBillionLaughsAttack(content)) {
      result.addError('检测到可能的Billion Laughs攻击');
    }
    
    // 检查恶意脚本
    if (this.containsScriptInjection(content)) {
      result.addError('检测到可能的脚本注入');
    }
    
    return result;
  }
  
  private static containsXXEAttack(content: string): boolean {
    const xxePatterns = [
      /<!ENTITY\s+\w+\s+SYSTEM\s+["']file:/i,
      /<!ENTITY\s+\w+\s+SYSTEM\s+["']http:/i,
      /<!ENTITY\s+\w+\s+PUBLIC\s+["'][^"']*["']\s+["']file:/i
    ];
    
    return xxePatterns.some(pattern => pattern.test(content));
  }
  
  private static containsBillionLaughsAttack(content: string): boolean {
    // 检查过度的实体引用
    const entityRefs = content.match(/&\w+;/g) || [];
    const uniqueEntities = new Set(entityRefs);
    
    // 如果实体引用数量过多，可能是攻击
    return entityRefs.length > 1000 || uniqueEntities.size > 100;
  }
  
  private static containsScriptInjection(content: string): boolean {
    const scriptPatterns = [
      /<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi,
      /javascript:/i,
      /vbscript:/i,
      /onload\s*=/i,
      /onerror\s*=/i
    ];
    
    return scriptPatterns.some(pattern => pattern.test(content));
  }
}
```

### 2. 路径遍历防护
```typescript
class SecureFileHandler {
  private static readonly ALLOWED_EXTENSIONS = ['.xsd', '.xml', '.yaml', '.yml', '.json'];
  
  static validatePath(filePath: string, baseDir: string): void {
    // 规范化路径
    const normalizedPath = path.normalize(filePath);
    const normalizedBase = path.normalize(baseDir);
    
    // 检查路径遍历攻击
    if (!normalizedPath.startsWith(normalizedBase)) {
      throw new SecurityError('路径遍历攻击检测');
    }
    
    // 检查文件扩展名
    const extension = path.extname(normalizedPath).toLowerCase();
    if (!this.ALLOWED_EXTENSIONS.includes(extension)) {
      throw new SecurityError(`不允许的文件扩展名: ${extension}`);
    }
    
    // 检查文件名中的危险字符
    const fileName = path.basename(normalizedPath);
    if (this.containsDangerousChars(fileName)) {
      throw new SecurityError('文件名包含危险字符');
    }
  }
  
  private static containsDangerousChars(fileName: string): boolean {
    const dangerousChars = /[<>:"|?*\x00-\x1f]/;
    return dangerousChars.test(fileName);
  }
  
  static async secureReadFile(filePath: string, baseDir: string): Promise<string> {
    this.validatePath(filePath, baseDir);
    
    // 检查文件大小
    const stats = await fs.promises.stat(filePath);
    if (stats.size > 100 * 1024 * 1024) { // 100MB
      throw new SecurityError('文件大小超过限制');
    }
    
    return fs.promises.readFile(filePath, 'utf8');
  }
}
```

### 3. 代码注入防护
```typescript
class CodeInjectionProtector {
  static sanitizeIdentifier(identifier: string): string {
    // 只允许字母、数字和下划线
    return identifier.replace(/[^a-zA-Z0-9_]/g, '_');
  }
  
  static sanitizeStringLiteral(value: string): string {
    // 转义特殊字符
    return value
      .replace(/\\/g, '\\\\')
      .replace(/"/g, '\\"')
      .replace(/'/g, "\\'")
      .replace(/\n/g, '\\n')
      .replace(/\r/g, '\\r')
      .replace(/\t/g, '\\t');
  }
  
  static validateGeneratedCode(code: string, language: string): ValidationResult {
    const result = new ValidationResult();
    
    switch (language) {
      case 'java':
        this.validateJavaCode(code, result);
        break;
      case 'javascript':
      case 'typescript':
        this.validateJavaScriptCode(code, result);
        break;
      case 'python':
        this.validatePythonCode(code, result);
        break;
    }
    
    return result;
  }
  
  private static validateJavaCode(code: string, result: ValidationResult): void {
    // 检查危险的Java代码
    const dangerousPatterns = [
      /Runtime\.getRuntime\(\)\.exec/g,
      /ProcessBuilder/g,
      /System\.exit/g,
      /System\.load/g,
      /Class\.forName/g
    ];
    
    for (const pattern of dangerousPatterns) {
      if (pattern.test(code)) {
        result.addError(`检测到潜在危险的Java代码: ${pattern.source}`);
      }
    }
  }
  
  private static validateJavaScriptCode(code: string, result: ValidationResult): void {
    // 检查危险的JavaScript代码
    const dangerousPatterns = [
      /eval\s*\(/g,
      /Function\s*\(/g,
      /setTimeout\s*\([^,]*['"]/g,
      /setInterval\s*\([^,]*['"]/g,
      /document\.write/g,
      /innerHTML\s*=/g
    ];
    
    for (const pattern of dangerousPatterns) {
      if (pattern.test(code)) {
        result.addError(`检测到潜在危险的JavaScript代码: ${pattern.source}`);
      }
    }
  }
}
```

## 总结

XSD2Code的架构设计遵循以下核心原则：

### 设计优势
1. **模块化设计**: 各组件职责明确，便于维护和扩展
2. **插件架构**: 支持灵活的功能扩展
3. **性能优化**: 内存高效、支持并行处理
4. **安全防护**: 全面的安全验证和防护机制
5. **错误处理**: 完善的错误处理和用户友好的提示

### 扩展能力
1. **语言支持**: 易于添加新的编程语言支持
2. **功能扩展**: 通过插件系统添加新功能
3. **自定义处理**: 通过钩子和中间件系统自定义处理逻辑
4. **模板定制**: 灵活的模板系统支持自定义代码风格

### 技术特点
1. **类型安全**: 使用TypeScript确保类型安全
2. **异步处理**: 全面支持异步操作
3. **流式处理**: 支持大文件的流式处理
4. **缓存优化**: 智能缓存减少重复计算
5. **内存管理**: 有效的内存使用和垃圾回收

这种架构设计使XSD2Code既具有高性能和可扩展性，又保证了安全性和易用性，为用户提供了稳定可靠的XSD到代码的转换服务。
