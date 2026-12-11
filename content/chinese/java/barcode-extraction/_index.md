---
date: 2026-12-11
description: 如何使用 GroupDocs.Parser 从 PDF 页面读取 QR 码。了解 Java 条形码提取、支持的格式以及最佳实践。
images:
- /java/barcode-extraction/og-image.png
keywords:
- how to read qr code
- read barcode pdf java
- GroupDocs.Parser barcode extraction
- Java PDF barcode reader
lastmod: 2026-12-11
og_description: 如何使用 GroupDocs.Parser 从 PDF 页面读取 QR 码。探索 Java 条形码提取、支持的格式和性能技巧。
og_image_alt: Guide showing how to read QR code from a PDF page using GroupDocs.Parser
og_title: 如何使用 GroupDocs.Parser 从 PDF 页面读取 QR 码
schemas:
- author: GroupDocs
  dateModified: '2026-12-11'
  description: How to read QR code from a PDF page using GroupDocs.Parser. Includes
    barcode extraction, supported formats, and best practices.
  headline: How to read QR code from a PDF page with GroupDocs.Parser
  type: TechArticle
- description: How to read QR code from a PDF page using GroupDocs.Parser. Includes
    barcode extraction, supported formats, and best practices.
  name: How to read QR code from a PDF page with GroupDocs.Parser
  steps:
  - name: add GroupDocs.Parser to your project
    text: '**The `Parser` library provides the core API for reading PDFs and extracting
      barcodes.** Add the Maven dependency (or the equivalent Gradle snippet) to your
      `pom.xml` so the classes become available on the classpath.'
  - name: load the PDF document
    text: '**The `Parser` class represents a single PDF file in memory.** Create an
      instance, passing the file path and, if needed, a password via `LoadOptions`.
      This step prepares the document for all subsequent operations.'
  - name: configure `BarcodeOptions`
    text: '**`BarcodeOptions` defines what and where to scan.** Set the `pageNumber`
      property to the exact page you want to analyse. If you know the barcode appears
      in a particular region, also set the `pageArea` rectangle (x, y, width, height)
      to limit the search area and boost performance.'
  - name: execute extraction
    text: 'The `extractBarcodes` method scans the configured page(s) and returns a
      collection of detected barcodes. Call `extractBarcodes(barcodeOptions)`. The
      method processes the selected page, rasterises it internally, and returns a
      `List<Barcode>` where each entry contains: - `value` – the decoded string, '
  - name: process the results
    text: Iterate over the returned list, log each barcode’s value, or serialize the
      collection to JSON/XML for downstream systems. Because the API returns plain
      Java objects, you can use any JSON library such as Jackson or Gson without extra
      conversion steps. > **Pro tip:** When extracting QR codes from many
  type: HowTo
- questions:
  - answer: Yes. Pass the password to the `Parser` constructor or the `LoadOptions`
      object before extracting.
    question: Can I extract barcodes from password‑protected PDFs?
  - answer: Most standard 1D/2D barcodes are supported; very rare proprietary formats
      may require custom handling.
    question: Which barcode types are not supported?
  - answer: No. GroupDocs.Parser reads the PDF directly and performs internal rasterisation
      only when necessary.
    question: Do I need to convert the PDF to images first?
  - answer: Use the `pageNumber` property in `BarcodeOptions` to target the desired
      page.
    question: How do I limit extraction to a single page?
  - answer: Yes—after extraction, you can serialize the result objects with any JSON
      library (e.g., Jackson or Gson).
    question: Is there a way to export extracted barcodes to JSON?
  type: FAQPage
tags:
- how to read qr code
- barcode extraction
- GroupDocs.Parser
- Java PDF processing
- QR code reading
title: 如何使用 GroupDocs.Parser 从 PDF 页面读取 QR 码
type: docs
url: /zh/java/barcode-extraction/
weight: 10
---

# 如何使用 GroupDocs.Parser 从 PDF 页面读取 QR 码

在本综合指南中，您将学习**如何读取 QR 码**，使用 Java 和 GroupDocs.Parser 从单个 PDF 页面读取 QR 码。教程将引导您完成库的设置、定位特定页面或区域，并仅用几行代码提取解码后的值。您还将获得性能调优技巧、常见问题排查以及真实案例示例，帮助您自信地将条码读取集成到任何基于 Java 的工作流中。

