---
date: '2026-12-22'
description: Pelajari cara membaca kode QR dari PDF di Java menggunakan GroupDocs.Parser
  dan mengekspor data barcode ke XML untuk pemrosesan lanjutan.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Pelajari cara membaca kode QR dari PDF di Java dengan GroupDocs.Parser,
  lalu mengekspor data yang terdekripsi ke XML untuk integrasi mulus dengan sistem
  ERP atau analitik. (158 characters)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Baca kode QR dari PDF di Java dengan GroupDocs.Parser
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
title: Cara membaca kode QR dari PDF di Java dengan GroupDocs.Parser
type: docs
url: /id/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Cara membaca kode QR dari PDF di Java dengan GroupDocs.Parser

Dalam alur kerja bisnis modern, **membaca kode QR dari PDF** dapat mengubah bottleneck entri data manual menjadi pipeline yang sepenuhnya otomatis. Baik Anda menangani manifest pengiriman, struk ritel, atau katalog produk, menarik informasi QR dengan cepat dan dapat diandalkan sangat penting untuk sistem hilir seperti ERP, inventaris, atau platform analitik. Tutorial ini memandu Anda menggunakan **GroupDocs.Parser untuk Java** untuk mendeteksi kode QR (dan barcode lainnya) di dalam PDF dan mengekspor hasilnya ke file XML bersih yang dapat dikonsumsi layanan hilir Anda.

## Jawaban Cepat
- **Apa yang dilakukan GroupDocs.Parser untuk Java?** Membaca file PDF dan mengekstrak data terstruktur seperti barcode, tabel, dan teks.  
- **Bagaimana cara membaca kode QR dari PDF?** Konfigurasikan `BarcodeOptions` dengan tipe QR dan panggil `parser.getBarcodes()`.  
- **Apakah saya dapat membaca kode QR di Java?** Ya—atur tipe barcode menjadi `"QR"` dalam opsi.  
- **Apakah saya memerlukan lisensi?** Versi percobaan dapat digunakan untuk pengujian; lisensi komersial diperlukan untuk produksi.  
- **Versi Java apa yang diperlukan?** Java 8 atau lebih tinggi disarankan.

## Apa itu “membaca QR dari PDF” dalam konteks pemrosesan PDF?
Membaca QR dari PDF berarti memindai setiap halaman untuk grafik yang berisi QR, mendekode data yang tertanam, dan mengembalikannya dalam format yang ramah program. GroupDocs.Parser mengabstraksi analisis gambar tingkat rendah, menangani konversi gambar, binarisasi, dan koreksi kesalahan sehingga pengembang dapat fokus pada logika bisnis daripada manipulasi piksel.

## Mengapa menggunakan GroupDocs.Parser untuk ekstraksi QR?
GroupDocs.Parser mendukung **lebih dari 30 format input** dan dapat memproses PDF hingga **500 MB** tanpa memuat seluruh file ke memori, memberikan hasil akurasi tinggi bahkan pada pemindaian beresolusi rendah. Anda dapat memilih `QualityMode.Low` untuk kecepatan atau `QualityMode.High` untuk presisi maksimum, dan API yang sama bekerja untuk PDF, gambar, dan dokumen Office, menghilangkan kebutuhan akan banyak pustaka.

## Prasyarat
- **GroupDocs.Parser untuk Java** (versi 25.5 atau lebih baru).  
- Maven atau unduhan JAR manual.  
- Lingkungan pengembangan Java 8+ (IntelliJ IDEA, Eclipse, atau editor apa pun).  

## Menyiapkan GroupDocs.Parser untuk Java
### Menggunakan Maven
Tambahkan repositori GroupDocs dan dependensi ke `pom.xml` Anda:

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

