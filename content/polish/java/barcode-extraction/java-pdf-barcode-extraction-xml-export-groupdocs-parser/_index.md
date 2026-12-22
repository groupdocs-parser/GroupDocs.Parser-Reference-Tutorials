---
date: '2026-12-22'
description: Dowiedz się, jak odczytać kody QR z pliku PDF w Javie przy użyciu GroupDocs.Parser
  i wyeksportować dane kodu kreskowego do XML w celu dalszego przetwarzania.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Dowiedz się, jak odczytać kody QR z PDF w Javie przy użyciu GroupDocs.Parser,
  a następnie wyeksportować zdekodowane dane do XML w celu płynnej integracji z systemami
  ERP lub analitycznymi. (158 characters)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Odczytaj kody QR z PDF w Javie przy użyciu GroupDocs.Parser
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
title: Jak odczytać kody QR z pliku PDF w Javie przy użyciu GroupDocs.Parser
type: docs
url: /pl/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Jak odczytywać kody QR z PDF w Javie przy użyciu GroupDocs.Parser

W nowoczesnych przepływach pracy biznesowej **odczytywanie kodów QR z PDF** może przekształcić wąskie gardło ręcznego wprowadzania danych w w pełni zautomatyzowany proces. Niezależnie od tego, czy obsługujesz listy przewozowe, paragony detaliczne czy katalogi produktów, szybkie i niezawodne pobieranie informacji QR jest kluczowe dla systemów downstream, takich jak ERP, zarządzanie zapasami czy platformy analityczne. Ten samouczek przeprowadzi Cię przez użycie **GroupDocs.Parser for Java** do wykrywania kodów QR (i innych kodów kreskowych) w plikach PDF oraz eksportowania wyników do czystego pliku XML, który mogą konsumować Twoje usługi downstream.

## Szybkie odpowiedzi
- **Co robi GroupDocs.Parser for Java?** Odczytuje pliki PDF i wyodrębnia dane strukturalne, takie jak kody kreskowe, tabele i tekst.  
- **Jak odczytywać kody QR z PDF?** Skonfiguruj `BarcodeOptions` z typem QR i wywołaj `parser.getBarcodes()`.  
- **Czy mogę odczytywać kody QR w Javie?** Tak — ustaw typ kodu kreskowego na `"QR"` w opcjach.  
- **Czy potrzebuję licencji?** Wersja próbna działa do testów; licencja komercyjna jest wymagana w produkcji.  
- **Jaka wersja Javy jest wymagana?** Zalecana jest Java 8 lub nowsza.

## Co oznacza „odczytywanie QR z PDF” w kontekście przetwarzania PDF?
Odczytywanie QR z PDF oznacza skanowanie każdej strony w poszukiwaniu grafik zakodowanych jako QR, dekodowanie osadzonych danych i zwracanie ich w formacie przyjaznym dla programu. GroupDocs.Parser abstrahuje niskopoziomową analizę obrazu, obsługując konwersję obrazu, binaryzację i korekcję błędów, dzięki czemu programiści mogą skupić się na logice biznesowej, a nie na manipulacji pikselami.

## Dlaczego warto używać GroupDocs.Parser do ekstrakcji QR?
GroupDocs.Parser obsługuje **ponad 30 formatów wejściowych** i może przetwarzać pliki PDF do **500 MB** bez ładowania całego pliku do pamięci, dostarczając wyniki o wysokiej dokładności nawet przy skanach o niskiej rozdzielczości. Możesz wybrać `QualityMode.Low` dla szybkości lub `QualityMode.High` dla maksymalnej precyzji, a to samo API działa dla PDF‑ów, obrazów i dokumentów Office, eliminując potrzebę wielu bibliotek.

## Wymagania wstępne
- **GroupDocs.Parser for Java** (wersja 25.5 lub późniejsza).  
- Maven lub ręczne pobranie JAR.  
- Środowisko programistyczne Java 8+ (IntelliJ IDEA, Eclipse lub dowolny edytor).  

