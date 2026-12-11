---
date: 2026-12-11
description: Cách đọc mã QR từ một trang PDF bằng GroupDocs.Parser. Tìm hiểu cách
  trích xuất mã vạch Java, các định dạng được hỗ trợ và các thực hành tốt nhất.
images:
- /java/barcode-extraction/og-image.png
keywords:
- how to read qr code
- read barcode pdf java
- GroupDocs.Parser barcode extraction
- Java PDF barcode reader
lastmod: 2026-12-11
og_description: Cách đọc mã QR từ một trang PDF bằng GroupDocs.Parser. Khám phá cách
  trích xuất mã vạch Java, các định dạng được hỗ trợ và các mẹo về hiệu năng.
og_image_alt: Guide showing how to read QR code from a PDF page using GroupDocs.Parser
og_title: Cách đọc mã QR từ trang PDF bằng GroupDocs.Parser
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
title: Cách đọc mã QR từ trang PDF bằng GroupDocs.Parser
type: docs
url: /vi/java/barcode-extraction/
weight: 10
---

# Cách đọc mã QR từ một trang PDF bằng GroupDocs.Parser

Trong hướng dẫn toàn diện này, bạn sẽ học **cách đọc mã QR** từ một trang PDF duy nhất bằng Java và GroupDocs.Parser. Bài học sẽ hướng dẫn bạn thiết lập thư viện, chỉ định một trang hoặc vùng cụ thể, và trích xuất giá trị đã giải mã chỉ trong vài dòng code. Bạn cũng sẽ nhận được các mẹo tối ưu hoá hiệu năng, cách khắc phục các vấn đề thường gặp, và các ví dụ thực tế để có thể tích hợp việc đọc mã vạch vào bất kỳ quy trình làm việc nào dựa trên Java một cách tự tin.

## Câu trả lời nhanh
- **“read QR code java” có nghĩa là gì?** Nó có nghĩa là sử dụng Java (thông qua GroupDocs.Parser) để xác định và giải mã các mã QR được nhúng trong tệp PDF.  
- **Tôi có cần giấy phép không?** Giấy phép tạm thời hoạt động cho việc đánh giá; giấy phép đầy đủ cần thiết cho môi trường sản xuất.  
- **Các định dạng mã vạch nào được hỗ trợ?** Hơn 30 định dạng 1D và 2D phổ biến, bao gồm QR, Code‑128, DataMatrix và UPC.  
- **Tôi có thể trích xuất mã vạch từ một trang cụ thể không?** Có — GroupDocs.Parser cho phép bạn nhắm mục tiêu các trang riêng lẻ hoặc các vùng hình chữ nhật.  
- **Thư viện có tương thích với Java 8+ không?** Hoàn toàn, nó hoạt động với Java 8 và các runtime mới hơn.  
- **Việc trích xuất trên các PDF lớn nhanh như thế nào?** Giới hạn tìm kiếm chỉ trong một trang và một khu vực xác định có thể giảm thời gian xử lý tới 70 % so với việc quét toàn bộ tài liệu.

## Đọc mã QR java là gì?
`Read QR code java` là quá trình quét một tài liệu PDF bằng code Java, phát hiện các ký hiệu mã QR và giải mã dữ liệu chúng chứa. GroupDocs.Parser trừu tượng hoá việc xử lý ảnh ở mức thấp, cho phép bạn tập trung vào logic nghiệp vụ thay vì các chi tiết phức tạp của OCR.

## Tại sao nên sử dụng GroupDocs.Parser để trích xuất mã vạch?
GroupDocs.Parser hỗ trợ **hơn 50 định dạng đầu vào và đầu ra** và có thể xử lý các PDF hàng trăm trang mà không cần tải toàn bộ tệp vào bộ nhớ. Động cơ thuần Java loại bỏ nhu cầu về các phụ thuộc native, và bộ lọc khu vực trang tích hợp giảm mức tiêu thụ CPU tới 2× trên các tài liệu lớn. Những lợi ích định lượng này khiến nó trở thành lựa chọn đáng tin cậy cho các ứng dụng Java cấp doanh nghiệp.

## Yêu cầu trước
- Java Development Kit (JDK) 8 hoặc mới hơn.  
- Maven hoặc Gradle để quản lý phụ thuộc.  
- Giấy phép GroupDocs.Parser cho Java hợp lệ (giấy phép tạm thời đủ cho việc đánh giá).

## Đọc mã QR từ một trang PDF cụ thể
Tải PDF bằng một thể hiện `Parser`, cấu hình `BarcodeOptions` để chỉ tới trang mong muốn (và tùy chọn một `PageArea` hình chữ nhật), sau đó gọi `extractBarcodes`. Phương thức trả về một tập hợp các đối tượng barcode bao gồm giá trị QR‑code đã giải mã, loại và vị trí — cho phép bạn xử lý hoặc lưu trữ dữ liệu chỉ trong vài dòng Java.

