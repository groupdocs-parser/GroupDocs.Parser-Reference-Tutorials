---
date: '2026-12-22'
description: Tìm hiểu cách đọc mã QR từ PDF trong Java bằng GroupDocs.Parser và xuất
  dữ liệu mã vạch sang XML để xử lý tiếp theo.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Tìm hiểu cách đọc mã QR từ PDF trong Java với GroupDocs.Parser, sau
  đó xuất dữ liệu đã giải mã sang XML để tích hợp liền mạch với hệ thống ERP hoặc
  phân tích. (158 ký tự)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Đọc mã QR từ PDF trong Java với GroupDocs.Parser
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Learn how to read QR codes from PDF in Java using GroupDocs.Parser
    and export the barcode data to XML for downstream processing.
  headline: Read QR codes from PDF in Java with GroupDocs.Parser
  type: TechArticle
- description: Learn how to read QR codes from PDF in Java using GroupDocs.Parser
    and export the barcode data to XML for downstream processing.
  name: Read QR codes from PDF in Java with GroupDocs.Parser
  steps:
  - name: verify barcode support
    text: 'Before attempting extraction, confirm that the document format supports
      barcode scanning: *Explanation:* This guard prevents runtime errors on unsupported
      file types.'
  - name: configure barcode options (read QR codes Java)
    text: '`BarcodeOptions` is a configuration object that lets you specify which
      barcode symbologies to detect, set the scanning quality mode, and fine‑tune
      parameters such as detection thresholds, ensuring optimal performance for the
      target QR codes. *Explanation:* `QualityMode.Low` speeds up processing; swi'
  - name: extract the QR data
    text: '`parser.getBarcodes(options)` scans the document using the provided `BarcodeOptions`
      and returns a collection of `PageBarcodeArea` objects, each encapsulating the
      decoded QR value, the page number, and the exact coordinates of the barcode
      within the page, allowing precise downstream handling. *Expla'
  - name: initialise the XML exporter
    text: '`XmlExporter` is a utility class that transforms a collection of barcode
      objects into a well‑structured XML document, automatically generating elements
      for each barcode with attributes for page index, position, and decoded value,
      which can then be saved or streamed to other systems. *Explanation:* T'
  - name: write the XML file
    text: 'Save the extracted QR information to disk: *Explanation:* The resulting
      `data.xml` contains one `<Barcode>` element per QR code, with attributes for
      page number, coordinates, and decoded value.'
  type: HowTo
- description: Frequently asked questions about QR code extraction with GroupDocs.Parser.
  mainEntity:
  - answer: Yes, the library supports barcode extraction from common image formats
      (PNG, JPEG, TIFF).
    question: Can I extract barcodes from image files using GroupDocs.Parser?
  - answer: QR, Code 39, Code 128, DataMatrix, PDF417, and many more. Refer to the
      API docs for the full list.
    question: What barcode formats are recognized?
  name: FAQ
  type: FAQPage
tags:
- extract QR
- GroupDocs.Parser
- Java PDF processing
- barcode extraction
- XML export
title: Cách đọc mã QR từ PDF trong Java với GroupDocs.Parser
type: docs
url: /vi/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Cách đọc mã QR từ PDF trong Java với GroupDocs.Parser

Trong các quy trình kinh doanh hiện đại, **đọc mã QR từ PDF** có thể biến nút thắt nhập liệu thủ công thành một quy trình tự động hoàn toàn. Dù bạn đang xử lý manifest vận chuyển, biên lai bán lẻ, hay danh mục sản phẩm, việc trích xuất thông tin QR nhanh chóng và đáng tin cậy là cần thiết cho các hệ thống hạ tầng như ERP, quản lý tồn kho, hoặc nền tảng phân tích. Hướng dẫn này sẽ chỉ cho bạn cách sử dụng **GroupDocs.Parser for Java** để phát hiện mã QR (và các mã vạch khác) trong PDF và xuất kết quả ra một tệp XML sạch mà các dịch vụ hạ tầng của bạn có thể tiêu thụ.

## Câu trả lời nhanh
- **GroupDocs.Parser for Java làm gì?** Nó đọc các tệp PDF và trích xuất dữ liệu có cấu trúc như mã vạch, bảng và văn bản.  
- **Cách đọc mã QR từ PDF?** Cấu hình `BarcodeOptions` với loại QR và gọi `parser.getBarcodes()`.  
- **Tôi có thể đọc mã QR trong Java không?** Có — đặt loại mã vạch thành `"QR"` trong tùy chọn.  
- **Tôi có cần giấy phép không?** Bản dùng thử hoạt động cho việc kiểm tra; giấy phép thương mại cần thiết cho môi trường sản xuất.  
- **Phiên bản Java nào được yêu cầu?** Khuyến nghị sử dụng Java 8 hoặc cao hơn.

