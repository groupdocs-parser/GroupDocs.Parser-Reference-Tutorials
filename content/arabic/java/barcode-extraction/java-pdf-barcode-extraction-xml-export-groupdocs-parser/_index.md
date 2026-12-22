---
date: '2026-12-22'
description: تعلم كيفية قراءة رموز QR من PDF في Java باستخدام GroupDocs.Parser وتصدير
  بيانات الباركود إلى XML للمعالجة اللاحقة.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: تعلم كيفية قراءة رموز QR من PDF في Java باستخدام GroupDocs.Parser،
  ثم تصدير البيانات المفككة إلى XML لتكامل سلس مع أنظمة ERP أو التحليلات. (158 characters)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: قراءة رموز QR من PDF في Java باستخدام GroupDocs.Parser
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
title: كيفية قراءة رموز QR من PDF في Java باستخدام GroupDocs.Parser
type: docs
url: /ar/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# كيفية قراءة رموز QR من PDF في Java باستخدام GroupDocs.Parser

في سير عمل الأعمال الحديثة، **read QR codes from PDF** يمكن أن يحول عنق زجاجة إدخال البيانات اليدوي إلى خط أنابيب مؤتمت بالكامل. سواء كنت تتعامل مع قوائم الشحن، إيصالات التجزئة، أو كتالوجات المنتجات، فإن سحب معلومات QR بسرعة وبشكل موثوق أمر أساسي للأنظمة المت downstream مثل ERP، المخزون، أو منصات التحليل. يشرح هذا الدليل كيفية استخدام **GroupDocs.Parser for Java** لاكتشاف رموز QR (والرموز الشريطية الأخرى) داخل ملفات PDF وتصدير النتائج إلى ملف XML نظيف يمكن لخدماتك المت downstream استهلاكه.

## إجابات سريعة
- **ما الذي يفعله GroupDocs.Parser for Java؟** يقرأ ملفات PDF ويستخرج البيانات المهيكلة مثل الرموز الشريطية والجداول والنص.  
- **كيف يمكن قراءة رموز QR من PDF؟** قم بتكوين `BarcodeOptions` بنوع QR واستدعِ `parser.getBarcodes()`.  
- **هل يمكنني قراءة رموز QR في Java؟** نعم — اضبط نوع الرمز الشريطي إلى `"QR"` في الخيارات.  
- **هل أحتاج إلى ترخيص؟** الإصدار التجريبي يعمل للاختبار؛ يتطلب الترخيص التجاري للإنتاج.  
- **ما نسخة Java المطلوبة؟** يوصى باستخدام Java 8 أو أعلى.

## ما معنى “قراءة QR من PDF” في سياق معالجة PDF؟
قراءة QR من PDF تعني مسح كل صفحة للرسومات المشفرة بـ QR، فك تشفير البيانات المدمجة، وإرجاعها بصيغة صديقة للبرمجة. تقوم GroupDocs.Parser بتجريد التحليل منخفض المستوى للصور، مع معالجة تحويل الصور، التثبيت الثنائي، وتصحيح الأخطاء بحيث يمكن للمطورين التركيز على منطق الأعمال بدلاً من التعامل مع البكسل.

## لماذا نستخدم GroupDocs.Parser لاستخراج QR؟
تدعم GroupDocs.Parser **أكثر من 30 تنسيق إدخال** ويمكنها معالجة ملفات PDF تصل إلى **500 MB** دون تحميل الملف بالكامل إلى الذاكرة، مما يوفر نتائج عالية الدقة حتى على المسحات منخفضة الدقة. يمكنك اختيار `QualityMode.Low` للسرعة أو `QualityMode.High` للدقة القصوى، وتعمل نفس الـ API مع PDFs، الصور، ومستندات Office، مما يلغي الحاجة إلى مكتبات متعددة.

## المتطلبات المسبقة
- **GroupDocs.Parser for Java** (الإصدار 25.5 أو أحدث).  
- Maven أو تحميل JAR يدويًا.  
- بيئة تطوير Java 8+ (IntelliJ IDEA، Eclipse، أو أي محرر).  

