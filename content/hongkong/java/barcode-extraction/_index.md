---
date: 2026-12-11
description: 如何使用 GroupDocs.Parser 從 PDF 頁面讀取 QR 代碼。了解 Java 條碼提取、支援的格式以及最佳實踐。
images:
- /java/barcode-extraction/og-image.png
keywords:
- how to read qr code
- read barcode pdf java
- GroupDocs.Parser barcode extraction
- Java PDF barcode reader
lastmod: 2026-12-11
og_description: 如何使用 GroupDocs.Parser 從 PDF 頁面讀取 QR 代碼。探索 Java 條碼提取、支援的格式以及效能技巧。
og_image_alt: Guide showing how to read QR code from a PDF page using GroupDocs.Parser
og_title: 如何使用 GroupDocs.Parser 從 PDF 頁面讀取 QR 代碼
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
title: 如何使用 GroupDocs.Parser 從 PDF 頁面讀取 QR 代碼
type: docs
url: /zh-hant/java/barcode-extraction/
weight: 10
---

# 如何從 PDF 頁面讀取 QR 代碼（使用 GroupDocs.Parser）

在本完整指南中，您將學習 **如何從單一 PDF 頁面讀取 QR 代碼**，使用 Java 與 GroupDocs.Parser。教學將帶您設定函式庫、定位特定頁面或區域，並在僅幾行程式碼內提取解碼後的值。您還會獲得效能調校技巧、常見問題排除，以及實務案例示例，讓您能自信地將條碼讀取整合至任何基於 Java 的工作流程。

## 快速答案
- **「read QR code java」是什麼意思？** 它表示使用 Java（透過 GroupDocs.Parser）在 PDF 檔案中定位並解碼嵌入的 QR 代碼。  
- **我需要授權嗎？** 臨時授權可用於評估；正式授權則需於生產環境使用。  
- **支援哪些條碼格式？** 超過 30 種常見的 1D 與 2D 格式，包括 QR、Code‑128、DataMatrix 以及 UPC。  
- **我可以從特定頁面提取條碼嗎？** 可以 — GroupDocs.Parser 允許您針對單一頁面或矩形區域。  
- **此函式庫相容於 Java 8+ 嗎？** 當然，支援 Java 8 及更新的執行環境。  
- **在大型 PDF 上的提取速度如何？** 將搜尋限制於單一頁面與特定區域，可較掃描整份文件快最高 70 %。

## 什麼是 read QR code java？
`Read QR code java` 是使用 Java 程式碼以程式化方式掃描 PDF 文件、偵測 QR 代碼符號並解碼其內含資料的過程。GroupDocs.Parser 抽象化低階影像處理，讓您專注於業務邏輯，而不必處理 OCR 的細節。

## 為何使用 GroupDocs.Parser 進行條碼提取？
GroupDocs.Parser 支援 **50+ 種輸入與輸出格式**，且能在不將整個檔案載入記憶體的情況下處理數百頁的 PDF。其純 Java 引擎免除本機相依性，內建的頁面區域過濾可在大型文件上將 CPU 使用率降低最高 2 倍。這些可量化的優勢使其成為企業級 Java 應用的可靠選擇。

## 前置條件
- Java Development Kit（JDK）8 或更新版本。  
- Maven 或 Gradle 用於相依管理。  
- 有效的 GroupDocs.Parser for Java 授權（臨時授權可用於評估）。

## 從特定 PDF 頁面讀取 QR 代碼
使用 `Parser` 實例載入 PDF，設定 `BarcodeOptions` 指向目標頁面（亦可選擇矩形 `PageArea`），然後呼叫 `extractBarcodes`。此方法會回傳包含已解碼 QR 代碼值、類型與位置的條碼物件集合，讓您僅用幾行 Java 程式碼即可處理或儲存資料。