### Bước 1: thêm GroupDocs.Parser vào dự án của bạn
**Thư viện `Parser` cung cấp API cốt lõi để đọc PDF và trích xuất mã vạch.** Thêm phụ thuộc Maven (hoặc đoạn mã Gradle tương đương) vào `pom.xml` để các lớp có sẵn trên classpath.

### Bước 2: tải tài liệu PDF
**Lớp `Parser` đại diện cho một tệp PDF duy nhất trong bộ nhớ.** Tạo một thể hiện, truyền đường dẫn tệp và, nếu cần, mật khẩu qua `LoadOptions`. Bước này chuẩn bị tài liệu cho mọi thao tác tiếp theo.

### Bước 3: cấu hình `BarcodeOptions`
**`BarcodeOptions` xác định những gì và ở đâu để quét.** Đặt thuộc tính `pageNumber` thành số trang chính xác bạn muốn phân tích. Nếu bạn biết barcode xuất hiện ở một vùng cụ thể, cũng đặt hình chữ nhật `pageArea` (x, y, width, height) để giới hạn khu vực tìm kiếm và tăng hiệu năng.

### Bước 4: thực hiện trích xuất
Phương thức `extractBarcodes` quét các trang đã cấu hình và trả về một tập hợp các barcode được phát hiện. Gọi `extractBarcodes(barcodeOptions)`. Phương thức xử lý trang đã chọn, raster hoá nội bộ, và trả về một `List<Barcode>` trong đó mỗi mục chứa:
- `value` – chuỗi đã giải mã,
- `type` – ký hiệu barcode (ví dụ: QR, CODE_128),
- `rectangle` – tọa độ vị trí trên trang.

### Bước 5: xử lý kết quả
Duyệt qua danh sách trả về, ghi log giá trị của mỗi barcode, hoặc tuần tự hoá tập hợp thành JSON/XML cho các hệ thống downstream. Vì API trả về các đối tượng Java thuần, bạn có thể dùng bất kỳ thư viện JSON nào như Jackson hoặc Gson mà không cần bước chuyển đổi thêm.

> **Pro tip:** Khi trích xuất mã QR từ nhiều PDF lớn, tái sử dụng một thể hiện `Parser` duy nhất cho các tệp và xử lý các trang bằng parallel streams. Điều này giảm chi phí tạo đối tượng và có thể tăng thông lượng tới 2× trên các máy chủ đa nhân.

## GroupDocs.Parser phát hiện mã QR như thế nào?
GroupDocs.Parser raster hoá mỗi trang PDF thành bitmap, sau đó chạy một engine nhận dạng barcode hiệu suất cao đánh giá hơn 30 ký hiệu đồng thời. Engine áp dụng ngưỡng thích nghi và phát hiện cạnh để tối đa hoá độ chính xác ngay cả trên các bản scan độ phân giải thấp. Nó cũng hỗ trợ xử lý đa luồng, giúp cải thiện hiệu năng trên các hệ thống đa nhân.

## Các định dạng nào được hỗ trợ để trích xuất?
GroupDocs.Parser hỗ trợ **hơn 30 loại barcode 1D và 2D**, bao gồm QR, DataMatrix, PDF417, Code‑128, EAN‑13, UPC‑A và Aztec. Thư viện tự động chuyển sang thuật toán giải mã tối ưu cho mỗi định dạng, đạt tỷ lệ phát hiện trên 98 % trên các bản scan chất lượng tiêu chuẩn. Thêm vào đó, API có thể trả về điểm confidence cho mỗi lần phát hiện, giúp bạn lọc các kết quả chất lượng thấp.

## Các vấn đề thường gặp và giải pháp
- **Không phát hiện được barcode:** Kiểm tra PDF không bị mã hoá; nếu có, cung cấp mật khẩu trong `LoadOptions`.  
- **Nhận dạng sai định dạng:** Đặt rõ `BarcodeOptions.setBarcodeTypes(Arrays.asList(BarcodeType.QR))` để engine chỉ tập trung vào mã QR.  
- **Nút thắt hiệu năng trên PDF lớn:** Giới hạn trích xuất chỉ ở `pageNumber` cần thiết và, nếu có thể, định nghĩa `pageArea`. Điều này tránh tải toàn bộ tài liệu vào bộ nhớ và có thể rút ngắn thời gian xử lý từ phút xuống giây.  
- **Quét tài liệu đã scan:** GroupDocs.Parser tự động raster hoá các trang đã scan, không cần bước chuyển đổi bổ sung.

## Câu hỏi thường gặp

**Q: Tôi có thể trích xuất barcode từ PDF được bảo vệ bằng mật khẩu không?**  
A: Có. Truyền mật khẩu vào constructor của `Parser` hoặc đối tượng `LoadOptions` trước khi thực hiện trích xuất.

**Q: Những loại barcode nào không được hỗ trợ?**  
A: Hầu hết các barcode 1D/2D tiêu chuẩn đều được hỗ trợ; các định dạng độc quyền hiếm gặp có thể cần xử lý tùy chỉnh.

