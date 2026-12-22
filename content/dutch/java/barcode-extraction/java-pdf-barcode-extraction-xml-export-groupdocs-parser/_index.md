---
date: '2026-12-22'
description: Leer hoe u QR-codes uit PDF kunt lezen in Java met GroupDocs.Parser en
  de barcode-gegevens naar XML kunt exporteren voor downstream verwerking.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Leer hoe u QR-codes uit PDF kunt lezen in Java met GroupDocs.Parser
  en vervolgens de gedecodeerde gegevens naar XML exporteert voor naadloze integratie
  met ERP- of analysesystemen. (158 tekens)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Lees QR-codes uit PDF in Java met GroupDocs.Parser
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
title: Hoe QR-codes uit PDF lezen in Java met GroupDocs.Parser
type: docs
url: /nl/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Hoe QR-codes uit PDF lezen in Java met GroupDocs.Parser

In moderne bedrijfsprocessen kan **read QR codes from PDF** bestanden een handmatige data‑invoerknooppunt omzetten in een volledig geautomatiseerde pijplijn. Of u nu verzendingsmanifesten, kassabonnen of productcatalogi verwerkt, het snel en betrouwbaar ophalen van QR‑informatie is essentieel voor downstream‑systemen zoals ERP, voorraadbeheer of analyseplatformen. Deze tutorial leidt u door het gebruik van **GroupDocs.Parser for Java** om QR‑codes (en andere barcodes) in PDF‑bestanden te detecteren en de resultaten te exporteren naar een schoon XML‑bestand dat uw downstream‑services kunnen gebruiken.

## Snelle antwoorden
- **Wat doet GroupDocs.Parser voor Java?** Het leest PDF‑bestanden en extraheert gestructureerde gegevens zoals barcodes, tabellen en tekst.  
- **Hoe QR-codes uit PDF lezen?** Configureer `BarcodeOptions` met het QR‑type en roep `parser.getBarcodes()` aan.  
- **Kan ik QR-codes lezen in Java?** Ja—stel het barcode‑type in op `"QR"` in de opties.  
- **Heb ik een licentie nodig?** Een proefversie werkt voor testen; een commerciële licentie is vereist voor productie.  
- **Welke Java‑versie is vereist?** Java 8 of hoger wordt aanbevolen.

## Wat betekent “QR lezen uit PDF” in de context van PDF‑verwerking?
QR uit PDF lezen betekent elke pagina scannen op QR‑gecodeerde grafische elementen, de ingebedde data decoderen en deze teruggeven in een programmeer‑vriendelijk formaat. GroupDocs.Parser abstraheert de low‑level beeldanalyse, behandelt beeldconversie, binarisatie en foutcorrectie zodat ontwikkelaars zich kunnen richten op de bedrijfslogica in plaats van pixelmanipulatie.

## Waarom GroupDocs.Parser gebruiken voor QR‑extractie?
GroupDocs.Parser ondersteunt **meer dan 30 invoerformaten** en kan PDF‑bestanden tot **500 MB** verwerken zonder het volledige bestand in het geheugen te laden, waardoor hoge nauwkeurigheid wordt geleverd zelfs bij lage‑resolutie scans. U kunt `QualityMode.Low` kiezen voor snelheid of `QualityMode.High` voor maximale precisie, en dezelfde API werkt voor PDF‑s, afbeeldingen en Office‑documenten, waardoor de noodzaak voor meerdere bibliotheken verdwijnt.

## Vereisten
- **GroupDocs.Parser for Java** (versie 25.5 of later).  
- Maven of handmatige JAR‑download.  
- Java 8+ ontwikkelomgeving (IntelliJ IDEA, Eclipse of een andere editor).  

## GroupDocs.Parser voor Java instellen
### Maven gebruiken
Voeg de GroupDocs‑repository en afhankelijkheid toe aan uw `pom.xml`:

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

