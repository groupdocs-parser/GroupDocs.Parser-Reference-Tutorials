---
date: '2026-12-22'
description: Ismerje meg, hogyan olvashat QR kódokat PDF-ből Java-ban a GroupDocs.Parser
  használatával, és exportálhatja a vonalkód adatokat XML-be a további feldolgozáshoz.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Ismerje meg, hogyan olvashat QR kódokat PDF-ből Java-ban a GroupDocs.Parser
  segítségével, majd exportálja a dekódolt adatokat XML-be a zökkenőmentes integráció
  érdekében ERP vagy analitikai rendszerekkel. (158 karakter)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: QR kódok olvasása PDF-ből Java-ban a GroupDocs.Parser-rel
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
title: QR kódok olvasása PDF-ből Java-ban a GroupDocs.Parser segítségével
type: docs
url: /hu/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Hogyan olvassunk QR-kódokat PDF-ből Java-val a GroupDocs.Parser segítségével

A modern üzleti munkafolyamatokban a **read QR codes from PDF** fájlok képesek a manuális adatbevitel szűk keresztmetszetét teljesen automatizált csővezetékké alakítani. Akár szállítmányozási jegyzékekkel, kiskereskedelmi nyugtákkal vagy termékkatalógusokkal dolgozik, a QR információk gyors és megbízható kinyerése elengedhetetlen az olyan downstream rendszerek számára, mint az ERP, a készletkezelés vagy az analitikai platformok. Ez az útmutató végigvezeti Önt a **GroupDocs.Parser for Java** használatán QR-kódok (és egyéb vonalkódok) PDF-ekben történő felismeréséhez, valamint az eredmények tiszta XML fájlba exportálásához, amelyet downstream szolgáltatások felhasználhatnak.

## Gyors válaszok
- **Mit csinál a GroupDocs.Parser for Java?** PDF fájlokat olvas be és strukturált adatokat, például vonalkódokat, táblázatokat és szöveget nyer ki.  
- **Hogyan olvassunk QR-kódokat PDF-ből?** Állítsa be a `BarcodeOptions`-t a QR típussal, és hívja a `parser.getBarcodes()`-t.  
- **Olvashatok QR-kódokat Java-ban?** Igen—állítsa a vonalkód típusát `"QR"`-re a beállításokban.  
- **Szükségem van licencre?** A próba verzió teszteléshez működik; a termeléshez kereskedelmi licenc szükséges.  
- **Milyen Java verzió szükséges?** Java 8 vagy újabb ajánlott.

## Mi az a „read QR from PDF” a PDF feldolgozás kontextusában?
A QR PDF-ből való olvasása azt jelenti, hogy minden oldalt átvizsgálunk QR‑kódolt grafikákra, dekódoljuk a beágyazott adatokat, és programbarát formátumban adjuk vissza őket. A GroupDocs.Parser elrejti az alacsony szintű képelemzést, kezelve a képkonverziót, binarizálást és hibajavítást, így a fejlesztők az üzleti logikára koncentrálhatnak a pixelmanipuláció helyett.

## Miért használjuk a GroupDocs.Parser-t QR kinyeréshez?
A GroupDocs.Parser **több mint 30 bemeneti formátumot** támogat, és akár **500 MB** méretű PDF-eket is feldolgozhat anélkül, hogy az egész fájlt a memóriába töltené, magas pontosságú eredményeket biztosítva még alacsony felbontású szkenneléseknél is. Választhatja a `QualityMode.Low`-t a sebességért vagy a `QualityMode.High`-t a maximális precizitásért, és ugyanaz az API működik PDF-ekkel, képekkel és Office dokumentumokkal, kiküszöbölve több könyvtár szükségességét.

## Előfeltételek
- **GroupDocs.Parser for Java** (25.5 vagy újabb verzió).  
- Maven vagy manuális JAR letöltés.  
- Java 8+ fejlesztői környezet (IntelliJ IDEA, Eclipse vagy bármely szerkesztő).  