## 快速答案
- **“read QR code java” 是什么意思？** 它指的是使用 Java（通过 GroupDocs.Parser）定位并解码嵌入在 PDF 文件中的 QR 码。  
- **我需要许可证吗？** 临时许可证可用于评估；生产环境需要正式许可证。  
- **支持哪些条码格式？** 超过 30 种常见的 1D 和 2D 格式，包括 QR、Code‑128、DataMatrix 和 UPC。  
- **我可以从特定页面提取条码吗？** 可以——GroupDocs.Parser 允许您定位单个页面或矩形区域。  
- **该库兼容 Java 8+ 吗？** 当然，它兼容 Java 8 及更高版本的运行时。  
- **在大型 PDF 上的提取速度如何？** 将搜索限制在单页和特定区域，可将处理时间相比扫描整个文档降低最多 70 %。

## 什么是 read QR code java？
`Read QR code java` 是使用 Java 代码对 PDF 文档进行编程扫描、检测 QR 码符号并解码其包含的数据的过程。GroupDocs.Parser 抽象了底层图像处理，使您可以专注于业务逻辑，而无需处理 OCR 的细节。

## 为什么使用 GroupDocs.Parser 进行条码提取？
GroupDocs.Parser 支持**50+ 输入和输出格式**，并且能够在不将整个文件加载到内存的情况下处理数百页的 PDF。其纯 Java 引擎消除了对本机依赖的需求，内置的页面区域过滤在大型文档上可将 CPU 使用率降低至原来的 2 倍。这些量化的优势使其成为企业级 Java 应用的可靠选择。

## 前置条件
- Java Development Kit (JDK) 8 或更高版本。  
- 用于依赖管理的 Maven 或 Gradle。  
- 有效的 GroupDocs.Parser for Java 许可证（临时许可证可用于评估）。

## 从特定 PDF 页面读取 QR 码
使用 `Parser` 实例加载 PDF，配置 `BarcodeOptions` 指向目标页面（可选地指定矩形 `PageArea`），然后调用 `extractBarcodes`。该方法返回包含解码后 QR 码值、类型和位置的条码对象集合——让您只需几行 Java 代码即可处理或存储这些数据。

### 步骤 1：将 GroupDocs.Parser 添加到项目中
**`Parser` 库提供了读取 PDF 和提取条码的核心 API。** 将 Maven 依赖（或等效的 Gradle 代码片段）添加到 `pom.xml`，使这些类在类路径上可用。

### 步骤 2：加载 PDF 文档
**`Parser` 类在内存中表示单个 PDF 文件。** 创建实例时传入文件路径，如有需要，可通过 `LoadOptions` 提供密码。此步骤为后续所有操作准备文档。

### 步骤 3：配置 `BarcodeOptions`
**`BarcodeOptions` 定义了扫描的内容和位置。** 将 `pageNumber` 属性设置为要分析的确切页面。如果知道条码出现在特定区域，还可以设置 `pageArea` 矩形（x、y、宽度、高度）以限制搜索范围并提升性能。

### 步骤 4：执行提取
`extractBarcodes` 方法扫描配置的页面并返回检测到的条码集合。调用 `extractBarcodes(barcodeOptions)`。该方法处理所选页面，在内部将其光栅化，并返回一个 `List<Barcode>`，其中每个条目包含：
- `value` – 解码后的字符串，
- `type` – 条码符号类型（例如 QR、CODE_128），
- `rectangle` – 页面上的位置坐标。

### 步骤 5：处理结果
遍历返回的列表，记录每个条码的值，或将集合序列化为 JSON/XML 供下游系统使用。由于 API 返回的是普通的 Java 对象，您可以使用任何 JSON 库（如 Jackson 或 Gson）而无需额外的转换步骤。

> **专业提示：** 在从大量大型 PDF 中提取 QR 码时，跨文件复用单个 `Parser` 实例并使用并行流处理页面。这样可减少对象创建开销，并在多核服务器上将吞吐量提升至最高 2 倍。

## GroupDocs.Parser 如何检测 QR 码？
GroupDocs.Parser 将每个 PDF 页面光栅化为位图，然后运行高性能的条码识别引擎，并行评估 30 多种符号。该引擎采用自适应阈值和边缘检测，即使在低分辨率扫描下也能最大化检测准确性。它还支持多线程处理，可进一步提升多核系统上的性能。

## 支持哪些提取格式？
GroupDocs.Parser 支持**30+ 1D 和 2D 条码类型**，包括 QR、DataMatrix、PDF417、Code‑128、EAN‑13、UPC‑A 和 Aztec。库会自动为每种格式切换到最佳解码算法，在标准质量扫描上实现超过 98 % 的检测率。此外，API 可返回每次检测的置信度分数，帮助您过滤低质量读取。

## 常见问题及解决方案
- **未检测到条码：** 确认 PDF 未加密；如果已加密，请在 `LoadOptions` 中提供密码。  
- **格式检测不正确：** 明确设置 `BarcodeOptions.setBarcodeTypes(Arrays.asList(BarcodeType.QR))`，将引擎仅聚焦于 QR 码。  
- **大型 PDF 的性能瓶颈：** 将提取限制在所需的 `pageNumber`，并在可能时定义 `pageArea`。这可避免将整个文档加载到内存中，将处理时间从分钟缩短至秒级。  
- **扫描已扫描的文档：** GroupDocs.Parser 会自动光栅化扫描页，无需额外的转换步骤。

