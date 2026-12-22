---
date: '2026-12-22'
description: GroupDocs.Parser kullanarak Java'da PDF'den QR kodlarını nasıl okuyacağınızı
  öğrenin ve barkod verilerini sonraki işlem için XML'e aktarın.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: GroupDocs.Parser ile Java'da PDF'den QR kodlarını nasıl okuyacağınızı
  öğrenin, ardından çözülen verileri XML'e aktararak ERP veya analiz sistemleriyle
  sorunsuz entegrasyon sağlayın. (158 karakter)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Java'da PDF'den QR kodlarını GroupDocs.Parser ile okuma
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
title: Java'da PDF'den QR kodlarını GroupDocs.Parser ile okuma
type: docs
url: /tr/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# PDF'den QR kodlarını Java ile GroupDocs.Parser kullanarak okuma

Modern iş akışlarında, **PDF'den QR kodlarını okuma** dosyaları manuel veri girişi darboğazını tam otomatik bir boru hattına dönüştürebilir. Gönderi manifestoları, perakende makbuzları veya ürün kataloglarıyla çalışıyor olun, QR bilgilerini hızlı ve güvenilir bir şekilde çekmek ERP, envanter veya analiz platformları gibi alt sistemler için gereklidir. Bu öğretici, **GroupDocs.Parser for Java** kullanarak PDF'lerdeki QR kodlarını (ve diğer barkodları) tespit etmeyi ve sonuçları alt hizmetlerinizin tüketebileceği temiz bir XML dosyasına dışa aktarmayı adım adım gösterir.

## Hızlı cevaplar
- **GroupDocs.Parser for Java ne yapar?** PDF dosyalarını okur ve barkodlar, tablolar ve metin gibi yapılandırılmış verileri çıkarır.  
- **PDF'den QR kodları nasıl okunur?** QR tipini içeren `BarcodeOptions` yapılandırın ve `parser.getBarcodes()` çağırın.  
- **Java'da QR kodları okuyabilir miyim?** Evet—seçeneklerde barkod tipini `"QR"` olarak ayarlayın.  
- **Lisans gerekli mi?** Test için deneme sürümü çalışır; üretim için ticari lisans gereklidir.  
- **Hangi Java sürümü gerekiyor?** Java 8 veya üzeri önerilir.

## “PDF'den QR okuma” PDF işleme bağlamında ne anlama geliyor?
PDF'den QR okuma, her sayfayı QR‑kodlu grafikler için taramak, gömülü veriyi çözmek ve bunu program dostu bir formatta döndürmek anlamına gelir. GroupDocs.Parser düşük seviyeli görüntü analizini soyutlayarak görüntü dönüşümü, ikilileştirme ve hata düzeltmeyi yönetir, böylece geliştiriciler piksel manipülasyonu yerine iş mantığına odaklanabilir.

## QR çıkarımı için neden GroupDocs.Parser kullanılmalı?
GroupDocs.Parser **30'dan fazla giriş formatını** destekler ve **500 MB**'a kadar PDF'leri tüm dosyayı belleğe yüklemeden işleyebilir, düşük çözünürlüklü taramalarda bile yüksek doğruluk sonuçları sunar. Hız için `QualityMode.Low`, en yüksek hassasiyet için `QualityMode.High` seçebilirsiniz ve aynı API PDF'ler, görüntüler ve Office belgeleri için çalışır, birden fazla kütüphane ihtiyacını ortadan kaldırır.

## Önkoşullar
- **GroupDocs.Parser for Java** (sürüm 25.5 veya sonrası).  
- Maven veya manuel JAR indirme.  
- Java 8+ geliştirme ortamı (IntelliJ IDEA, Eclipse veya herhangi bir editör).  

## GroupDocs.Parser for Java Kurulumu
### Maven Kullanarak
`pom.xml` dosyanıza GroupDocs deposunu ve bağımlılığı ekleyin:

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

### Doğrudan indirme
Alternatif olarak, en son JAR'ı [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/) adresinden indirin.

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

