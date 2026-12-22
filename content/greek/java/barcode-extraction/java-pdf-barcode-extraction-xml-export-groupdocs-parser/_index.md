---
date: '2026-12-22'
description: Μάθετε πώς να διαβάζετε κωδικούς QR από PDF σε Java χρησιμοποιώντας το
  GroupDocs.Parser και να εξάγετε τα δεδομένα του barcode σε XML για downstream επεξεργασία.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Μάθετε πώς να διαβάζετε κωδικούς QR από PDF σε Java με το GroupDocs.Parser,
  στη συνέχεια εξάγετε τα αποκωδικοποιημένα δεδομένα σε XML για απρόσκοπτη ενσωμάτωση
  με ERP ή συστήματα analytics. (158 characters)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Διαβάστε κωδικούς QR από PDF σε Java με το GroupDocs.Parser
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
title: Πώς να διαβάσετε κωδικούς QR από PDF σε Java με το GroupDocs.Parser
type: docs
url: /el/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Πώς να διαβάσετε κώδικες QR από PDF σε Java με το GroupDocs.Parser

Στα σύγχρονα επιχειρηματικά ροές εργασίας, η **ανάγνωση κωδικών QR από PDF** μπορεί να μετατρέψει ένα εμπόδιο χειροκίνητης εισαγωγής δεδομένων σε μια πλήρως αυτοματοποιημένη γραμμή παραγωγής. Είτε διαχειρίζεστε λίστες αποστολών, αποδείξεις λιανικής ή καταλόγους προϊόντων, η γρήγορη και αξιόπιστη εξαγωγή πληροφοριών QR είναι απαραίτητη για τα κατώτερα συστήματα όπως ERP, αποθήκευση ή πλατφόρμες ανάλυσης. Αυτό το σεμινάριο σας καθοδηγεί στη χρήση του **GroupDocs.Parser for Java** για την ανίχνευση κωδικών QR (και άλλων barcode) μέσα σε PDF και την εξαγωγή των αποτελεσμάτων σε ένα καθαρό αρχείο XML που οι υπηρεσίες σας μπορούν να καταναλώσουν.

## Γρήγορες απαντήσεις
- **Τι κάνει το GroupDocs.Parser for Java;** Διαβάζει αρχεία PDF και εξάγει δομημένα δεδομένα όπως barcode, πίνακες και κείμενο.  
- **Πώς να διαβάσετε κώδικες QR από PDF;** Διαμορφώστε το `BarcodeOptions` με τον τύπο QR και καλέστε το `parser.getBarcodes()`.  
- **Μπορώ να διαβάσω κώδικες QR σε Java;** Ναι—ορίστε τον τύπο barcode σε `"QR"` στις επιλογές.  
- **Χρειάζομαι άδεια;** Η δοκιμαστική έκδοση λειτουργεί για δοκιμές· απαιτείται εμπορική άδεια για παραγωγή.  
- **Ποια έκδοση Java απαιτείται;** Συνιστάται Java 8 ή νεότερη.

## Τι σημαίνει «ανάγνωση QR από PDF» στο πλαίσιο της επεξεργασίας PDF;
Η ανάγνωση QR από PDF σημαίνει σάρωση κάθε σελίδας για γραφικά κωδικοποιημένα σε QR, αποκωδικοποίηση των ενσωματωμένων δεδομένων και επιστροφή τους σε μορφή φιλική προς το πρόγραμμα. Το GroupDocs.Parser αφαιρεί την ανάλυση εικόνας χαμηλού επιπέδου, διαχειρίζεται τη μετατροπή εικόνας, τη δυαδικοποίηση και τη διόρθωση σφαλμάτων, ώστε οι προγραμματιστές να επικεντρωθούν στη λογική της επιχείρησης αντί για τη διαχείριση pixel.

## Γιατί να χρησιμοποιήσετε το GroupDocs.Parser για εξαγωγή QR;
Το GroupDocs.Parser υποστηρίζει **πάνω από 30 μορφές εισόδου** και μπορεί να επεξεργαστεί PDF έως **500 MB** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, παρέχοντας αποτελέσματα υψηλής ακρίβειας ακόμη και σε σαρώσεις χαμηλής ανάλυσης. Μπορείτε να επιλέξετε `QualityMode.Low` για ταχύτητα ή `QualityMode.High` για μέγιστη ακρίβεια, και το ίδιο API λειτουργεί για PDF, εικόνες και έγγραφα Office, εξαλείφοντας την ανάγκη για πολλαπλές βιβλιοθήκες.

## Προαπαιτούμενα
- **GroupDocs.Parser for Java** (έκδοση 25.5 ή νεότερη).  
- Maven ή χειροκίνητη λήψη JAR.  
- Περιβάλλον ανάπτυξης Java 8+ (IntelliJ IDEA, Eclipse ή οποιοσδήποτε επεξεργαστής).  