## 常见问答

**Q: 我可以从受密码保护的 PDF 中提取条码吗？**  
A: 可以。在提取之前，将密码传递给 `Parser` 构造函数或 `LoadOptions` 对象。

**Q: 哪些条码类型不受支持？**  
A: 大多数标准的 1D/2D 条码都受支持；极少数专有格式可能需要自定义处理。

**Q: 我需要先将 PDF 转换为图像吗？**  
A: 不需要。GroupDocs.Parser 直接读取 PDF，仅在必要时进行内部光栅化。

**Q: 我如何将提取限制在单页？**  
A: 在 `BarcodeOptions` 中使用 `pageNumber` 属性定位所需页面。

**Q: 有办法将提取的条码导出为 JSON 吗？**  
A: 可以——提取后，您可以使用任何 JSON 库（如 Jackson 或 Gson）序列化结果对象。

**Q: 如果需要从扫描文档读取 QR code java 怎么办？**  
A: GroupDocs.Parser 会自动光栅化每页，因此您可以在扫描的 PDF 中**read QR code java**，无需额外的转换步骤。

**Q: 在从多页提取 QR code java 时，如何提升检测速度？**  
A: 使用 `pageArea` 限制搜索区域，通过 `BarcodeOptions` 限定格式，并使用并行流处理页面。

## 可用教程
- [检查 Java 条码支持与 GroupDocs.Parser：综合指南](./java-barcode-support-check-groupdocs-parser/)
- [使用 GroupDocs.Parser 的高效 Java PDF 条码提取与 XML 导出](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [使用 GroupDocs.Parser for Java 从文档中提取条码](./extract-barcodes-groupdocs-parser-java/)
- [使用 GroupDocs.Parser for Java 从 PDF 提取条码 | 步骤指南](./extract-barcode-pdf-groupdocs-parser-java/)
- [精通 Java 条码解析与 GroupDocs.Parser：综合指南](./java-barcode-parsing-groupdocs-parser-guide/)

## 其他资源
- [GroupDocs.Parser for Java 文档](https://docs.groupdocs.com/parser/java/)
- [GroupDocs.Parser for Java API 参考](https://reference.groupdocs.com/parser/java/)
- [下载 GroupDocs.Parser for Java](https://releases.groupdocs.com/parser/java/)
- [GroupDocs.Parser 论坛](https://forum.groupdocs.com/c/parser)
- [免费支持](https://forum.groupdocs.com/)
- [临时许可证](https://purchase.groupdocs.com/temporary-license/)

## 参考文献
- [检查 Java 条码支持与 GroupDocs.Parser：综合指南](./java-barcode-support-check-groupdocs-parser/)
- [使用 GroupDocs.Parser 的高效 Java PDF 条码提取与 XML 导出](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [使用 GroupDocs.Parser for Java 从文档中提取条码](./extract-barcodes-groupdocs-parser-java/)
- [使用 GroupDocs.Parser for Java 从 PDF 提取条码 | 步骤指南](./extract-barcode-pdf-groupdocs-parser-java/)
- [精通 Java 条码解析与 GroupDocs.Parser：综合指南](./java-barcode-parsing-groupdocs-parser-guide/)
- [GroupDocs.Parser for Java 文档](https://docs.groupdocs.com/parser/java/)
- [GroupDocs.Parser for Java API 参考](https://reference.groupdocs.com/parser/java/)
- [下载 GroupDocs.Parser for Java](https://releases.groupdocs.com/parser/java/)
- [GroupDocs.Parser 论坛](https://forum.groupdocs.com/c/parser)
- [免费支持](https://forum.groupdocs.com/)
- [临时许可证](https://purchase.groupdocs.com/temporary-license/)

## 相关教程
- [检查 Java 条码支持与 GroupDocs.Parser - 综合指南](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [如何使用 GroupDocs.Parser for Java 从 URL 加载 PDF](/parser/java/document-loading/)
- [Java PDF 文本提取与 GroupDocs.Parser – 完整指南](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)

---

**最后更新：** 2026-12-11  
**测试环境：** GroupDocs.Parser for Java 23.12  
**作者：** GroupDocs  

## 相关教程
- [检查 Java 条码支持与 GroupDocs.Parser - 综合指南](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [如何使用 GroupDocs.Parser for Java 从 URL 加载 PDF](/parser/java/document-loading/)
- [Java PDF 文本提取与 GroupDocs.Parser – 完整指南](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)