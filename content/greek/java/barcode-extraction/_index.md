---
date: 2026-12-11
description: Πώς να διαβάσετε κωδικό QR από μια σελίδα PDF χρησιμοποιώντας το GroupDocs.Parser.
  Μάθετε εξαγωγή barcode σε Java, υποστηριζόμενες μορφές και βέλτιστες πρακτικές.
images:
- /java/barcode-extraction/og-image.png
keywords:
- how to read qr code
- read barcode pdf java
- GroupDocs.Parser barcode extraction
- Java PDF barcode reader
lastmod: 2026-12-11
og_description: Πώς να διαβάσετε κωδικό QR από μια σελίδα PDF χρησιμοποιώντας το GroupDocs.Parser.
  Ανακαλύψτε εξαγωγή barcode σε Java, υποστηριζόμενες μορφές και συμβουλές απόδοσης.
og_image_alt: Guide showing how to read QR code from a PDF page using GroupDocs.Parser
og_title: Πώς να διαβάσετε κωδικό QR από μια σελίδα PDF με το GroupDocs.Parser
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
title: Πώς να διαβάσετε κωδικό QR από μια σελίδα PDF με το GroupDocs.Parser
type: docs
url: /el/java/barcode-extraction/
weight: 10
---

# Πώς να διαβάσετε κώδικα QR από μια σελίδα PDF με GroupDocs.Parser

Σε αυτόν τον ολοκληρωμένο οδηγό θα μάθετε **πώς να διαβάσετε κώδικα QR** από μια μόνο σελίδα PDF χρησιμοποιώντας Java και GroupDocs.Parser. Το tutorial σας καθοδηγεί στη ρύθμιση της βιβλιοθήκης, στην επιλογή συγκεκριμένης σελίδας ή περιοχής, και στην εξαγωγή της αποκωδικοποιημένης τιμής σε λίγες μόνο γραμμές κώδικα. Θα λάβετε επίσης συμβουλές βελτιστοποίησης απόδοσης, αντιμετώπιση κοινών προβλημάτων και παραδείγματα πραγματικών περιπτώσεων χρήσης, ώστε να ενσωματώσετε την ανάγνωση barcode σε οποιαδήποτε ροή εργασίας βασισμένη σε Java με σιγουριά.

## Γρήγορες απαντήσεις
- **Τι σημαίνει “read QR code java”;** Σημαίνει τη χρήση της Java (μέσω GroupDocs.Parser) για τον εντοπισμό και την αποκωδικοποίηση κωδίκων QR ενσωματωμένων σε αρχεία PDF.  
- **Χρειάζομαι άδεια;** Μια προσωρινή άδεια λειτουργεί για αξιολόγηση· απαιτείται πλήρης άδεια για παραγωγή.  
- **Ποιοι τύποι barcode υποστηρίζονται;** Πάνω από 30 κοινά 1D και 2D φορμάτ, συμπεριλαμβανομένων QR, Code‑128, DataMatrix και UPC.  
- **Μπορώ να εξάγω barcode από συγκεκριμένη σελίδα;** Ναι—το GroupDocs.Parser σας επιτρέπει να στοχεύσετε μεμονωμένες σελίδες ή ορθογώνιες περιοχές.  
- **Η βιβλιοθήκη είναι συμβατή με Java 8+;** Απόλυτα, λειτουργεί με Java 8 και νεότερα runtime.  
- **Πόσο γρήγορη είναι η εξαγωγή σε μεγάλα PDF;** Ο περιορισμός της αναζήτησης σε μία σελίδα και σε καθορισμένη περιοχή μπορεί να μειώσει το χρόνο επεξεργασίας έως και 70 % σε σύγκριση με τη σάρωση ολόκληρου του εγγράφου.

## Τι είναι το read QR code java;
`Read QR code java` είναι η διαδικασία προγραμματιστικής σάρωσης ενός εγγράφου PDF με κώδικα Java, εντοπισμού συμβόλων QR‑code και αποκωδικοποίησης των δεδομένων που περιέχουν. Το GroupDocs.Parser αφαιρεί τη χαμηλού επιπέδου διαχείριση εικόνας, ώστε να εστιάσετε στη λογική της επιχείρησης αντί στις λεπτομέρειες OCR.