### 步驟 1：將 GroupDocs.Parser 加入您的專案
**`Parser` 函式庫提供讀取 PDF 與提取條碼的核心 API。** 將 Maven 依賴（或等效的 Gradle 片段）加入您的 `pom.xml`，使類別可於 classpath 中使用。

### 步驟 2：載入 PDF 文件
**`Parser` 類別代表記憶體中的單一 PDF 檔案。** 建立實例，傳入檔案路徑，必要時可透過 `LoadOptions` 提供密碼。此步驟為後續所有操作做好準備。

### 步驟 3：設定 `BarcodeOptions`
**`BarcodeOptions` 定義掃描的內容與位置。** 設定 `pageNumber` 屬性為欲分析的確切頁碼。若已知條碼出現在特定區域，亦可設定 `pageArea` 矩形（x、y、寬度、高度）以限制搜尋範圍並提升效能。

### 步驟 4：執行提取
`extractBarcodes` 方法會掃描已設定的頁面，回傳偵測到的條碼集合。呼叫 `extractBarcodes(barcodeOptions)`。此方法處理所選頁面，內部將其光柵化，並回傳 `List<Barcode>`，其中每個項目包含：
- `value` – 解碼後的字串，
- `type` – 條碼符號類型（例如 QR、CODE_128），
- `rectangle` – 頁面上的座標位置。

### 步驟 5：處理結果
遍歷回傳的清單，記錄每個條碼的值，或將集合序列化為 JSON/XML 供下游系統使用。由於 API 回傳純 Java 物件，您可使用任何 JSON 函式庫（如 Jackson 或 Gson）而無需額外轉換步驟。

> **專業提示：** 在大量大型 PDF 中提取 QR 代碼時，於多個檔案間重複使用單一 `Parser` 實例，並以平行串流處理頁面。此作法可減少物件建立開銷，並在多核心伺服器上提升吞吐量最高 2 倍。

## GroupDocs.Parser 如何偵測 QR 代碼？
GroupDocs.Parser 會將每個 PDF 頁面光柵化為位圖，接著執行高效能的條碼辨識引擎，同時評估 30 多種符號。該引擎採用自適應閾值與邊緣偵測，以在低解析度掃描中仍能最大化偵測準確度。它亦支援多執行緒處理，進一步提升多核心系統的效能。

## 提取支援哪些格式？
GroupDocs.Parser 支援 **30+ 種 1D 與 2D 條碼類型**，包括 QR、DataMatrix、PDF417、Code‑128、EAN‑13、UPC‑A 與 Aztec。函式庫會自動切換至每種格式的最佳解碼演算法，在標準品質掃描上提供超過 98 % 的偵測率。此外，API 可回傳每次偵測的信心分數，協助您過濾低品質讀取。

## 常見問題與解決方案
- **未偵測到條碼：** 確認 PDF 未加密；若已加密，請在 `LoadOptions` 中提供密碼。  
- **格式偵測不正確：** 明確設定 `BarcodeOptions.setBarcodeTypes(Arrays.asList(BarcodeType.QR))`，將引擎聚焦於 QR 代碼。  
- **大型 PDF 的效能瓶頸：** 限制提取至所需的 `pageNumber`，並在可能時定義 `pageArea`。此作法避免將整份文件載入記憶體，可將處理時間從分鐘縮減至秒級。  
- **掃描已掃描的文件：** GroupDocs.Parser 會自動光柵化掃描頁面，無需額外轉換步驟。

## 常見問答

**Q: 我可以從受密碼保護的 PDF 提取條碼嗎？**  
A: 可以。於提取前將密碼傳入 `Parser` 建構子或 `LoadOptions` 物件。

**Q: 哪些條碼類型不受支援？**  
A: 大多數標準的 1D/2D 條碼皆受支援；極少數專有格式可能需要自訂處理。

**Q: 我需要先將 PDF 轉換為影像嗎？**  
A: 不需要。GroupDocs.Parser 直接讀取 PDF，僅在必要時執行內部光柵化。