### Unduhan Langsung
Sebagai alternatif, unduh JAR terbaru dari [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### Langkah-langkah memperoleh lisensi
- **Uji coba gratis:** uji coba 30 hari dengan semua fitur.  
- **Lisensi sementara:** Minta kunci sementara untuk evaluasi lebih lama melalui [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Pembelian:** Dapatkan lisensi komersial untuk penerapan produksi.

### Inisialisasi dan pengaturan dasar
`Parser` adalah kelas inti dalam GroupDocs.Parser yang mewakili dokumen dan menyediakan metode untuk mengekstrak konten seperti teks, tabel, dan barcode.

Buat instance `Parser` yang menunjuk ke PDF yang ingin Anda analisis:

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

## Cara membaca kode QR dalam PDF Java menggunakan GroupDocs.Parser
Muat PDF, konfigurasikan opsi khusus QR, panggil metode ekstraksi, lalu ekspor hasilnya ke XML. Alur end‑to‑end ini memungkinkan Anda mengintegrasikan data QR ke layanan Java downstream mana pun dengan hanya beberapa baris kode.

### Langkah 1: verifikasi dukungan barcode
Sebelum mencoba ekstraksi, pastikan format dokumen mendukung pemindaian barcode:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Penjelasan:* Penjagaan ini mencegah kesalahan runtime pada tipe file yang tidak didukung.

### Langkah 2: konfigurasikan opsi barcode (membaca kode QR Java)
`BarcodeOptions` adalah objek konfigurasi yang memungkinkan Anda menentukan simbol barcode yang akan dideteksi, mengatur mode kualitas pemindaian, dan menyesuaikan parameter seperti ambang deteksi, memastikan kinerja optimal untuk QR target.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Penjelasan:* `QualityMode.Low` mempercepat pemrosesan; beralih ke `High` jika Anda memerlukan akurasi ekstra. Argumen `"QR"` memberi tahu mesin untuk mencari barcode tipe QR saja.

### Langkah 3: ekstrak data QR
`parser.getBarcodes(options)` memindai dokumen menggunakan `BarcodeOptions` yang diberikan dan mengembalikan koleksi objek `PageBarcodeArea`, masing‑masing berisi nilai QR yang terdekripsi, nomor halaman, dan koordinat tepat barcode dalam halaman, memungkinkan penanganan hilir yang presisi.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Penjelasan:* `parser.getBarcodes` mengembalikan koleksi yang dapat diiterasi dari objek `PageBarcodeArea`, masing‑masing berisi nilai QR yang terdekripsi dan lokasinya pada halaman.

## Mengekspor data yang diekstrak ke XML
### Langkah 4: inisialisasi pengekspor XML
`XmlExporter` adalah kelas utilitas yang mengubah koleksi objek barcode menjadi dokumen XML terstruktur dengan baik, secara otomatis menghasilkan elemen untuk setiap barcode dengan atribut indeks halaman, posisi, dan nilai terdekripsi, yang kemudian dapat disimpan atau dialirkan ke sistem lain.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Penjelasan:* `XmlExporter` menangani serialisasi objek barcode ke XML standar, siap untuk integrasi dengan sistem ERP atau inventaris.

### Langkah 5: menulis file XML
Simpan informasi QR yang diekstrak ke disk:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Penjelasan:* `data.xml` yang dihasilkan berisi satu elemen `<Barcode>` per kode QR, dengan atribut nomor halaman, koordinat, dan nilai terdekripsi.

## Aplikasi praktis
1. **Manajemen inventaris:** Mengisi otomatis basis data stok dengan membaca tag QR pada PDF pengiriman yang masuk.  
2. **Visibilitas rantai pasokan:** Melacak paket secara real time dengan mengekstrak pengidentifikasi QR yang tertanam dalam dokumen logistik.  
3. **Struk ritel:** Mengambil informasi promosi atau garansi dari kode QR yang dicetak pada struk digital.

## Pertimbangan kinerja
- **Manajemen memori:** Untuk PDF sangat besar, proses halaman secara streaming alih-alih memuat seluruh file ke memori.  
- **Pemilihan QualityMode:** Gunakan `Low` untuk pemrosesan massal; beralih ke `High` saat menangani pemindaian beresolusi rendah.  
- **Pembaruan pustaka:** Pastikan GroupDocs.Parser selalu terbaru untuk mendapatkan perbaikan kinerja dan perbaikan bug terbaru.

## Masalah umum & pemecahan masalah
| Gejala | Penyebab kemungkinan | Perbaikan |
|--------|----------------------|-----------|
| Tidak ada barcode yang dikembalikan | Tipe barcode yang salah ditentukan | Ubah `"QR"` ke tipe yang sesuai (misalnya, `"CODE_128"`). |
| Kesalahan out‑of‑memory pada PDF besar | Seluruh dokumen dimuat sekaligus | Proses halaman secara individual atau tingkatkan ukuran heap JVM (`-Xmx2g`). |
| File XML kosong | `exportBarcodes` dipanggil sebelum ekstraksi | Pastikan `parser.getBarcodes(options)` mengembalikan data sebelum mengekspor. |

## Pertanyaan yang sering diajukan
**T: Bisakah saya mengekstrak barcode dari file gambar menggunakan GroupDocs.Parser?**  
J: Ya, pustaka mendukung ekstraksi barcode dari format gambar umum (PNG, JPEG, TIFF).

**T: Format barcode apa yang dikenali?**  
J: QR, Code 39, Code 128, DataMatrix, PDF417, dan banyak lagi. Lihat dokumentasi API untuk daftar lengkap.

**T: Bagaimana cara menangani PDF yang dilindungi kata sandi?**  
J: Berikan kata sandi ke konstruktor `Parser`: `new Parser(filePath, "password")`.

**T: Apakah versi percobaan cukup untuk pengujian produksi?**  
J: Versi percobaan menyediakan semua fungsi tetapi menambahkan watermark pada data yang diekstrak. Untuk produksi, dapatkan lisensi komersial.

**T: Bagaimana jika PDF saya berisi QR dan barcode linier?**  
J: Buat beberapa instance `BarcodeOptions` atau berikan array tipe untuk memindai semua format yang diperlukan dalam satu kali proses.

**Last Updated:** 2026-12-22  
**Tested with:** GroupDocs.Parser 25.5  
**Author:** GroupDocs  

## Sumber Daya
- [Dokumentasi GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [Referensi API](https://reference.groupdocs.com/parser/java)
- [Unduh GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [Repositori GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Forum dukungan gratis](https://forum.groupdocs.com/c/parser)

## Tutorial terkait

- [Ekstrak Barcode PDF GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Cara Memuat PDF dari URL dengan GroupDocs.Parser untuk Java](/parser/java/document-loading/)
- [Ekstrak Data Form PDF dengan GroupDocs.Parser di Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)