## Γιατί να χρησιμοποιήσετε το GroupDocs.Parser για εξαγωγή barcode;
Το GroupDocs.Parser υποστηρίζει **πάνω από 50 μορφές εισόδου και εξόδου** και μπορεί να επεξεργαστεί PDF εκατοντάδων σελίδων χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη. Η καθαρά‑Java μηχανή του εξαλείφει την ανάγκη για εγγενείς εξαρτήσεις, και η ενσωματωμένη φιλτράρισμα περιοχής σελίδας μειώνει τη χρήση CPU έως και 2× σε μεγάλα έγγραφα. Αυτά τα ποσοτικά οφέλη το καθιστούν αξιόπιστη επιλογή για επιχειρησιακές εφαρμογές Java.

## Προαπαιτούμενα
- Java Development Kit (JDK) 8 ή νεότερο.  
- Maven ή Gradle για διαχείριση εξαρτήσεων.  
- Έγκυρη άδεια GroupDocs.Parser for Java (προσωρινή άδεια λειτουργεί για αξιολόγηση).

## Ανάγνωση QR code από συγκεκριμένη σελίδα PDF
Φορτώστε το PDF με μια παρουσία `Parser`, διαμορφώστε `BarcodeOptions` ώστε να δείχνει στη ζητούμενη σελίδα (και προαιρετικά σε ορθογώνιο `PageArea`), στη συνέχεια καλέστε `extractBarcodes`. Η μέθοδος επιστρέφει μια συλλογή αντικειμένων barcode που περιλαμβάνουν την αποκωδικοποιημένη τιμή QR‑code, τον τύπο και τη θέση—επιτρέποντάς σας να επεξεργαστείτε ή να αποθηκεύσετε τα δεδομένα σε λίγες μόνο γραμμές Java.

### Βήμα 1: προσθέστε το GroupDocs.Parser στο έργο σας
**Η βιβλιοθήκη `Parser` παρέχει το βασικό API για ανάγνωση PDF και εξαγωγή barcode.** Προσθέστε την εξάρτηση Maven (ή το ισοδύναμο απόσπασμα Gradle) στο `pom.xml` ώστε οι κλάσεις να είναι διαθέσιμες στο classpath.

### Βήμα 2: φορτώστε το έγγραφο PDF
**Η κλάση `Parser` αντιπροσωπεύει ένα μοναδικό αρχείο PDF στη μνήμη.** Δημιουργήστε μια παρουσία, περνώντας τη διαδρομή του αρχείου και, εάν χρειάζεται, έναν κωδικό πρόσβασης μέσω `LoadOptions`. Αυτό το βήμα προετοιμάζει το έγγραφο για όλες τις επόμενες λειτουργίες.

### Βήμα 3: διαμορφώστε το `BarcodeOptions`
**Το `BarcodeOptions` ορίζει τι και πού θα σαρωθεί.** Ορίστε την ιδιότητα `pageNumber` στην ακριβή σελίδα που θέλετε να αναλύσετε. Εάν γνωρίζετε ότι το barcode εμφανίζεται σε συγκεκριμένη περιοχή, ορίστε επίσης το ορθογώνιο `pageArea` (x, y, width, height) για να περιορίσετε την περιοχή αναζήτησης και να βελτιώσετε την απόδοση.

### Βήμα 4: εκτελέστε την εξαγωγή
Η μέθοδος `extractBarcodes` σαρώει τις διαμορφωμένες σελίδες και επιστρέφει μια συλλογή εντοπισμένων barcode. Καλέστε `extractBarcodes(barcodeOptions)`. Η μέθοδος επεξεργάζεται την επιλεγμένη σελίδα, την rasterises εσωτερικά, και επιστρέφει ένα `List<Barcode>` όπου κάθε στοιχείο περιέχει:
- `value` – η αποκωδικοποιημένη συμβολοσειρά,
- `type` – η συμβολική μορφή barcode (π.χ., QR, CODE_128),
- `rectangle` – οι συντεταγμένες τοποθεσίας στη σελίδα.

### Βήμα 5: επεξεργασία των αποτελεσμάτων
Περιηγηθείτε στη λίστα που επιστράφηκε, καταγράψτε την τιμή κάθε barcode, ή σειριοποιήστε τη συλλογή σε JSON/XML για downstream συστήματα. Επειδή το API επιστρέφει απλά αντικείμενα Java, μπορείτε να χρησιμοποιήσετε οποιαδήποτε βιβλιοθήκη JSON όπως Jackson ή Gson χωρίς επιπλέον βήματα μετατροπής.