## Ρύθμιση του GroupDocs.Parser για Java
### Χρήση Maven
Προσθέστε το αποθετήριο GroupDocs και την εξάρτηση στο `pom.xml` σας:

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

### Άμεση λήψη
Εναλλακτικά, κατεβάστε το πιο πρόσφατο JAR από [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### Βήματα απόκτησης άδειας
- **Δωρεάν δοκιμή:** 30‑ήμερη δοκιμή με πλήρες σύνολο λειτουργιών.  
- **Προσωρινή άδεια:** Ζητήστε ένα προσωρινό κλειδί για εκτεταμένη αξιολόγηση μέσω της [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Αγορά:** Αποκτήστε εμπορική άδεια για παραγωγικές εγκαταστάσεις.

### Βασική αρχικοποίηση και ρύθμιση
`Parser` είναι η βασική κλάση στο GroupDocs.Parser που αντιπροσωπεύει ένα έγγραφο και παρέχει μεθόδους για εξαγωγή περιεχομένου όπως κείμενο, πίνακες και barcode.

Δημιουργήστε ένα αντικείμενο `Parser` που δείχνει στο PDF που θέλετε να αναλύσετε:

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

## Πώς να διαβάσετε κώδικες QR σε PDF Java χρησιμοποιώντας το GroupDocs.Parser
Φορτώστε το PDF, διαμορφώστε τις επιλογές ειδικές για QR, καλέστε τη μέθοδο εξαγωγής και στη συνέχεια εξάγετε τα αποτελέσματα σε XML. Αυτή η ροή από άκρη σε άκρη σας επιτρέπει να ενσωματώσετε τα δεδομένα QR σε οποιαδήποτε κατώτερη υπηρεσία Java με λίγες μόνο γραμμές κώδικα.

### Βήμα 1: επαλήθευση υποστήριξης barcode
Πριν προσπαθήσετε την εξαγωγή, επιβεβαιώστε ότι η μορφή του εγγράφου υποστηρίζει σάρωση barcode:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Εξήγηση:* Αυτό το μέτρο αποτρέπει σφάλματα χρόνου εκτέλεσης σε μη υποστηριζόμενους τύπους αρχείων.

### Βήμα 2: διαμόρφωση επιλογών barcode (ανάγνωση QR κωδίκων Java)
`BarcodeOptions` είναι ένα αντικείμενο διαμόρφωσης που σας επιτρέπει να καθορίσετε ποιες συμβολές barcode θα εντοπιστούν, να ορίσετε τη λειτουργία ποιότητας σάρωσης και να ρυθμίσετε λεπτομερώς παραμέτρους όπως τα όρια ανίχνευσης, εξασφαλίζοντας βέλτιστη απόδοση για τους στόχους QR.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Εξήγηση:* `QualityMode.Low` επιταχύνει την επεξεργασία· αλλάξτε σε `High` αν χρειάζεστε επιπλέον ακρίβεια. Το όρισμα `"QR"` λέει στη μηχανή να ψάχνει μόνο για barcode τύπου QR.

### Βήμα 3: εξαγωγή των δεδομένων QR
`parser.getBarcodes(options)` σαρώνει το έγγραφο χρησιμοποιώντας τις παρεχόμενες `BarcodeOptions` και επιστρέφει μια συλλογή αντικειμένων `PageBarcodeArea`, το καθένα περιλαμβάνει την αποκωδικοποιημένη τιμή QR, τον αριθμό σελίδας και τις ακριβείς συντεταγμένες του barcode στη σελίδα, επιτρέποντας ακριβή επεξεργασία.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Εξήγηση:* `parser.getBarcodes` επιστρέφει μια επαναληπτική συλλογή αντικειμένων `PageBarcodeArea`, το καθένα περιέχει την αποκωδικοποιημένη τιμή QR και τη θέση της στη σελίδα.

## Εξαγωγή εξαγόμενων δεδομένων σε XML
### Βήμα 4: αρχικοποίηση του εξαγωγέα XML
`XmlExporter` είναι μια βοηθητική κλάση που μετατρέπει μια συλλογή αντικειμένων barcode σε ένα καλά δομημένο έγγραφο XML, δημιουργώντας αυτόματα στοιχεία για κάθε barcode με ιδιότητες για τον δείκτη σελίδας, τη θέση και την αποκωδικοποιημένη τιμή, τα οποία μπορούν στη συνέχεια να αποθηκευτούν ή να μεταδοθούν σε άλλα συστήματα.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Εξήγηση:* Το `XmlExporter` διαχειρίζεται τη σειριοποίηση των αντικειμένων barcode σε τυπικό XML, έτοιμο για ενσωμάτωση με συστήματα ERP ή αποθήκευσης.

### Βήμα 5: εγγραφή του αρχείου XML
Αποθηκεύστε τις εξαγόμενες πληροφορίες QR στο δίσκο:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Εξήγηση:* Το παραγόμενο `data.xml` περιέχει ένα στοιχείο `<Barcode>` ανά κώδικα QR, με ιδιότητες για τον αριθμό σελίδας, τις συντεταγμένες και την αποκωδικοποιημένη τιμή.

## Πρακτικές εφαρμογές
1. **Διαχείριση αποθεμάτων:** Αυτόματη ενημέρωση βάσεων δεδομένων αποθέματος διαβάζοντας ετικέτες QR σε PDF εισερχόμενων αποστολών.  
2. **Ορατότητα εφοδιαστικής αλυσίδας:** Παρακολούθηση πακέτων σε πραγματικό χρόνο εξάγοντας τα αναγνωριστικά QR ενσωματωμένα σε έγγραφα logistics.  
3. **Αποδείξεις λιανικής:** Ανάκτηση προωθητικών ή εγγυητικών πληροφοριών από κώδικες QR που τυπώνονται σε ψηφιακές αποδείξεις.

## Σκέψεις απόδοσης
- **Διαχείριση μνήμης:** Για πολύ μεγάλα PDF, επεξεργαστείτε τις σελίδες με ροή αντί να φορτώνετε ολόκληρο το αρχείο στη μνήμη.  
- **Επιλογή QualityMode:** Χρησιμοποιήστε `Low` για μαζική επεξεργασία· αλλάξτε σε `High` όταν αντιμετωπίζετε σαρώσεις χαμηλής ανάλυσης.  
- **Ενημερώσεις βιβλιοθήκης:** Διατηρήστε το GroupDocs.Parser ενημερωμένο για να επωφεληθείτε από τις τελευταίες βελτιώσεις απόδοσης και διορθώσεις σφαλμάτων.

## Συχνά προβλήματα & αντιμετώπιση
| Σύμπτωμα | Πιθανή αιτία | Διόρθωση |
|----------|--------------|----------|
| Δεν επιστράφηκαν barcode | Καθορίστηκε λανθασμένος τύπος barcode | Αλλάξτε το `"QR"` στον κατάλληλο τύπο (π.χ., `"CODE_128"`). |
| Σφάλμα έλλειψης μνήμης σε μεγάλα PDF | Ολόκληρο το έγγραφο φορτώνεται ταυτόχρονα | Επεξεργαστείτε τις σελίδες ξεχωριστά ή αυξήστε το μέγεθος heap της JVM (`-Xmx2g`). |
| Κενό αρχείο XML | `exportBarcodes` κλήθηκε πριν την εξαγωγή | Βεβαιωθείτε ότι το `parser.getBarcodes(options)` επιστρέφει δεδομένα πριν την εξαγωγή. |

## Συχνές ερωτήσεις
**Q: Μπορώ να εξάγω barcode από αρχεία εικόνας χρησιμοποιώντας το GroupDocs.Parser;**  
A: Ναι, η βιβλιοθήκη υποστηρίζει εξαγωγή barcode από κοινές μορφές εικόνας (PNG, JPEG, TIFF).

**Q: Ποιοι τύποι barcode αναγνωρίζονται;**  
A: QR, Code 39, Code 128, DataMatrix, PDF417, και πολλοί άλλοι. Ανατρέξτε στην τεκμηρίωση API για την πλήρη λίστα.

**Q: Πώς πρέπει να διαχειριστώ PDF με προστασία κωδικού;**  
A: Περνάτε τον κωδικό στον κατασκευαστή `Parser`: `new Parser(filePath, "password")`.

**Q: Είναι η δοκιμαστική έκδοση επαρκής για δοκιμές παραγωγής;**  
A: Η δοκιμαστική έκδοση παρέχει πλήρη λειτουργικότητα αλλά προσθέτει υδατογράφημα στα εξαγόμενα δεδομένα. Για παραγωγή, αποκτήστε εμπορική άδεια.

**Q: Τι γίνεται αν το PDF μου περιέχει τόσο QR όσο και γραμμικούς barcode;**  
A: Δημιουργήστε πολλαπλά αντικείμενα `BarcodeOptions` ή περάστε έναν πίνακα τύπων για να σαρώσετε όλες τις απαιτούμενες μορφές σε μία διεργασία.

---

**Τελευταία ενημέρωση:** 2026-12-22  
**Δοκιμάστηκε με:** GroupDocs.Parser 25.5  
**Συγγραφέας:** GroupDocs  

## Πόροι
- [Τεκμηρίωση GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [Αναφορά API](https://reference.groupdocs.com/parser/java)
- [Λήψη GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [Αποθετήριο GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Δωρεάν φόρουμ υποστήριξης](https://forum.groupdocs.com/c/parser)

## Σχετικά σεμινάρια
- [Εξαγωγή Barcode PDF Groupdocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Πώς να φορτώσετε PDF από URL με GroupDocs.Parser for Java](/parser/java/document-loading/)
- [Εξαγωγή δεδομένων φόρμας PDF με GroupDocs.Parser σε Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)