#### Lisans edinme adımları
- **Ücretsiz deneme:** Tam özellik setiyle 30‑günlük deneme.  
- **Geçici lisans:** Uzatılmış değerlendirme için geçici bir anahtar talep edin: [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Satın al:** Üretim dağıtımları için ticari lisans edinin.

### Temel başlatma ve kurulum
`Parser`, GroupDocs.Parser içinde bir belgeyi temsil eden ve metin, tablo ve barkod gibi içerikleri çıkarmak için yöntemler sağlayan çekirdek sınıftır.

Analiz etmek istediğiniz PDF'ye işaret eden bir `Parser` örneği oluşturun:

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

## Java PDF'lerinde QR kodlarını GroupDocs.Parser ile okuma
PDF'yi yükleyin, QR‑özel seçenekleri yapılandırın, çıkarma yöntemini çağırın ve ardından sonuçları XML'e dışa aktarın. Bu uçtan uca akış, QR verilerini sadece birkaç satır kodla herhangi bir alt Java servisine entegre etmenizi sağlar.

### Adım 1: barkod desteğini doğrula
Çıkarma işlemine başlamadan önce, belge formatının barkod taramayı desteklediğini doğrulayın:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*​Açıklama:* Bu koruma, desteklenmeyen dosya türlerinde çalışma zamanı hatalarını önler.

### Adım 2: barkod seçeneklerini yapılandır (Java'da QR kodlarını okuma)
`BarcodeOptions`, hangi barkod sembollerinin algılanacağını belirlemenizi, tarama kalite modunu ayarlamanızı ve algılama eşik değerleri gibi parametreleri ince ayar yapmanızı sağlayan bir yapılandırma nesnesidir; bu, hedef QR kodları için optimal performans sağlar.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Açıklama:* `QualityMode.Low` işleme hızını artırır; ekstra doğruluk gerekiyorsa `High`'a geçin. `"QR"` argümanı, motorun yalnızca QR‑tipi barkodları aramasını söyler.

### Adım 3: QR verisini çıkar
`parser.getBarcodes(options)`, sağlanan `BarcodeOptions` ile belgeyi tarar ve her biri çözülen QR değerini, sayfa numarasını ve barkodun sayfa içindeki tam koordinatlarını kapsayan `PageBarcodeArea` nesnelerinin bir koleksiyonunu döndürür; bu, kesin alt işleme olanağı sağlar.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Açıklama:* `parser.getBarcodes`, her biri çözülen QR değerini ve sayfadaki konumunu içeren `PageBarcodeArea` nesnelerinin yinelemeli bir koleksiyonunu döndürür.

## Çıkarılan veriyi XML'e Dışa Aktarma
### Adım 4: XML dışa aktarıcısını başlat
`XmlExporter`, barkod nesneleri koleksiyonunu iyi yapılandırılmış bir XML belgesine dönüştüren bir yardımcı sınıftır; her barkod için sayfa indeksi, konum ve çözülen değer gibi özniteliklerle öğeler otomatik olarak oluşturur ve ardından diğer sistemlere kaydedilebilir veya akışa gönderilebilir.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Açıklama:* `XmlExporter`, barkod nesnelerinin standart XML'e serileştirilmesini yönetir, ERP veya envanter sistemleriyle entegrasyon için hazır.

### Adım 5: XML dosyasını yaz
Çıkarılan QR bilgilerini diske kaydedin:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Açıklama:* Oluşan `data.xml`, QR kodu başına bir `<Barcode>` öğesi içerir; sayfa numarası, koordinatlar ve çözülen değer için özniteliklere sahiptir.

## Pratik uygulamalar
1. **Envanter yönetimi:** Gelen sevkiyat PDF'lerindeki QR etiketlerini okuyarak stok veritabanlarını otomatik doldurun.  
2. **Tedarik zinciri görünürlüğü:** Lojistik belgelerine gömülü QR tanımlayıcıları çıkararak paketleri gerçek zamanlı izleyin.  
3. **Perakende makbuzları:** Dijital makbuzlarda basılmış QR kodlarından promosyon veya garanti bilgilerini çekin.

## Performans değerlendirmeleri
- **Bellek yönetimi:** Çok büyük PDF'lerde, tüm dosyayı belleğe yüklemek yerine sayfaları akış şeklinde işleyin.  
- **QualityMode seçimi:** Toplu işleme için `Low` kullanın; düşük çözünürlüklü taramalarla çalışırken `High`'a geçin.  
- **Kütüphane güncellemeleri:** En son performans iyileştirmeleri ve hata düzeltmelerinden yararlanmak için GroupDocs.Parser'ı güncel tutun.

## Yaygın sorunlar ve çözüm yolları
| Semptom | Muhtemel neden | Çözüm |
|---------|----------------|-------|
| Barkod bulunamadı | Yanlış barkod tipi belirtildi | `"QR"` yerine uygun tipi değiştirin (ör. `"CODE_128"`). |
| Büyük PDF'lerde bellek dışı hata | Tüm belge bir kerede yüklendi | Sayfaları tek tek işleyin veya JVM yığın boyutunu artırın (`-Xmx2g`). |
| Boş XML dosyası | `exportBarcodes` çıkarma öncesi çağrıldı | Dışa aktarmadan önce `parser.getBarcodes(options)` verileri döndürdüğünden emin olun. |

## Sıkça sorulan sorular
**Q:** GroupDocs.Parser kullanarak görüntü dosyalarından barkod çıkarabilir miyim?  
**A:** Evet, kütüphane yaygın görüntü formatlarından (PNG, JPEG, TIFF) barkod çıkarımını destekler.

**Q:** Hangi barkod formatları tanınır?  
**A:** QR, Code 39, Code 128, DataMatrix, PDF417 ve daha fazlası. Tam liste için API belgelerine bakın.

**Q:** Şifre korumalı PDF'leri nasıl yönetmeliyim?  
**A:** Şifreyi `Parser` yapıcısına aktarın: `new Parser(filePath, "password")`.

**Q:** Deneme sürümü üretim testi için yeterli mi?  
**A:** Deneme sürümü tam işlevsellik sağlar ancak çıkarılan verilere bir filigran ekler. Üretim için ticari lisans edinin.

**Q:** PDF'im hem QR hem de lineer barkodlar içeriyorsa ne olur?  
**A:** Birden fazla `BarcodeOptions` örneği oluşturun veya tüm gerekli formatları tek geçişte taramak için tiplerin bir dizisini geçirin.

---

**Son Güncelleme:** 2026-12-22  
**Test Edilen:** GroupDocs.Parser 25.5  
**Yazar:** GroupDocs  

## Kaynaklar
- [GroupDocs.Parser Java belgeleri](https://docs.groupdocs.com/parser/java/)
- [API referansı](https://reference.groupdocs.com/parser/java)
- [GroupDocs.Parser'ı İndir](https://releases.groupdocs.com/parser/java/)
- [GitHub deposu](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Ücretsiz destek forumu](https://forum.groupdocs.com/c/parser)

## İlgili öğreticiler

- [PDF'den Barkod Çıkarma GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Java için GroupDocs.Parser ile URL'den PDF Yükleme](/parser/java/document-loading/)
- [Java'da GroupDocs.Parser ile PDF Form Verilerini Çıkarma](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)