## A GroupDocs.Parser beállítása Java-hoz
### Maven használata
Addja hozzá a GroupDocs tárolót és a függőséget a `pom.xml`-hez:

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

### Közvetlen letöltés
Alternatívaként töltse le a legújabb JAR-t a [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/) oldalról.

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

#### Licenc beszerzésének lépései
- **Ingyenes próba:** 30 napos próba teljes funkciókészlettel.  
- **Ideiglenes licenc:** Kérjen ideiglenes kulcsot a kiterjesztett értékeléshez a [Temporary license application](https://purchase.groupdocs.com/temporary-license/) oldalon.  
- **Vásárlás:** Szerezzen kereskedelmi licencet a termelési telepítésekhez.

### Alapvető inicializálás és beállítás
`Parser` a GroupDocs.Parser központi osztálya, amely egy dokumentumot képvisel, és módszereket biztosít a tartalom, például szöveg, táblázatok és vonalkódok kinyerésére.

Hozzon létre egy `Parser` példányt, amely a kinyerni kívánt PDF-re mutat:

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

## Hogyan olvassunk QR-kódokat Java PDF-ekben a GroupDocs.Parser segítségével
Töltse be a PDF-et, konfigurálja a QR‑specifikus beállításokat, hívja meg a kinyerési metódust, majd exportálja az eredményeket XML-be. Ez az end‑to‑end folyamat lehetővé teszi a QR adatok integrálását bármely downstream Java szolgáltatásba néhány kódsorral.

### 1. lépés: vonalkód támogatás ellenőrzése
Mielőtt a kinyerésbe kezdene, ellenőrizze, hogy a dokumentumformátum támogatja-e a vonalkódolvasást:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Magyarázat:* Ez a védelem megakadályozza a futásidejű hibákat nem támogatott fájltípusok esetén.

### 2. lépés: vonalkód beállítások konfigurálása (QR-kódok olvasása Java-ban)
A `BarcodeOptions` egy konfigurációs objektum, amely lehetővé teszi, hogy meghatározza, mely vonalkód szimbólumokat kell felismerni, beállítsa a szkennelés minőségi módját, és finomhangolja a paramétereket, például a detektálási küszöböket, biztosítva az optimális teljesítményt a célzott QR-kódokhoz.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Magyarázat:* A `QualityMode.Low` felgyorsítja a feldolgozást; váltson `High`-ra, ha extra pontosságra van szükség. A `"QR"` argumentum azt mondja a motornak, hogy csak QR‑típusú vonalkódokat keressen.

### 3. lépés: QR adatok kinyerése
A `parser.getBarcodes(options)` a megadott `BarcodeOptions` alapján átvizsgálja a dokumentumot, és egy `PageBarcodeArea` objektumok gyűjteményét adja vissza, amelyek mindegyike tartalmazza a dekódolt QR értéket, az oldalszámot és a vonalkód pontos koordinátáit az oldalon, lehetővé téve a precíz downstream kezelést.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Magyarázat:* A `parser.getBarcodes` iterálható gyűjteményt ad vissza `PageBarcodeArea` objektumokból, amelyek mindegyike a dekódolt QR értéket és annak helyét tartalmazza az oldalon.

## Kinyert adatok exportálása XML-be
### 4. lépés: XML exportáló inicializálása
Az `XmlExporter` egy segédosztály, amely a vonalkód objektumok gyűjteményét jól strukturált XML dokumentummá alakítja, automatikusan generál elemeket minden vonalkódhoz oldalindex, pozíció és dekódolt érték attribútumokkal, amelyeket aztán menthet vagy továbbíthat más rendszereknek.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Magyarázat:* Az `XmlExporter` kezeli a vonalkód objektumok sorosítását szabványos XML-be, készen állva az ERP vagy készletkezelő rendszerekhez való integrációra.

### 5. lépés: XML fájl írása
Mentse a kinyert QR információkat lemezre:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Magyarázat:* A keletkezett `data.xml` egy `<Barcode>` elemet tartalmaz minden QR-kódhoz, attribútumokkal az oldalszám, koordináták és dekódolt érték számára.

## Gyakorlati alkalmazások
1. **Készletkezelés:** Automatikusan töltse fel a készletadatbázist a bejövő szállítási PDF-ek QR-címkéinek olvasásával.  
2. **Ellátási lánc láthatósága:** Kövesse a csomagokat valós időben a logisztikai dokumentumokba beágyazott QR-azonosítók kinyerésével.  
3. **Kiskereskedelmi nyugták:** Húzza ki a promóciós vagy garanciális információkat a digitális nyugtákra nyomtatott QR-kódokból.

## Teljesítmény szempontok
- **Memóriakezelés:** Nagyon nagy PDF-ek esetén dolgozza fel az oldalakat streaming módon a teljes fájl memóriába betöltése helyett.  
- **QualityMode kiválasztása:** Használja a `Low`-t tömeges feldolgozáshoz; váltson `High`-ra, ha alacsony felbontású szkennelésekkel dolgozik.  
- **Könyvtár frissítések:** Tartsa a GroupDocs.Parser-t naprakészen, hogy élvezze a legújabb teljesítményjavításokat és hibajavításokat.

## Gyakori problémák és hibaelhárítás
| Szimbólum | Valószínű ok | Javítás |
|-----------|--------------|---------|
| Nem tér vissza vonalkód | Helytelen vonalkód típus megadva | Módosítsa a `"QR"`-t a megfelelő típusra (pl. `"CODE_128"`). |
| Memóriahiány hiba nagy PDF-eknél | A teljes dokumentum egyszerre betöltve | Dolgozza fel az oldalakat egyenként, vagy növelje a JVM heap méretét (`-Xmx2g`). |
| Üres XML fájl | `exportBarcodes` hívása kinyerés előtt | Győződjön meg róla, hogy a `parser.getBarcodes(options)` adatot ad vissza exportálás előtt. |

## Gyakran feltett kérdések
**K: Kinyerhetek vonalkódokat képfájlokból a GroupDocs.Parser segítségével?**  
A: Igen, a könyvtár támogatja a vonalkódok kinyerését a gyakori képfájl formátumokból (PNG, JPEG, TIFF).

**K: Milyen vonalkód formátumokat ismer fel?**  
A: QR, Code 39, Code 128, DataMatrix, PDF417 és még sok más. Tekintse meg az API dokumentációt a teljes listáért.

**K: Hogyan kezeljem a jelszóval védett PDF-eket?**  
A: Adja meg a jelszót a `Parser` konstruktorának: `new Parser(filePath, "password")`.

**K: Elégséges-e a próba verzió a termelési teszteléshez?**  
A: A próba verzió teljes funkcionalitást biztosít, de vízjelet ad a kinyert adatokhoz. Termeléshez szerezzen kereskedelmi licencet.

**K: Mi van, ha a PDF-em mind QR, mind lineáris vonalkódokat tartalmaz?**  
A: Hozzon létre több `BarcodeOptions` példányt, vagy adjon át egy típusok tömbjét, hogy egyetlen átfutásban minden szükséges formátumot beolvasson.

---

**Legutóbb frissítve:** 2026-12-22  
**Tesztelve:** GroupDocs.Parser 25.5  
**Szerző:** GroupDocs  

## Források
- [GroupDocs.Parser Java documentation](https://docs.groupdocs.com/parser/java/)
- [API reference](https://reference.groupdocs.com/parser/java)
- [Download GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [GitHub repository](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Free support forum](https://forum.groupdocs.com/c/parser)

## Kapcsolódó oktatóanyagok
- [Extract Barcode Pdf Groupdocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [How to Load PDF from URL with GroupDocs.Parser for Java](/parser/java/document-loading/)
- [Extract PDF Form Data with GroupDocs.Parser in Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)