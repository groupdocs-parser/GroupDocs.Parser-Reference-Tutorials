---
date: '2026-12-22'
description: เรียนรู้วิธีอ่าน QR codes จาก PDF ใน Java โดยใช้ GroupDocs.Parser และส่งออกข้อมูลบาร์โค้ดเป็น
  XML เพื่อการประมวลผลต่อเนื่อง
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: เรียนรู้วิธีอ่าน QR codes จาก PDF ใน Java ด้วย GroupDocs.Parser แล้วส่งออกข้อมูลที่ถอดรหัสเป็น
  XML เพื่อการบูรณาการที่ราบรื่นกับระบบ ERP หรือระบบวิเคราะห์ข้อมูล (158 characters)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: อ่าน QR codes จาก PDF ใน Java ด้วย GroupDocs.Parser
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
title: วิธีอ่าน QR codes จาก PDF ใน Java ด้วย GroupDocs.Parser
type: docs
url: /th/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# วิธีอ่าน QR codes จาก PDF ด้วย Java และ GroupDocs.Parser

ในกระบวนการทำงานของธุรกิจสมัยใหม่, **read QR codes from PDF** สามารถเปลี่ยนคอขวดของการป้อนข้อมูลด้วยมือให้เป็นสายการทำงานอัตโนมัติเต็มรูปแบบ ไม่ว่าคุณจะจัดการกับรายการจัดส่ง, ใบเสร็จรับเงินของร้านค้า, หรือแคตาล็อกสินค้า การดึงข้อมูล QR อย่างรวดเร็วและเชื่อถือได้เป็นสิ่งสำคัญสำหรับระบบ downstream เช่น ERP, ระบบสินค้าคงคลัง, หรือแพลตฟอร์มวิเคราะห์ บทเรียนนี้จะพาคุณผ่านการใช้ **GroupDocs.Parser for Java** เพื่อค้นหา QR code (และบาร์โค้ดอื่น) ภายใน PDF และส่งออกผลลัพธ์เป็นไฟล์ XML ที่สะอาดซึ่งบริการ downstream ของคุณสามารถนำไปใช้ได้

## คำตอบด่วน
- **GroupDocs.Parser for Java ทำอะไร?** มันอ่านไฟล์ PDF และสกัดข้อมูลเชิงโครงสร้าง เช่น บาร์โค้ด, ตาราง, และข้อความ.  
- **วิธีอ่าน QR codes จาก PDF?** กำหนดค่า `BarcodeOptions` ด้วยประเภท QR แล้วเรียก `parser.getBarcodes()`.  
- **ฉันสามารถอ่าน QR codes ด้วย Java ได้หรือไม่?** ได้—ตั้งค่าชนิดบาร์โค้ดเป็น `"QR"` ในตัวเลือก.  
- **ฉันต้องการไลเซนส์หรือไม่?** รุ่นทดลองใช้งานได้สำหรับการทดสอบ; จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานจริง.  
- **ต้องการเวอร์ชัน Java ไหน?** Java 8 หรือสูงกว่าแนะนำ.

## “read QR from PDF” คืออะไรในบริบทของการประมวลผล PDF
การอ่าน QR จาก PDF หมายถึงการสแกนแต่ละหน้าเพื่อค้นหา graphics ที่เข้ารหัสด้วย QR, ถอดรหัสข้อมูลที่ฝังอยู่, และส่งคืนในรูปแบบที่เป็นมิตรต่อโปรแกรม GroupDocs.Parser แยกการวิเคราะห์ภาพระดับต่ำออก, จัดการการแปลงภาพ, การทำให้เป็นสีขาวดำ, และการแก้ไขข้อผิดพลาด เพื่อให้ผู้พัฒนาสามารถมุ่งเน้นที่ตรรกะธุรกิจแทนการจัดการพิกเซล

## ทำไมต้องใช้ GroupDocs.Parser สำหรับการสกัด QR
GroupDocs.Parser รองรับ **มากกว่า 30 รูปแบบอินพุต** และสามารถประมวลผล PDF ขนาดสูงสุด **500 MB** โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ, ให้ผลลัพธ์ที่แม่นยำสูงแม้กับการสแกนความละเอียดต่ำ คุณสามารถเลือก `QualityMode.Low` เพื่อความเร็วหรือ `QualityMode.High` เพื่อความแม่นยำสูงสุด, และ API เดียวกันทำงานกับ PDF, ภาพ, และเอกสาร Office, ทำให้ไม่ต้องใช้หลายไลบรารี

## ข้อกำหนดเบื้องต้น
- **GroupDocs.Parser for Java** (เวอร์ชัน 25.5 หรือใหม่กว่า).  
- Maven หรือดาวน์โหลด JAR ด้วยตนเอง.  
- สภาพแวดล้อมการพัฒนา Java 8+ (IntelliJ IDEA, Eclipse, หรือ editor ใดก็ได้).  