## “Đọc QR từ PDF” là gì trong ngữ cảnh xử lý PDF?
Đọc QR từ PDF có nghĩa là quét từng trang để tìm các đồ họa được mã hoá QR, giải mã dữ liệu nhúng và trả về dưới dạng thân thiện với chương trình. GroupDocs.Parser trừu tượng hoá việc phân tích ảnh mức thấp, xử lý chuyển đổi ảnh, nhị phân hoá và sửa lỗi, giúp các nhà phát triển tập trung vào logic kinh doanh thay vì thao tác trên pixel.

## Tại sao nên sử dụng GroupDocs.Parser để trích xuất QR?
GroupDocs.Parser hỗ trợ **hơn 30 định dạng đầu vào** và có thể xử lý PDF lên tới **500 MB** mà không cần tải toàn bộ tệp vào bộ nhớ, cung cấp kết quả độ chính xác cao ngay cả trên các bản quét độ phân giải thấp. Bạn có thể chọn `QualityMode.Low` để tăng tốc hoặc `QualityMode.High` để đạt độ chính xác tối đa, và cùng một API hoạt động cho PDF, hình ảnh và tài liệu Office, loại bỏ nhu cầu sử dụng nhiều thư viện.

## Yêu cầu trước
- **GroupDocs.Parser for Java** (phiên bản 25.5 hoặc mới hơn).  
- Maven hoặc tải JAR thủ công.  
- Môi trường phát triển Java 8+ (IntelliJ IDEA, Eclipse, hoặc bất kỳ trình soạn thảo nào).  

## Cài đặt GroupDocs.Parser cho Java
### Sử dụng Maven
Add the GroupDocs repository and dependency to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>repository.groupdocs.com</id>
        <name>GroupDocs Repository</name>
        <url>https://releases.groupdocs.com/parser/java/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.groupdocs</groupId>
        <artifactId>groupdocs-parser</artifactId>
        <version>25.5</version>
    </dependency>
</dependencies>
```

### Tải trực tiếp
Alternatively, download the latest JAR from [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

```xml
<repositories>
    <repository>
        <id>repository.groupdocs.com</id>
        <name>GroupDocs Repository</name>
        <url>https://releases.groupdocs.com/parser/java/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.groupdocs</groupId>
        <artifactId>groupdocs-parser</artifactId>
        <version>25.5</version>
    </dependency>
</dependencies>
```

#### Các bước lấy giấy phép
- **Free trial:** Dùng thử 30 ngày với đầy đủ tính năng.  
- **Temporary license:** Yêu cầu khóa tạm thời để đánh giá kéo dài qua [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Purchase:** Mua giấy phép thương mại cho triển khai sản xuất.

### Khởi tạo và cấu hình cơ bản
`Parser` là lớp cốt lõi trong GroupDocs.Parser đại diện cho một tài liệu và cung cấp các phương thức để trích xuất nội dung như văn bản, bảng và mã vạch.

Create a `Parser` instance that points to the PDF you want to analyze:

```java
import com.groupdocs.parser.Parser;