## إعداد GroupDocs.Parser للـ Java
### استخدام Maven
أضف مستودع GroupDocs والاعتماد إلى ملف `pom.xml` الخاص بك:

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

### تحميل مباشر
بدلاً من ذلك، قم بتحميل أحدث JAR من [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### خطوات الحصول على الترخيص
- **إصدار تجريبي مجاني:** تجربة لمدة 30 يومًا مع مجموعة كاملة من الميزات.  
- **ترخيص مؤقت:** اطلب مفتاحًا مؤقتًا لتقييم ممتد عبر [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **شراء:** احصل على ترخيص تجاري للنشر في بيئات الإنتاج.

### التهيئة الأساسية والإعداد
`Parser` هو الفئة الأساسية في GroupDocs.Parser التي تمثل مستندًا وتوفر طرقًا لاستخراج المحتوى مثل النص، الجداول، والرموز الشريطية.

أنشئ مثيلًا من `Parser` يشير إلى ملف PDF الذي تريد تحليله:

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

## كيفية قراءة رموز QR في ملفات PDF باستخدام Java و GroupDocs.Parser
حمّل ملف PDF، قم بتكوين خيارات خاصة بـ QR، استدعِ طريقة الاستخراج، ثم صدّر النتائج إلى XML. يتيح لك هذا التدفق المتكامل دمج بيانات QR في أي خدمة Java downstream ببضع أسطر من الشيفرة فقط.

### الخطوة 1: التحقق من دعم الرموز الشريطية
قبل محاولة الاستخراج، تأكد من أن تنسيق المستند يدعم مسح الرموز الشريطية:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*شرح:* هذه الحراسة تمنع حدوث أخطاء وقت التشغيل على أنواع الملفات غير المدعومة.

### الخطوة 2: تكوين خيارات الرموز الشريطية (قراءة رموز QR في Java)
`BarcodeOptions` هو كائن تكوين يتيح لك تحديد أي رموز شريطية تريد اكتشافها، ضبط وضع جودة المسح، وضبط معلمات مثل عتبات الكشف لضمان الأداء المثالي لرموز QR المستهدفة.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*شرح:* `QualityMode.Low` يسرّع المعالجة؛ انتقل إلى `High` إذا كنت تحتاج إلى دقة إضافية. يحدد الوسيط `"QR"` للمحرك البحث عن رموز من نوع QR فقط.

### الخطوة 3: استخراج بيانات QR
`parser.getBarcodes(options)` يمسح المستند باستخدام `BarcodeOptions` المقدمة ويعيد مجموعة من كائنات `PageBarcodeArea`، كل منها يحتوي على قيمة QR المفكوكة، رقم الصفحة، والإحداثيات الدقيقة للرمز داخل الصفحة، مما يتيح معالجة دقيقة في المراحل اللاحقة.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*شرح:* `parser.getBarcodes` تُعيد مجموعة قابلة للتكرار من كائنات `PageBarcodeArea`، كل منها يحتوي على القيمة المفكوكة للـ QR وموقعها على الصفحة.

## تصدير البيانات المستخرجة إلى XML
### الخطوة 4: تهيئة مُصدّر XML
`XmlExporter` هو فئة مساعدة تحول مجموعة من كائنات الرموز الشريطية إلى مستند XML منظم جيدًا، وتُنشئ تلقائيًا عناصر لكل رمز مع سمات لفهرس الصفحة، الموقع، والقيمة المفكوكة، والتي يمكن حفظها أو بثها إلى أنظمة أخرى.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*شرح:* `XmlExporter` يتولى تسلسل كائنات الرموز الشريطية إلى XML قياسي، جاهز للتكامل مع أنظمة ERP أو المخزون.

### الخطوة 5: كتابة ملف XML
احفظ معلومات QR المستخرجة على القرص:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*شرح:* يحتوي الملف الناتج `data.xml` على عنصر `<Barcode>` لكل رمز QR، مع سمات لرقم الصفحة، الإحداثيات، والقيمة المفكوكة.

## التطبيقات العملية
1. **إدارة المخزون:** تعبئة قواعد بيانات المخزون تلقائيًا بقراءة علامات QR على ملفات PDF الخاصة بالشحن الوارد.  
2. **رؤية سلسلة التوريد:** تتبع الطرود في الوقت الحقيقي عبر استخراج معرفات QR المدمجة في مستندات اللوجستيات.  
3. **إيصالات التجزئة:** استخراج معلومات ترويجية أو ضمان من رموز QR المطبوعة على الإيصالات الرقمية.

## اعتبارات الأداء
- **إدارة الذاكرة:** بالنسبة لملفات PDF الكبيرة جدًا، عالج الصفحات بطريقة تدفقية بدلاً من تحميل الملف بالكامل في الذاكرة.  
- **اختيار QualityMode:** استخدم `Low` للمعالجة الضخمة؛ وانتقل إلى `High` عند التعامل مع مسحات منخفضة الدقة.  
- **تحديثات المكتبة:** حافظ على تحديث GroupDocs.Parser للاستفادة من أحدث تحسينات الأداء وإصلاحات الأخطاء.

## المشكلات الشائعة & استكشاف الأخطاء
| العَرَض | السبب المحتمل | الحل |
|---------|--------------|-----|
| لم يتم إرجاع أي رموز شريطية | تم تحديد نوع رمز شريطي غير صحيح | غيّر `"QR"` إلى النوع المناسب (مثال: `"CODE_128"`). |
| خطأ نفاد الذاكرة في ملفات PDF الكبيرة | تم تحميل المستند بالكامل مرة واحدة | عالج الصفحات بشكل فردي أو زد حجم الذاكرة المخصصة للـ JVM (`-Xmx2g`). |
| ملف XML فارغ | تم استدعاء `exportBarcodes` قبل الاستخراج | تأكد من أن `parser.getBarcodes(options)` تُعيد بيانات قبل التصدير. |

## الأسئلة المتكررة
**س: هل يمكنني استخراج الرموز الشريطية من ملفات الصور باستخدام GroupDocs.Parser؟**  
ج: نعم، تدعم المكتبة استخراج الرموز الشريطية من تنسيقات الصور الشائعة (PNG، JPEG، TIFF).

**س: ما هي صيغ الرموز الشريطية المدعومة؟**  
ج: QR، Code 39، Code 128، DataMatrix، PDF417، والعديد غيرها. راجع وثائق API للقائمة الكاملة.

**س: كيف أتعامل مع ملفات PDF المحمية بكلمة مرور؟**  
ج: مرّر كلمة المرور إلى مُنشئ `Parser`: `new Parser(filePath, "password")`.

**س: هل النسخة التجريبية كافية لاختبار الإنتاج؟**  
ج: النسخة التجريبية توفر جميع الوظائف لكن تضيف علامة مائية إلى البيانات المستخرجة. للإنتاج، احصل على ترخيص تجاري.

**س: ماذا لو كان ملف PDF يحتوي على رموز QR ورموز شريطية خطية؟**  
ج: أنشئ عدة مثيلات من `BarcodeOptions` أو مرّر مصفوفة من الأنواع للمسح عن جميع الصيغ المطلوبة في عملية واحدة.

---

**آخر تحديث:** 2026-12-22  
**تم الاختبار مع:** GroupDocs.Parser 25.5  
**المؤلف:** GroupDocs  

## الموارد
- [توثيق GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [مرجع API](https://reference.groupdocs.com/parser/java)
- [تحميل GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [مستودع GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [منتدى الدعم المجاني](https://forum.groupdocs.com/c/parser)

## دروس ذات صلة
- [استخراج رمز شريطي من PDF باستخدام GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [كيفية تحميل PDF من URL باستخدام GroupDocs.Parser للـ Java](/parser/java/document-loading/)
- [استخراج بيانات نموذج PDF باستخدام GroupDocs.Parser في Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)