> **Pro tip:** Όταν εξάγετε QR codes από πολλά μεγάλα PDF, επαναχρησιμοποιήστε μια ενιαία παρουσία `Parser` σε όλα τα αρχεία και επεξεργαστείτε τις σελίδες σε parallel streams. Αυτό μειώνει το κόστος δημιουργίας αντικειμένων και μπορεί να αυξήσει το throughput έως και 2× σε multi‑core servers.

## Πώς το GroupDocs.Parser ανιχνεύει QR codes;
Το GroupDocs.Parser rasterises κάθε σελίδα PDF σε bitmap, στη συνέχεια εκτελεί μια υψηλής απόδοσης μηχανή αναγνώρισης barcode που αξιολογεί πάνω από 30 συμβολές παράλληλα. Η μηχανή εφαρμόζει προσαρμοστική κατωφλίωση και ανίχνευση άκρων για μέγιστη ακρίβεια ακόμη και σε χαμηλής ανάλυσης σάρωση. Υποστηρίζει επίσης πολυνηματική επεξεργασία, η οποία μπορεί να βελτιώσει περαιτέρω την απόδοση σε συστήματα πολλαπλών πυρήνων.

## Ποιοι τύποι φορμάτ υποστηρίζονται για εξαγωγή;
Το GroupDocs.Parser υποστηρίζει **πάνω από 30 τύπους 1D και 2D barcode**, συμπεριλαμβανομένων QR, DataMatrix, PDF417, Code‑128, EAN‑13, UPC‑A και Aztec. Η βιβλιοθήκη εναλλάσσει αυτόματα στον βέλτιστο αλγόριθμο αποκωδικοποίησης για κάθε φορμάτ, παρέχοντας ποσοστά ανίχνευσης άνω του 98 % σε τυπικές σαρώσεις. Επιπλέον, το API μπορεί να επιστρέψει βαθμολογίες εμπιστοσύνης για κάθε ανίχνευση, βοηθώντας σας να φιλτράρετε χαμηλής ποιότητας αναγνώσεις.

## Συνηθισμένα προβλήματα και λύσεις
- **Δεν εντοπίζονται barcode:** Επαληθεύστε ότι το PDF δεν είναι κρυπτογραφημένο· εάν είναι, παρέχετε τον κωδικό πρόσβασης στο `LoadOptions`.  
- **Λανθασμένη ανίχνευση φορμάτ:** Ορίστε ρητά `BarcodeOptions.setBarcodeTypes(Arrays.asList(BarcodeType.QR))` για να εστιάσετε τη μηχανή μόνο σε QR codes.  
- **Σημεία συμφόρησης στην απόδοση σε μεγάλα PDF:** Περιορίστε την εξαγωγή στον απαιτούμενο `pageNumber` και, όταν είναι δυνατόν, ορίστε `pageArea`. Αυτό αποφεύγει τη φόρτωση ολόκληρου του εγγράφου στη μνήμη και μπορεί να μειώσει το χρόνο επεξεργασίας από λεπτά σε δευτερόλεπτα.  
- **Σάρωση σαρωμένου εγγράφου:** Το GroupDocs.Parser rasterises αυτόματα τις σαρωμένες σελίδες, οπότε δεν απαιτείται επιπλέον βήμα μετατροπής.

## Συχνές ερωτήσεις

**Ε: Μπορώ να εξάγω barcode από PDF με κωδικό πρόσβασης;**  
Α: Ναι. Περνάτε τον κωδικό πρόσβασης στον κατασκευαστή `Parser` ή στο αντικείμενο `LoadOptions` πριν την εξαγωγή.

**Ε: Ποιοι τύποι barcode δεν υποστηρίζονται;**  
Α: Οι περισσότερες τυπικές 1D/2D barcode υποστηρίζονται· πολύ σπάνια ιδιόκτητα φορμάτ μπορεί να απαιτούν προσαρμοσμένη διαχείριση.

**Ε: Πρέπει να μετατρέψω το PDF σε εικόνες πρώτα;**  
Α: Όχι. Το GroupDocs.Parser διαβάζει το PDF απευθείας και πραγματοποιεί εσωτερική rasterisation μόνο όταν είναι απαραίτητο.