## Konfiguracja GroupDocs.Parser dla Javy
### Korzystanie z Maven
Dodaj repozytorium GroupDocs i zależność do swojego `pom.xml`:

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

### Bezpośrednie pobranie
Alternatywnie pobierz najnowszy JAR z [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### Kroki uzyskania licencji
- **Free trial:** 30‑dniowy okres próbny z pełnym zestawem funkcji.  
- **Temporary license:** Poproś o tymczasowy klucz do rozszerzonej oceny poprzez [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Purchase:** Uzyskaj licencję komercyjną do wdrożeń produkcyjnych.

### Podstawowa inicjalizacja i konfiguracja
`Parser` jest klasą podstawową w GroupDocs.Parser, która reprezentuje dokument i udostępnia metody do wyodrębniania treści, takich jak tekst, tabele i kody kreskowe.

Utwórz instancję `Parser`, która wskazuje na PDF, który chcesz przeanalizować:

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

## Jak odczytywać kody QR w PDF‑ach Javy przy użyciu GroupDocs.Parser
Załaduj PDF, skonfiguruj opcje specyficzne dla QR, wywołaj metodę ekstrakcji, a następnie wyeksportuj wyniki do XML. Ten kompletny przepływ pozwala zintegrować dane QR z dowolną usługą Java w downstream przy użyciu kilku linii kodu.

### Krok 1: weryfikacja wsparcia kodów kreskowych
Przed próbą ekstrakcji, potwierdź, że format dokumentu obsługuje skanowanie kodów kreskowych:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Wyjaśnienie:* Ten warunek zapobiega błędom w czasie wykonywania przy nieobsługiwanych typach plików.

### Krok 2: konfiguracja opcji kodu kreskowego (odczyt kodów QR w Javie)
`BarcodeOptions` jest obiektem konfiguracyjnym, który pozwala określić, które symbologie kodów kreskowych wykrywać, ustawić tryb jakości skanowania oraz precyzyjnie dostroić parametry, takie jak progi wykrywania, zapewniając optymalną wydajność dla docelowych kodów QR.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Wyjaśnienie:* `QualityMode.Low` przyspiesza przetwarzanie; przełącz na `High`, jeśli potrzebujesz większej dokładności. Argument `"QR"` informuje silnik, aby szukał wyłącznie kodów kreskowych typu QR.

### Krok 3: wyodrębnianie danych QR
`parser.getBarcodes(options)` skanuje dokument przy użyciu podanych `BarcodeOptions` i zwraca kolekcję obiektów `PageBarcodeArea`, z których każdy zawiera zdekodowaną wartość QR, numer strony oraz dokładne współrzędne kodu kreskowego na stronie, umożliwiając precyzyjną obsługę downstream.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Wyjaśnienie:* `parser.getBarcodes` zwraca iterowalną kolekcję obiektów `PageBarcodeArea`, z których każdy zawiera zdekodowaną wartość QR oraz jej położenie na stronie.

## Eksportowanie wyodrębnionych danych do XML
### Krok 4: inicjalizacja eksportera XML
`XmlExporter` jest klasą narzędziową, która przekształca kolekcję obiektów kodów kreskowych w dobrze ustrukturyzowany dokument XML, automatycznie generując elementy dla każdego kodu z atrybutami indeksu strony, pozycji i zdekodowanej wartości, które można następnie zapisać lub przesłać do innych systemów.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Wyjaśnienie:* `XmlExporter` obsługuje serializację obiektów kodów kreskowych do standardowego XML, gotowego do integracji z systemami ERP lub zarządzania zapasami.

### Krok 5: zapisanie pliku XML
Zapisz wyodrębnione informacje QR na dysku:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Wyjaśnienie:* Powstały `data.xml` zawiera jeden element `<Barcode>` na każdy kod QR, z atrybutami numeru strony, współrzędnych i zdekodowanej wartości.

## Praktyczne zastosowania
1. **Inventory management:** Zautomatyzowane wypełnianie baz danych zapasów poprzez odczytywanie tagów QR na przychodzących PDF‑ach przesyłek.  
2. **Supply‑chain visibility:** Śledzenie paczek w czasie rzeczywistym poprzez wyodrębnianie identyfikatorów QR osadzonych w dokumentach logistycznych.  
3. **Retail receipts:** Pobieranie informacji promocyjnych lub gwarancyjnych z kodów QR wydrukowanych na cyfrowych paragonach.

## Rozważania dotyczące wydajności
- **Memory management:** Dla bardzo dużych plików PDF przetwarzaj strony w trybie strumieniowym zamiast ładować cały plik do pamięci.  
- **QualityMode selection:** Używaj `Low` do przetwarzania wsadowego; przełącz na `High`, gdy pracujesz ze skanami o niskiej rozdzielczości.  
- **Library updates:** Aktualizuj GroupDocs.Parser, aby korzystać z najnowszych usprawnień wydajności i poprawek błędów.

## Typowe problemy i rozwiązywanie
| Objaw | Prawdopodobna przyczyna | Rozwiązanie |
|-------|--------------------------|-------------|
| Nie zwrócono kodów kreskowych | Określono niewłaściwy typ kodu kreskowego | Zmień `"QR"` na odpowiedni typ (np. `"CODE_128"`). |
| Błąd braku pamięci przy dużych PDF‑ach | Cały dokument ładowany jednocześnie | Przetwarzaj strony indywidualnie lub zwiększ rozmiar sterty JVM (`-Xmx2g`). |
| Pusty plik XML | `exportBarcodes` wywołane przed ekstrakcją | Upewnij się, że `parser.getBarcodes(options)` zwraca dane przed eksportem. |

## Najczęściej zadawane pytania
**Q: Czy mogę wyodrębniać kody kreskowe z plików graficznych przy użyciu GroupDocs.Parser?**  
A: Tak, biblioteka obsługuje wyodrębnianie kodów kreskowych z popularnych formatów obrazów (PNG, JPEG, TIFF).

**Q: Jakie formaty kodów kreskowych są rozpoznawane?**  
A: QR, Code 39, Code 128, DataMatrix, PDF417 i wiele innych. Zobacz dokumentację API, aby uzyskać pełną listę.

**Q: Jak obsługiwać PDF‑y chronione hasłem?**  
A: Przekaż hasło do konstruktora `Parser`: `new Parser(filePath, "password")`.

**Q: Czy wersja próbna jest wystarczająca do testów produkcyjnych?**  
A: Wersja próbna zapewnia pełną funkcjonalność, ale dodaje znak wodny do wyodrębnionych danych. Do produkcji należy uzyskać licencję komercyjną.

**Q: Co zrobić, jeśli mój PDF zawiera zarówno kody QR, jak i liniowe?**  
A: Utwórz wiele instancji `BarcodeOptions` lub przekaż tablicę typów, aby skanować wszystkie potrzebne formaty w jednym przebiegu.

---

**Ostatnia aktualizacja:** 2026-12-22  
**Testowano z:** GroupDocs.Parser 25.5  
**Autor:** GroupDocs  

## Zasoby
- [dokumentacja GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [referencja API](https://reference.groupdocs.com/parser/java)
- [Pobierz GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [repozytorium GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [bezpłatne forum wsparcia](https://forum.groupdocs.com/c/parser)

## Powiązane tutoriale
- [Wyodrębnianie kodu kreskowego PDF GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Jak załadować PDF z URL przy użyciu GroupDocs.Parser for Java](/parser/java/document-loading/)
- [Wyodrębnianie danych formularza PDF przy użyciu GroupDocs.Parser w Javie](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)