## การตั้งค่า GroupDocs.Parser สำหรับ Java
### การใช้ Maven
เพิ่มรีโพซิทอรีของ GroupDocs และ dependency ลงใน `pom.xml` ของคุณ:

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

### ดาวน์โหลดโดยตรง
หรือดาวน์โหลด JAR ล่าสุดจาก [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### ขั้นตอนการรับไลเซนส์
- **Free trial:** ทดลองใช้งาน 30 วันพร้อมคุณสมบัติเต็มชุด.  
- **Temporary license:** ขอคีย์ชั่วคราวสำหรับการประเมินระยะยาวผ่าน [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Purchase:** ซื้อไลเซนส์เชิงพาณิชย์สำหรับการใช้งานในสภาพแวดล้อมการผลิต.

### การเริ่มต้นและตั้งค่าเบื้องต้น
`Parser` เป็นคลาสหลักใน GroupDocs.Parser ที่แทนเอกสารและให้เมธอดสำหรับสกัดเนื้อหาเช่น ข้อความ, ตาราง, และบาร์โค้ด.

สร้างอินสแตนซ์ `Parser` ที่ชี้ไปยัง PDF ที่คุณต้องการวิเคราะห์:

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

## วิธีอ่าน QR codes ใน PDF ของ Java ด้วย GroupDocs.Parser
โหลด PDF, กำหนดค่าตัวเลือกเฉพาะ QR, เรียกเมธอดสกัด, แล้วส่งออกผลลัพธ์เป็น XML. กระบวนการแบบครบวงจรนี้ทำให้คุณสามารถผสานข้อมูล QR เข้ากับบริการ Java ใด ๆ downstream ได้ด้วยเพียงไม่กี่บรรทัดของโค้ด.

### ขั้นตอนที่ 1: ตรวจสอบการสนับสนุนบาร์โค้ด
ก่อนทำการสกัด, ยืนยันว่ารูปแบบเอกสารสนับสนุนการสแกนบาร์โค้ด:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Explanation:* ตัวตรวจสอบนี้ป้องกันข้อผิดพลาดขณะรันบนไฟล์ประเภทที่ไม่รองรับ.

### ขั้นตอนที่ 2: กำหนดค่า barcode options (read QR codes Java)
`BarcodeOptions` เป็นอ็อบเจ็กต์การกำหนดค่าที่ให้คุณระบุ symbology ของบาร์โค้ดที่ต้องการตรวจจับ, ตั้งโหมดคุณภาพการสแกน, และปรับพารามิเตอร์เช่นเกณฑ์การตรวจจับ, เพื่อให้ได้ประสิทธิภาพที่ดีที่สุดสำหรับ QR code ที่ต้องการ.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Explanation:* `QualityMode.Low` เร่งความเร็วการประมวลผล; เปลี่ยนเป็น `High` หากต้องการความแม่นยำเพิ่มขึ้น. อาร์กิวเมนต์ `"QR"` บอกให้เอนจินมองหาเฉพาะบาร์โค้ดประเภท QR.

### ขั้นตอนที่ 3: สกัดข้อมูล QR
`parser.getBarcodes(options)` สแกนเอกสารโดยใช้ `BarcodeOptions` ที่ให้และคืนคอลเลกชันของอ็อบเจ็กต์ `PageBarcodeArea`, แต่ละอ็อบเจ็กต์บรรจุค่าที่ถอดรหัสจาก QR, หมายเลขหน้า, และพิกัดที่แม่นยำของบาร์โค้ดภายในหน้า, ทำให้สามารถจัดการ downstream อย่างแม่นยำ.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Explanation:* `parser.getBarcodes` คืนคอลเลกชันที่สามารถวนได้ของอ็อบเจ็กต์ `PageBarcodeArea`, แต่ละอ็อบเจ็กต์มีค่าที่ถอดรหัสจาก QR และตำแหน่งบนหน้า.

## การส่งออกข้อมูลที่สกัดเป็น XML
### ขั้นตอนที่ 4: เริ่มต้น XML exporter
`XmlExporter` เป็นคลาสยูทิลิตี้ที่แปลงคอลเลกชันของอ็อบเจ็กต์บาร์โค้ดเป็นเอกสาร XML ที่มีโครงสร้างดี, สร้างองค์ประกอบสำหรับแต่ละบาร์โค้ดโดยอัตโนมัติพร้อมแอตทริบิวต์สำหรับดัชนีหน้า, ตำแหน่ง, และค่าที่ถอดรหัส, ซึ่งสามารถบันทึกหรือสตรีมไปยังระบบอื่นได้.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Explanation:* `XmlExporter` จัดการการแปลงอ็อบเจ็กต์บาร์โค้ดเป็น XML มาตรฐาน, พร้อมใช้สำหรับการผสานกับระบบ ERP หรือระบบสินค้าคงคลัง.

### ขั้นตอนที่ 5: เขียนไฟล์ XML
บันทึกข้อมูล QR ที่สกัดลงดิสก์:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Explanation:* `data.xml` ที่ได้จะมีองค์ประกอบ `<Barcode>` หนึ่งรายการต่อ QR code, พร้อมแอตทริบิวต์สำหรับหมายเลขหน้า, พิกัด, และค่าที่ถอดรหัส.

## การประยุกต์ใช้ในทางปฏิบัติ
1. **Inventory management:** เติมฐานข้อมูลสต็อกอัตโนมัติโดยอ่าน QR tag บน PDF การจัดส่งที่เข้ามา.  
2. **Supply‑chain visibility:** ติดตามพัสดุแบบเรียลไทม์โดยสกัด QR identifier ที่ฝังอยู่ในเอกสารโลจิสติกส์.  
3. **Retail receipts:** ดึงข้อมูลโปรโมชั่นหรือการรับประกันจาก QR code ที่พิมพ์บนใบเสร็จดิจิทัล.

## ข้อควรพิจารณาด้านประสิทธิภาพ
- **Memory management:** สำหรับ PDF ขนาดใหญ่มาก, ประมวลผลหน้าแบบสตรีมแทนการโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ.  
- **QualityMode selection:** ใช้ `Low` สำหรับการประมวลผลเป็นจำนวนมาก; เปลี่ยนเป็น `High` เมื่อจัดการกับการสแกนความละเอียดต่ำ.  
- **Library updates:** รักษา GroupDocs.Parser ให้เป็นเวอร์ชันล่าสุดเพื่อรับประโยชน์จากการปรับปรุงประสิทธิภาพและการแก้ไขบั๊กล่าสุด.

## ปัญหาที่พบบ่อยและการแก้ไข
| อาการ | สาเหตุที่เป็นไปได้ | วิธีแก้ |
|---------|--------------|-----|
| ไม่มีบาร์โค้ดที่ส่งคืน | ระบุประเภทบาร์โค้ดผิด | เปลี่ยน `"QR"` เป็นประเภทที่เหมาะสม (เช่น `"CODE_128"`). |
| ข้อผิดพลาด Out‑of‑memory บน PDF ขนาดใหญ่ | โหลดเอกสารทั้งหมดพร้อมกัน | ประมวลผลแต่ละหน้าแยกกันหรือเพิ่มขนาด heap ของ JVM (`-Xmx2g`). |
| ไฟล์ XML ว่าง | `exportBarcodes` ถูกเรียกก่อนการสกัด | ตรวจสอบให้แน่ใจว่า `parser.getBarcodes(options)` คืนข้อมูลก่อนการส่งออก. |

## คำถามที่พบบ่อย
**Q: ฉันสามารถสกัดบาร์โค้ดจากไฟล์รูปภาพโดยใช้ GroupDocs.Parser ได้หรือไม่?**  
A: ใช่, ไลบรารีรองรับการสกัดบาร์โค้ดจากรูปแบบภาพทั่วไป (PNG, JPEG, TIFF).

**Q: รูปแบบบาร์โค้ดที่รองรับมีอะไรบ้าง?**  
A: QR, Code 39, Code 128, DataMatrix, PDF417, และอื่น ๆ อีกมาก. ดูเอกสาร API สำหรับรายการเต็ม.

**Q: ฉันควรจัดการกับ PDF ที่มีการป้องกันด้วยรหัสผ่านอย่างไร?**  
A: ส่งรหัสผ่านไปยังคอนสตรัคเตอร์ของ `Parser`: `new Parser(filePath, "password")`.

**Q: รุ่นทดลองเพียงพอสำหรับการทดสอบการผลิตหรือไม่?**  
A: รุ่นทดลองให้ฟังก์ชันเต็มแต่เพิ่มลายน้ำให้กับข้อมูลที่สกัด. สำหรับการผลิต, ควรซื้อไลเซนส์เชิงพาณิชย์.

**Q: ถ้า PDF ของฉันมีทั้ง QR และบาร์โค้ดเชิงเส้นจะทำอย่างไร?**  
A: สร้างหลายอินสแตนซ์ของ `BarcodeOptions` หรือส่งอาร์เรย์ของประเภทเพื่อสแกนทุกรูปแบบที่ต้องการในหนึ่งรอบ.

---

**อัปเดตล่าสุด:** 2026-12-22  
**ทดสอบด้วย:** GroupDocs.Parser 25.5  
**ผู้เขียน:** GroupDocs  

## แหล่งข้อมูล
- [เอกสาร GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [อ้างอิง API](https://reference.groupdocs.com/parser/java)
- [ดาวน์โหลด GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [ที่เก็บ GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [ฟอรั่มสนับสนุนฟรี](https://forum.groupdocs.com/c/parser)

## บทแนะนำที่เกี่ยวข้อง
- [สกัดบาร์โค้ด PDF GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [วิธีโหลด PDF จาก URL ด้วย GroupDocs.Parser for Java](/parser/java/document-loading/)
- [สกัดข้อมูลฟอร์ม PDF ด้วย GroupDocs.Parser ใน Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)