**Ε: Πώς περιορίζω την εξαγωγή σε μία σελίδα;**  
Α: Χρησιμοποιήστε την ιδιότητα `pageNumber` στο `BarcodeOptions` για να στοχεύσετε τη ζητούμενη σελίδα.

**Ε: Υπάρχει τρόπος εξαγωγής των barcode σε JSON;**  
Α: Ναι—μετά την εξαγωγή, μπορείτε να σειριοποιήσετε τα αντικείμενα αποτελέσματος με οποιαδήποτε βιβλιοθήκη JSON (π.χ., Jackson ή Gson).

**Ε: Τι γίνεται αν χρειαστεί να διαβάσω QR code java από σαρωμένο έγγραφο;**  
Α: Το GroupDocs.Parser rasterises αυτόματα κάθε σελίδα, ώστε μπορείτε **να διαβάσετε QR code java** από σαρωμένα PDF χωρίς επιπλέον βήματα μετατροπής.

**Ε: Πώς μπορώ να βελτιώσω την ταχύτητα ανίχνευσης όταν εξάγω QR code java από πολλές σελίδες;**  
Α: Περιορίστε την περιοχή αναζήτησης με `pageArea`, περιορίστε τα φορμάτ μέσω `BarcodeOptions`, και επεξεργαστείτε τις σελίδες σε parallel streams.

## Διαθέσιμοι οδηγοί

- [Check Java barcode support with GroupDocs.Parser: a comprehensive guide](./java-barcode-support-check-groupdocs-parser/)
- [Efficient Java PDF barcode extraction and XML export using GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Extract barcodes from documents using GroupDocs.Parser for Java](./extract-barcodes-groupdocs-parser-java/)
- [Extract barcodes from PDFs using GroupDocs.Parser for Java | step‑by‑step guide](./extract-barcode-pdf-groupdocs-parser-java/)
- [Master Java barcode parsing with GroupDocs.Parser: a comprehensive guide](./java-barcode-parsing-groupdocs-parser-guide/)

## Πρόσθετοι πόροι

- [GroupDocs.Parser for Java documentation](https://docs.groupdocs.com/parser/java/)
- [GroupDocs.Parser for Java API reference](https://reference.groupdocs.com/parser/java/)
- [Download GroupDocs.Parser for Java](https://releases.groupdocs.com/parser/java/)
- [GroupDocs.Parser forum](https://forum.groupdocs.com/c/parser)
- [Free support](https://forum.groupdocs.com/)
- [Temporary license](https://purchase.groupdocs.com/temporary-license/)

## Αναφορές

- [Check Java barcode support with GroupDocs.Parser: a comprehensive guide](./java-barcode-support-check-groupdocs-parser/)
- [Efficient Java PDF barcode extraction and XML export using GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Extract barcodes from documents using GroupDocs.Parser for Java](./extract-barcodes-groupdocs-parser-java/)
- [Extract barcodes from PDFs using GroupDocs.Parser for Java | step‑by‑step guide](./extract-barcode-pdf-groupdocs-parser-java/)
- [Master Java barcode parsing with GroupDocs.Parser: a comprehensive guide](./java-barcode-parsing-groupdocs-parser-guide/)
- [GroupDocs.Parser for Java Documentation](https://docs.groupdocs.com/parser/java/)
- [GroupDocs.Parser for Java API Reference](https://reference.groupdocs.com/parser/java/)
- [Download GroupDocs.Parser for Java](https://releases.groupdocs.com/parser/java/)
- [GroupDocs.Parser Forum](https://forum.groupdocs.com/c/parser)
- [Free Support](https://forum.groupdocs.com/)
- [Temporary License](https://purchase.groupdocs.com/temporary-license/)

## Σχετικά tutorials

- [Check Barcode Support Java with GroupDocs.Parser - A Comprehensive Guide](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [How to Load PDF from URL with GroupDocs.Parser for Java](/parser/java/document-loading/)
- [java pdf text extraction with GroupDocs.Parser – Complete Guide](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)

---

**Τελευταία ενημέρωση:** 2026-12-11  
**Δοκιμασμένο με:** GroupDocs.Parser for Java 23.12  
**Συγγραφέας:** GroupDocs  

## Σχετικά tutorials

- [Check Barcode Support Java with GroupDocs.Parser - A Comprehensive Guide](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [How to Load PDF from URL with GroupDocs.Parser for Java](/parser/java/document-loading/)
- [java pdf text extraction with GroupDocs.Parser – Complete Guide](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)