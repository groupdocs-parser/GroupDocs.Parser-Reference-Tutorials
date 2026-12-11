---
date: 2026-12-11
description: Cara membaca QR code dari halaman PDF menggunakan GroupDocs.Parser. Pelajari
  ekstraksi barcode Java, format yang didukung, dan praktik terbaik.
images:
- /java/barcode-extraction/og-image.png
keywords:
- how to read qr code
- read barcode pdf java
- GroupDocs.Parser barcode extraction
- Java PDF barcode reader
lastmod: 2026-12-11
og_description: Cara membaca QR code dari halaman PDF menggunakan GroupDocs.Parser.
  Temukan ekstraksi barcode Java, format yang didukung, dan tips kinerja.
og_image_alt: Guide showing how to read QR code from a PDF page using GroupDocs.Parser
og_title: Cara membaca QR code dari halaman PDF dengan GroupDocs.Parser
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
title: Cara membaca QR code dari halaman PDF dengan GroupDocs.Parser
type: docs
url: /id/java/barcode-extraction/
weight: 10
---

# Cara membaca kode QR dari halaman PDF dengan GroupDocs.Parser

Dalam panduan komprehensif ini Anda akan belajar **cara membaca kode QR** dari satu halaman PDF menggunakan Java dan GroupDocs.Parser. Tutorial ini memandu Anda melalui penyiapan pustaka, menargetkan halaman atau wilayah tertentu, dan mengekstrak nilai yang terdekripsi hanya dalam beberapa baris kode. Anda juga akan mendapatkan tips penyetelan kinerja, pemecahan masalah umum, dan contoh penggunaan dunia nyata sehingga Anda dapat mengintegrasikan pembacaan barcode ke dalam alur kerja berbasis Java apa pun dengan percaya diri.

## Jawaban Cepat
- **Apa arti “read QR code java”?** Itu berarti menggunakan Java (melalui GroupDocs.Parser) untuk menemukan dan mendekode kode QR yang tertanam dalam file PDF.  
- **Apakah saya memerlukan lisensi?** Lisensi sementara dapat digunakan untuk evaluasi; lisensi penuh diperlukan untuk produksi.  
- **Format barcode apa yang didukung?** Lebih dari 30 format 1D dan 2D umum, termasuk QR, Code‑128, DataMatrix, dan UPC.  
- **Bisakah saya mengekstrak barcode dari halaman tertentu?** Ya—GroupDocs.Parser memungkinkan Anda menargetkan halaman individu atau wilayah persegi panjang.  
- **Apakah perpustakaan ini kompatibel dengan Java 8+?** Tentu saja, ia bekerja dengan Java 8 dan runtime yang lebih baru.  
- **Seberapa cepat ekstraksi pada PDF besar?** Membatasi pencarian ke satu halaman dan area yang ditentukan dapat mengurangi waktu pemrosesan hingga 70 % dibandingkan memindai seluruh dokumen.

## Apa itu read QR code java?
`Read QR code java` adalah proses pemindaian PDF secara programatis dengan kode Java, mendeteksi simbol QR‑code, dan mendekode data yang terkandung di dalamnya. GroupDocs.Parser mengabstraksi penanganan gambar tingkat rendah, sehingga Anda dapat fokus pada logika bisnis daripada kerumitan OCR.

## Mengapa menggunakan GroupDocs.Parser untuk ekstraksi barcode?
GroupDocs.Parser mendukung **lebih dari 50 format input dan output** dan dapat memproses PDF beratus‑ratus halaman tanpa memuat seluruh file ke memori. Mesin pure‑Java‑nya menghilangkan kebutuhan akan dependensi native, dan penyaringan area halaman bawaan mengurangi penggunaan CPU hingga 2× pada dokumen besar. Manfaat terukur ini menjadikannya pilihan yang andal untuk aplikasi Java kelas perusahaan.

## Prasyarat
- Java Development Kit (JDK) 8 atau lebih baru.  
- Maven atau Gradle untuk manajemen dependensi.  
- Lisensi GroupDocs.Parser untuk Java yang valid (lisensi sementara dapat digunakan untuk evaluasi).

## Membaca kode QR dari halaman PDF tertentu
Muat PDF dengan instance `Parser`, konfigurasikan `BarcodeOptions` untuk menunjuk ke halaman yang diinginkan (dan opsional area persegi panjang `PageArea`), kemudian panggil `extractBarcodes`. Metode ini mengembalikan koleksi objek barcode yang mencakup nilai QR‑code yang terdekripsi, tipe, dan lokasi—memungkinkan Anda memproses atau menyimpan data hanya dalam beberapa baris kode Java.