class BarcodeExtractor {
    public static void main(String[] args) {
        // Initialize Parser object with the path to your PDF document.
        try (Parser parser = new Parser("YOUR_DOCUMENT_DIRECTORY")) {
            // Additional setup and usage will follow in the next sections.
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Cách đọc mã QR trong PDF Java bằng GroupDocs.Parser
Tải PDF, cấu hình các tùy chọn đặc thù cho QR, gọi phương thức trích xuất, và sau đó xuất kết quả ra XML. Quy trình toàn diện này cho phép bạn tích hợp dữ liệu QR vào bất kỳ dịch vụ Java hạ tầng nào chỉ với vài dòng mã.

### Bước 1: xác minh hỗ trợ mã vạch
Before attempting extraction, confirm that the document format supports barcode scanning:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Giải thích:* Điều kiện này ngăn ngừa lỗi thời gian chạy khi loại tệp không được hỗ trợ.

### Bước 2: cấu hình tùy chọn mã vạch (đọc QR trong Java)
`BarcodeOptions` là một đối tượng cấu hình cho phép bạn chỉ định các loại mã vạch cần phát hiện, đặt chế độ chất lượng quét, và tinh chỉnh các tham số như ngưỡng phát hiện, đảm bảo hiệu suất tối ưu cho các mã QR mục tiêu.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Giải thích:* `QualityMode.Low` tăng tốc xử lý; chuyển sang `High` nếu bạn cần độ chính xác cao hơn. Tham số `"QR"` chỉ cho engine tìm kiếm các mã vạch loại QR.

### Bước 3: trích xuất dữ liệu QR
`parser.getBarcodes(options)` quét tài liệu bằng `BarcodeOptions` đã cung cấp và trả về một tập hợp các đối tượng `PageBarcodeArea`, mỗi đối tượng chứa giá trị QR đã giải mã, số trang và tọa độ chính xác của mã vạch trong trang, cho phép xử lý hạ tầng chính xác.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Giải thích:* `parser.getBarcodes` trả về một tập hợp có thể lặp lại các đối tượng `PageBarcodeArea`, mỗi đối tượng chứa giá trị QR đã giải mã và vị trí của nó trên trang.

## Xuất dữ liệu đã trích xuất ra XML
### Bước 4: khởi tạo bộ xuất XML
`XmlExporter` là một lớp tiện ích chuyển đổi một tập hợp các đối tượng mã vạch thành một tài liệu XML có cấu trúc tốt, tự động tạo các phần tử cho mỗi mã vạch với các thuộc tính như chỉ mục trang, vị trí và giá trị đã giải mã, sau đó có thể lưu hoặc truyền tới các hệ thống khác.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Giải thích:* `XmlExporter` xử lý việc tuần tự hoá các đối tượng mã vạch thành XML chuẩn, sẵn sàng tích hợp với hệ thống ERP hoặc quản lý tồn kho.

### Bước 5: ghi tệp XML
Save the extracted QR information to disk:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Giải thích:* Tệp `data.xml` kết quả chứa một phần tử `<Barcode>` cho mỗi mã QR, với các thuộc tính cho số trang, tọa độ và giá trị đã giải mã.

## Ứng dụng thực tiễn
1. **Quản lý tồn kho:** Tự động điền dữ liệu vào cơ sở dữ liệu kho bằng cách đọc thẻ QR trên các PDF vận chuyển đến.  
2. **Tầm nhìn chuỗi cung ứng:** Theo dõi gói hàng theo thời gian thực bằng cách trích xuất các định danh QR được nhúng trong tài liệu logistics.  
3. **Biên lai bán lẻ:** Lấy thông tin khuyến mãi hoặc bảo hành từ mã QR được in trên biên lai kỹ thuật số.

## Các cân nhắc về hiệu năng
- **Quản lý bộ nhớ:** Đối với các PDF rất lớn, xử lý các trang theo dạng streaming thay vì tải toàn bộ tệp vào bộ nhớ.  
- **Lựa chọn QualityMode:** Sử dụng `Low` cho xử lý hàng loạt; chuyển sang `High` khi làm việc với các bản quét độ phân giải thấp.  
- **Cập nhật thư viện:** Giữ GroupDocs.Parser luôn cập nhật để hưởng lợi từ các cải tiến hiệu năng và sửa lỗi mới nhất.

## Các vấn đề thường gặp & khắc phục
| Triệu chứng | Nguyên nhân có thể | Cách khắc phục |
|------------|--------------------|----------------|
| Không có mã vạch nào được trả về | Đã chỉ định loại mã vạch sai | Thay đổi `"QR"` thành loại phù hợp (ví dụ, `"CODE_128"`). |
| Lỗi hết bộ nhớ khi xử lý PDF lớn | Toàn bộ tài liệu được tải cùng một lúc | Xử lý từng trang riêng lẻ hoặc tăng kích thước heap JVM (`-Xmx2g`). |
| Tệp XML trống | `exportBarcodes` được gọi trước khi trích xuất | Đảm bảo `parser.getBarcodes(options)` trả về dữ liệu trước khi xuất. |

## Câu hỏi thường gặp
**Q: Tôi có thể trích xuất mã vạch từ tệp hình ảnh bằng GroupDocs.Parser không?**  
A: Có, thư viện hỗ trợ trích xuất mã vạch từ các định dạng hình ảnh phổ biến (PNG, JPEG, TIFF).

**Q: Những định dạng mã vạch nào được nhận dạng?**  
A: QR, Code 39, Code 128, DataMatrix, PDF417, và nhiều hơn nữa. Tham khảo tài liệu API để biết danh sách đầy đủ.

**Q: Tôi nên xử lý PDF có mật khẩu như thế nào?**  
A: Truyền mật khẩu vào hàm khởi tạo `Parser`: `new Parser(filePath, "password")`.

**Q: Phiên bản dùng thử có đủ cho việc kiểm tra sản xuất không?**  
A: Bản dùng thử cung cấp đầy đủ chức năng nhưng sẽ thêm watermark vào dữ liệu đã trích xuất. Đối với môi trường sản xuất, cần mua giấy phép thương mại.

**Q: Nếu PDF của tôi chứa cả mã QR và mã vạch tuyến tính thì sao?**  
A: Tạo nhiều đối tượng `BarcodeOptions` hoặc truyền một mảng các loại để quét tất cả các định dạng cần thiết trong một lần.

**Last Updated:** 2026-12-22  
**Tested with:** GroupDocs.Parser 25.5  
**Author:** GroupDocs  

## Tài nguyên
- [Tài liệu GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [Tham khảo API](https://reference.groupdocs.com/parser/java)
- [Tải xuống GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [Kho GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Diễn đàn hỗ trợ miễn phí](https://forum.groupdocs.com/c/parser)

## Các hướng dẫn liên quan

- [Trích xuất mã vạch PDF bằng GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Cách tải PDF từ URL với GroupDocs.Parser cho Java](/parser/java/document-loading/)
- [Trích xuất dữ liệu biểu mẫu PDF bằng GroupDocs.Parser trong Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)