**Q: 我如何將提取限制於單一頁面？**  
A: 在 `BarcodeOptions` 中使用 `pageNumber` 屬性以鎖定目標頁面。

**Q: 有辦法將提取的條碼匯出為 JSON 嗎？**  
A: 有——提取後，您可使用任何 JSON 函式庫（如 Jackson 或 Gson）序列化結果物件。

**Q: 如果需要從掃描文件中 read QR code java，該怎麼辦？**  
A: GroupDocs.Parser 會自動光柵化每頁，您可直接 **read QR code java** 從掃描的 PDF，無需額外轉換步驟。

**Q: 在從多頁提取 QR code java 時，如何提升偵測速度？**  
A: 使用 `pageArea` 限制搜尋區域，透過 `BarcodeOptions` 限定格式，並以平行串流處理頁面。

## 可用教學

- [Check Java barcode support with GroupDocs.Parser: a comprehensive guide](./java-barcode-support-check-groupdocs-parser/)
- [Efficient Java PDF barcode extraction and XML export using GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Extract barcodes from documents using GroupDocs.Parser for Java](./extract-barcodes-groupdocs-parser-java/)
- [Extract barcodes from PDFs using GroupDocs.Parser for Java | step‑by‑step guide](./extract-barcode-pdf-groupdocs-parser-java/)
- [Master Java barcode parsing with GroupDocs.Parser: a comprehensive guide](./java-barcode-parsing-groupdocs-parser-guide/)

## 其他資源

- [GroupDocs.Parser for Java documentation](https://docs.groupdocs.com/parser/java/)
- [GroupDocs.Parser for Java API reference](https://reference.groupdocs.com/parser/java/)
- [Download GroupDocs.Parser for Java](https://releases.groupdocs.com/parser/java/)
- [GroupDocs.Parser forum](https://forum.groupdocs.com/c/parser)
- [Free support](https://forum.groupdocs.com/)
- [Temporary license](https://purchase.groupdocs.com/temporary-license/)

## 參考資料

- [Check Java barcode support with GroupDocs.Parser: a comprehensive guide](./java-barcode-support-check-groupdocs-parser/)
- [Efficient Java PDF barcode extraction and XML export using GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Extract barcodes from documents using GroupDocs.Parser for Java](./extract-barcodes-groupdocs-parser-java/)
- [Extract barcodes from PDFs using GroupDocs.Parser for Java | step‑by‑step guide](./extract-barcode-pdf-groupdocs-parser-java/)
- [Master Java barcode parsing with GroupDocs.Parser: a comprehensive guide](./java-barcode-parsing-groupdocs-parser-guide/)
- [GroupDocs.Parser for Java Documentation](https://docs.groupdocs.com/parser/java/)
- [GroupDocs.Parser for Java API Reference](https://reference.groupdocs.com/parser/java/)
- [Download GroupDocs.Parser for Java](https://releases.groupdocs.com/parser/java/)
- [GroupDocs.Parser Forum](https://forum.groupdocs.com/c/parser)
- [Free Support](https://forum.groupdocs.com/)
- [Temporary License](https://purchase.groupdocs.com/temporary-license/)

## 相關教學

- [Check Barcode Support Java with GroupDocs.Parser - A Comprehensive Guide](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [How to Load PDF from URL with GroupDocs.Parser for Java](/parser/java/document-loading/)
- [java pdf text extraction with GroupDocs.Parser – Complete Guide](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)

---

**最後更新：** 2026-12-11  
**測試環境：** GroupDocs.Parser for Java 23.12  
**作者：** GroupDocs  

## 相關教學

- [Check Barcode Support Java with GroupDocs.Parser - A Comprehensive Guide](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [How to Load PDF from URL with GroupDocs.Parser for Java](/parser/java/document-loading/)
- [java pdf text extraction with GroupDocs.Parser – Complete Guide](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)