### Langkah 1: tambahkan GroupDocs.Parser ke proyek Anda
**Pustaka `Parser` menyediakan API inti untuk membaca PDF dan mengekstrak barcode.** Tambahkan dependensi Maven (atau potongan Gradle yang setara) ke `pom.xml` Anda sehingga kelas-kelas tersedia di classpath.

### Langkah 2: muat dokumen PDF
**Kelas `Parser` mewakili satu file PDF dalam memori.** Buat sebuah instance, berikan jalur file dan, jika diperlukan, kata sandi melalui `LoadOptions`. Langkah ini menyiapkan dokumen untuk semua operasi selanjutnya.

### Langkah 3: konfigurasikan `BarcodeOptions`
**`BarcodeOptions` menentukan apa dan di mana harus dipindai.** Atur properti `pageNumber` ke halaman tepat yang ingin Anda analisis. Jika Anda tahu barcode muncul di wilayah tertentu, juga atur persegi panjang `pageArea` (x, y, lebar, tinggi) untuk membatasi area pencarian dan meningkatkan kinerja.

### Langkah 4: jalankan ekstraksi
Metode `extractBarcodes` memindai halaman yang dikonfigurasi dan mengembalikan koleksi barcode yang terdeteksi. Panggil `extractBarcodes(barcodeOptions)`. Metode ini memproses halaman yang dipilih, merasternya secara internal, dan mengembalikan `List<Barcode>` di mana setiap entri berisi:
- `value` – string yang terdekripsi,
- `type` – simbol barcode (mis., QR, CODE_128),
- `rectangle` – koordinat lokasi pada halaman.

### Langkah 5: proses hasil
Iterasi daftar yang dikembalikan, catat nilai setiap barcode, atau serialisasikan koleksi ke JSON/XML untuk sistem hilir. Karena API mengembalikan objek Java biasa, Anda dapat menggunakan pustaka JSON apa pun seperti Jackson atau Gson tanpa langkah konversi tambahan.

> **Pro tip:** Saat mengekstrak QR code dari banyak PDF besar, gunakan kembali satu instance `Parser` untuk semua file dan proses halaman dengan aliran paralel. Ini mengurangi overhead pembuatan objek dan dapat meningkatkan throughput hingga 2× pada server multi‑core.

## Bagaimana GroupDocs.Parser mendeteksi QR code?
GroupDocs.Parser meraster setiap halaman PDF menjadi bitmap, kemudian menjalankan mesin pengenalan barcode berperforma tinggi yang mengevaluasi lebih dari 30 simbol secara paralel. Mesin ini menerapkan threshold adaptif dan deteksi tepi untuk memaksimalkan akurasi deteksi bahkan pada pemindaian beresolusi rendah. Ia juga mendukung pemrosesan multi‑thread, yang dapat lebih meningkatkan kinerja pada sistem multi‑core.

## Format apa yang didukung untuk ekstraksi?
GroupDocs.Parser mendukung **lebih dari 30 tipe barcode 1D dan 2D**, termasuk QR, DataMatrix, PDF417, Code‑128, EAN‑13, UPC‑A, dan Aztec. Perpustakaan secara otomatis beralih ke algoritma dekripsi optimal untuk setiap format, memberikan tingkat deteksi di atas 98 % pada pemindaian kualitas standar. Selain itu, API dapat mengembalikan skor kepercayaan untuk setiap deteksi, membantu Anda menyaring pembacaan berkualitas rendah.

## Masalah umum dan solusi
- **Tidak ada barcode terdeteksi:** Verifikasi PDF tidak terenkripsi; jika terenkripsi, berikan kata sandi di `LoadOptions`.  
- **Deteksi format tidak tepat:** Secara eksplisit atur `BarcodeOptions.setBarcodeTypes(Arrays.asList(BarcodeType.QR))` untuk memfokuskan mesin pada QR code saja.  
- **Kendala kinerja pada PDF besar:** Batasi ekstraksi ke `pageNumber` yang diperlukan dan, bila memungkinkan, definisikan `pageArea`. Ini menghindari pemuatan seluruh dokumen ke memori dan dapat mengurangi waktu pemrosesan dari menit menjadi detik.  
- **Memindai dokumen yang dipindai:** GroupDocs.Parser secara otomatis meraster halaman yang dipindai, sehingga tidak diperlukan langkah konversi tambahan.

## Pertanyaan yang sering diajukan

**Q: Bisakah saya mengekstrak barcode dari PDF yang dilindungi kata sandi?**  
A: Ya. Berikan kata sandi ke konstruktor `Parser` atau objek `LoadOptions` sebelum mengekstrak.

**Q: Tipe barcode apa yang tidak didukung?**  
A: Sebagian besar barcode 1D/2D standar didukung; format proprietari yang sangat jarang mungkin memerlukan penanganan khusus.