**Q: Tôi có cần chuyển PDF sang ảnh trước không?**  
A: Không. GroupDocs.Parser đọc trực tiếp PDF và chỉ thực hiện raster hoá nội bộ khi cần.

**Q: Làm sao để giới hạn trích xuất chỉ một trang?**  
A: Sử dụng thuộc tính `pageNumber` trong `BarcodeOptions` để nhắm mục tiêu trang mong muốn.

**Q: Có cách xuất các barcode đã trích xuất ra JSON không?**  
A: Có — sau khi trích xuất, bạn có thể tuần tự hoá các đối tượng kết quả bằng bất kỳ thư viện JSON nào (ví dụ: Jackson hoặc Gson).

**Q: Nếu tôi cần đọc QR code java từ tài liệu đã scan thì sao?**  
A: GroupDocs.Parser tự động raster hoá mỗi trang, vì vậy bạn có thể **read QR code java** từ PDF đã scan mà không cần bước chuyển đổi thêm.

**Q: Làm sao cải thiện tốc độ phát hiện khi trích xuất QR code java từ nhiều trang?**  
A: Hạn chế khu vực tìm kiếm bằng `pageArea`, giới hạn định dạng qua `BarcodeOptions`, và xử lý các trang bằng parallel streams.

## Các hướng dẫn có sẵn

- [Kiểm tra hỗ trợ barcode Java với GroupDocs.Parser: hướng dẫn toàn diện](./java-barcode-support-check-groupdocs-parser/)
- [Trích xuất barcode PDF Java hiệu quả và xuất XML bằng GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Trích xuất barcode từ tài liệu bằng GroupDocs.Parser cho Java](./extract-barcodes-groupdocs-parser-java/)
- [Trích xuất barcode từ PDF bằng GroupDocs.Parser cho Java | hướng dẫn chi tiết](./extract-barcode-pdf-groupdocs-parser-java/)
- [Làm chủ phân tích barcode Java với GroupDocs.Parser: hướng dẫn toàn diện](./java-barcode-parsing-groupdocs-parser-guide/)

## Tài nguyên bổ sung

- [Tài liệu GroupDocs.Parser cho Java](https://docs.groupdocs.com/parser/java/)
- [Tham khảo API GroupDocs.Parser cho Java](https://reference.groupdocs.com/parser/java/)
- [Tải xuống GroupDocs.Parser cho Java](https://releases.groupdocs.com/parser/java/)
- [Diễn đàn GroupDocs.Parser](https://forum.groupdocs.com/c/parser)
- [Hỗ trợ miễn phí](https://forum.groupdocs.com/)
- [Giấy phép tạm thời](https://purchase.groupdocs.com/temporary-license/)

## Tham khảo

- [Kiểm tra hỗ trợ barcode Java với GroupDocs.Parser: hướng dẫn toàn diện](./java-barcode-support-check-groupdocs-parser/)
- [Trích xuất barcode PDF Java hiệu quả và xuất XML bằng GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Trích xuất barcode từ tài liệu bằng GroupDocs.Parser cho Java](./extract-barcodes-groupdocs-parser-java/)
- [Trích xuất barcode từ PDF bằng GroupDocs.Parser cho Java | hướng dẫn chi tiết](./extract-barcode-pdf-groupdocs-parser-java/)
- [Làm chủ phân tích barcode Java với GroupDocs.Parser: hướng dẫn toàn diện](./java-barcode-parsing-groupdocs-parser-guide/)
- [Tài liệu GroupDocs.Parser cho Java](https://docs.groupdocs.com/parser/java/)
- [Tham khảo API GroupDocs.Parser cho Java](https://reference.groupdocs.com/parser/java/)
- [Tải xuống GroupDocs.Parser cho Java](https://releases.groupdocs.com/parser/java/)
- [Diễn đàn GroupDocs.Parser](https://forum.groupdocs.com/c/parser)
- [Hỗ trợ miễn phí](https://forum.groupdocs.com/)
- [Giấy phép tạm thời](https://purchase.groupdocs.com/temporary-license/)

## Các hướng dẫn liên quan

- [Kiểm tra hỗ trợ Barcode Java với GroupDocs.Parser - Hướng dẫn toàn diện](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [Cách tải PDF từ URL với GroupDocs.Parser cho Java](/parser/java/document-loading/)
- [Trích xuất văn bản PDF Java với GroupDocs.Parser – Hướng dẫn đầy đủ](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)

---

**Last Updated:** 2026-12-11  
**Tested With:** GroupDocs.Parser for Java 23.12  
**Author:** GroupDocs  

## Các hướng dẫn liên quan

- [Kiểm tra hỗ trợ Barcode Java với GroupDocs.Parser - Hướng dẫn toàn diện](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [Cách tải PDF từ URL với GroupDocs.Parser cho Java](/parser/java/document-loading/)
- [Trích xuất văn bản PDF Java với GroupDocs.Parser – Hướng dẫn đầy đủ](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)