### Direct downloaden
Download anders de nieuwste JAR van [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### Stappen voor licentie‑acquisitie
- **Gratis proefversie:** 30‑daagse proef met volledige functionaliteit.  
- **Tijdelijke licentie:** Vraag een tijdelijke sleutel aan voor uitgebreide evaluatie via de [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Aankoop:** Verkrijg een commerciële licentie voor productie‑implementaties.

### Basisinitialisatie en -configuratie
`Parser` is de kernklasse in GroupDocs.Parser die een document vertegenwoordigt en methoden biedt voor het extraheren van inhoud zoals tekst, tabellen en barcodes.

Maak een `Parser`‑instantie die verwijst naar de PDF die u wilt analyseren:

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

## Hoe QR-codes in Java‑PDF's lezen met GroupDocs.Parser
Laad de PDF, configureer QR‑specifieke opties, roep de extractiemethode aan en exporteer vervolgens de resultaten naar XML. Deze end‑to‑end‑stroom stelt u in staat QR‑data in elke downstream Java‑service te integreren met slechts een paar regels code.

### Stap 1: controleer barcode‑ondersteuning
Controleer vóór extractie of het documentformaat barcode‑scannen ondersteunt:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Uitleg:* Deze controle voorkomt runtime‑fouten bij niet‑ondersteunde bestandstypen.

### Stap 2: barcode‑opties configureren (QR‑codes lezen Java)
`BarcodeOptions` is een configuratieobject waarmee u kunt specificeren welke barcode‑symbologieën moeten worden gedetecteerd, de scan‑kwaliteitsmodus kunt instellen en parameters zoals detectiedrempels kunt afstemmen voor optimale prestaties van de doel‑QR‑codes.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Uitleg:* `QualityMode.Low` versnelt de verwerking; schakel over naar `High` als u extra nauwkeurigheid nodig heeft. Het argument `"QR"` vertelt de engine om alleen QR‑type barcodes te zoeken.

### Stap 3: extraheer de QR‑gegevens
`parser.getBarcodes(options)` scant het document met de opgegeven `BarcodeOptions` en retourneert een collectie van `PageBarcodeArea`‑objecten, elk met de gedecodeerde QR‑waarde, het paginanummer en de exacte coördinaten van de barcode op de pagina, zodat precieze downstream‑verwerking mogelijk is.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Uitleg:* `parser.getBarcodes` geeft een iterabele collectie van `PageBarcodeArea`‑objecten terug, elk met de gedecodeerde QR‑waarde en de locatie op de pagina.

## Geëxtraheerde gegevens exporteren naar XML
### Stap 4: initialise de XML‑exporteur
`XmlExporter` is een hulpprogramma‑klasse die een collectie barcode‑objecten omzet in een goed gestructureerd XML‑document, automatisch elementen genereert voor elke barcode met attributen voor paginapositie, coördinaten en gedecodeerde waarde, die vervolgens kan worden opgeslagen of gestreamd naar andere systemen.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Uitleg:* De `XmlExporter` verwerkt de serialisatie van barcode‑objecten naar standaard XML, klaar voor integratie met ERP‑ of voorraadsystemen.

### Stap 5: schrijf het XML‑bestand
Sla de geëxtraheerde QR‑informatie op schijf:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Uitleg:* Het resulterende `data.xml` bevat één `<Barcode>`‑element per QR‑code, met attributen voor paginanummer, coördinaten en gedecodeerde waarde.

## Praktische toepassingen
1. **Voorraadbeheer:** Automatisch voorraaddatabases vullen door QR‑tags op inkomende verzend‑PDF's te lezen.  
2. **Supply‑chain‑zichtbaarheid:** Pakketten in realtime volgen door QR‑identifiers uit logistieke documenten te extraheren.  
3. **Kassabonnen:** Promotie‑ of garantiedata ophalen uit QR‑codes op digitale kassabonnen.

## Prestatie‑overwegingen
- **Geheugenbeheer:** Verwerk bij zeer grote PDF's pagina’s in een streaming‑modus in plaats van het hele bestand in het geheugen te laden.  
- **QualityMode‑selectie:** Gebruik `Low` voor bulkverwerking; schakel over naar `High` bij lage‑resolutie scans.  
- **Bibliotheek‑updates:** Houd GroupDocs.Parser up‑to‑date om te profiteren van de nieuwste prestatie‑verbeteringen en bug‑fixes.

## Veelvoorkomende problemen & foutopsporing
| Symptoom | Waarschijnlijke oorzaak | Oplossing |
|----------|--------------------------|-----------|
| Geen barcodes geretourneerd | Verkeerd barcode‑type gespecificeerd | Verander `"QR"` naar het juiste type (bijv. `"CODE_128"`). |
| Out‑of‑memory‑fout bij grote PDF's | Hele document in één keer geladen | Verwerk pagina’s afzonderlijk of vergroot de JVM‑heap (`-Xmx2g`). |
| Leeg XML‑bestand | `exportBarcodes` aangeroepen vóór extractie | Zorg dat `parser.getBarcodes(options)` data retourneert vóór het exporteren. |

## Veelgestelde vragen
**V: Kan ik barcodes uit afbeeldingsbestanden extraheren met GroupDocs.Parser?**  
A: Ja, de bibliotheek ondersteunt barcode‑extractie uit gangbare afbeeldingsformaten (PNG, JPEG, TIFF).

**V: Welke barcode‑formaten worden herkend?**  
A: QR, Code 39, Code 128, DataMatrix, PDF417 en nog veel meer. Raadpleeg de API‑documentatie voor de volledige lijst.

**V: Hoe moet ik met met wachtwoord beveiligde PDF's omgaan?**  
A: Geef het wachtwoord door aan de `Parser`‑constructor: `new Parser(filePath, "password")`.

**V: Is de proefversie voldoende voor productietests?**  
A: De proefversie biedt volledige functionaliteit maar voegt een watermerk toe aan geëxtraheerde data. Voor productie moet u een commerciële licentie aanschaffen.

**V: Wat als mijn PDF zowel QR‑ als lineaire barcodes bevat?**  
A: Maak meerdere `BarcodeOptions`‑instanties of geef een array van types door om in één scan alle benodigde formaten te detecteren.

---

**Last Updated:** 2026-12-22  
**Tested with:** GroupDocs.Parser 25.5  
**Author:** GroupDocs  

## Bronnen
- [GroupDocs.Parser Java-documentatie](https://docs.groupdocs.com/parser/java/)
- [API‑referentie](https://reference.groupdocs.com/parser/java)
- [GroupDocs.Parser downloaden](https://releases.groupdocs.com/parser/java/)
- [GitHub‑repository](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Gratis ondersteuningsforum](https://forum.groupdocs.com/c/parser)

## Gerelateerde tutorials

- [Barcode uit PDF extraheren GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [PDF laden van URL met GroupDocs.Parser voor Java](/parser/java/document-loading/)
- [PDF‑formuliergegevens extraheren met GroupDocs.Parser in Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)