**Q: Apakah saya perlu mengonversi PDF ke gambar terlebih dahulu?**  
A: Tidak. GroupDocs.Parser membaca PDF secara langsung dan melakukan rasterisasi internal hanya bila diperlukan.

**Q: Bagaimana cara membatasi ekstraksi ke satu halaman?**  
A: Gunakan properti `pageNumber` dalam `BarcodeOptions` untuk menargetkan halaman yang diinginkan.

**Q: Apakah ada cara mengekspor barcode yang diekstrak ke JSON?**  
A: Ya—setelah ekstraksi, Anda dapat menyerialisasi objek hasil dengan pustaka JSON apa pun (mis., Jackson atau Gson).

**Q: Bagaimana jika saya perlu membaca QR code java dari dokumen yang dipindai?**  
A: GroupDocs.Parser secara otomatis meraster setiap halaman, sehingga Anda dapat **read QR code java** dari PDF yang dipindai tanpa langkah konversi tambahan.

**Q: Bagaimana saya dapat meningkatkan kecepatan deteksi saat mengekstrak QR code java dari banyak halaman?**  
A: Batasi area pencarian dengan `pageArea`, batasi format melalui `BarcodeOptions`, dan proses halaman dengan aliran paralel.

## Tutorial yang Tersedia

- [Periksa dukungan barcode Java dengan GroupDocs.Parser: panduan komprehensif](./java-barcode-support-check-groupdocs-parser/)
- [Ekstraksi barcode PDF Java yang efisien dan ekspor XML menggunakan GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Ekstrak barcode dari dokumen menggunakan GroupDocs.Parser untuk Java](./extract-barcodes-groupdocs-parser-java/)
- [Ekstrak barcode dari PDF menggunakan GroupDocs.Parser untuk Java | panduan langkah‑demi‑langkah](./extract-barcode-pdf-groupdocs-parser-java/)
- [Kuasi parsing barcode Java dengan GroupDocs.Parser: panduan komprehensif](./java-barcode-parsing-groupdocs-parser-guide/)

## Sumber Daya Tambahan

- [Dokumentasi GroupDocs.Parser untuk Java](https://docs.groupdocs.com/parser/java/)
- [Referensi API GroupDocs.Parser untuk Java](https://reference.groupdocs.com/parser/java/)
- [Unduh GroupDocs.Parser untuk Java](https://releases.groupdocs.com/parser/java/)
- [Forum GroupDocs.Parser](https://forum.groupdocs.com/c/parser)
- [Dukungan gratis](https://forum.groupdocs.com/)
- [Lisensi sementara](https://purchase.groupdocs.com/temporary-license/)

## Referensi

- [Periksa dukungan barcode Java dengan GroupDocs.Parser: panduan komprehensif](./java-barcode-support-check-groupdocs-parser/)
- [Ekstraksi barcode PDF Java yang efisien dan ekspor XML menggunakan GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Ekstrak barcode dari dokumen menggunakan GroupDocs.Parser untuk Java](./extract-barcodes-groupdocs-parser-java/)
- [Ekstrak barcode dari PDF menggunakan GroupDocs.Parser untuk Java | panduan langkah‑demi‑langkah](./extract-barcode-pdf-groupdocs-parser-java/)
- [Kuasi parsing barcode Java dengan GroupDocs.Parser: panduan komprehensif](./java-barcode-parsing-groupdocs-parser-guide/)
- [Dokumentasi GroupDocs.Parser untuk Java](https://docs.groupdocs.com/parser/java/)
- [Referensi API GroupDocs.Parser untuk Java](https://reference.groupdocs.com/parser/java/)
- [Unduh GroupDocs.Parser untuk Java](https://releases.groupdocs.com/parser/java/)
- [Forum GroupDocs.Parser](https://forum.groupdocs.com/c/parser)
- [Dukungan gratis](https://forum.groupdocs.com/)
- [Lisensi sementara](https://purchase.groupdocs.com/temporary-license/)

## Tutorial Terkait

- [Periksa Dukungan Barcode Java dengan GroupDocs.Parser - Panduan Komprehensif](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [Cara Memuat PDF dari URL dengan GroupDocs.Parser untuk Java](/parser/java/document-loading/)
- [Ekstraksi teks PDF Java dengan GroupDocs.Parser – Panduan Lengkap](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)

---

**Terakhir Diperbarui:** 2026-12-11  
**Diuji dengan:** GroupDocs.Parser for Java 23.12  
**Penulis:** GroupDocs  

## Tutorial Terkait

- [Periksa Dukungan Barcode Java dengan GroupDocs.Parser - Panduan Komprehensif](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [Cara Memuat PDF dari URL dengan GroupDocs.Parser untuk Java](/parser/java/document-loading/)
- [Ekstraksi teks PDF Java dengan GroupDocs.Parser – Panduan Lengkap](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)