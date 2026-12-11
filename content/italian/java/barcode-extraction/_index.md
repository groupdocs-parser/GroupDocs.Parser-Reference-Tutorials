---
date: 2026-12-11
description: Come leggere il codice QR da una pagina PDF usando GroupDocs.Parser.
  Scopri l'estrazione di codici a barre Java, i formati supportati e le migliori pratiche.
images:
- /java/barcode-extraction/og-image.png
keywords:
- how to read qr code
- read barcode pdf java
- GroupDocs.Parser barcode extraction
- Java PDF barcode reader
lastmod: 2026-12-11
og_description: Come leggere il codice QR da una pagina PDF usando GroupDocs.Parser.
  Scopri l'estrazione di codici a barre Java, i formati supportati e i consigli sulle
  prestazioni.
og_image_alt: Guide showing how to read QR code from a PDF page using GroupDocs.Parser
og_title: Come leggere il codice QR da una pagina PDF con GroupDocs.Parser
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
title: Come leggere il codice QR da una pagina PDF con GroupDocs.Parser
type: docs
url: /it/java/barcode-extraction/
weight: 10
---

# Come leggere il codice QR da una pagina PDF con GroupDocs.Parser

In questa guida completa imparerai **come leggere il codice QR** da una singola pagina PDF usando Java e GroupDocs.Parser. Il tutorial ti guida attraverso la configurazione della libreria, la selezione di una pagina o di una regione specifica e l'estrazione del valore decodificato in poche righe di codice. Otterrai anche consigli per l'ottimizzazione delle prestazioni, la risoluzione dei problemi comuni e esempi di casi d'uso reali, così da poter integrare la lettura dei codici a barre in qualsiasi flusso di lavoro basato su Java con sicurezza.

## Risposte rapide
- **Cosa significa “read QR code java”?** Significa usare Java (tramite GroupDocs.Parser) per individuare e decodificare i codici QR incorporati nei file PDF.  
- **Ho bisogno di una licenza?** Una licenza temporanea è sufficiente per la valutazione; è necessaria una licenza completa per la produzione.  
- **Quali formati di codice a barre sono supportati?** Oltre 30 formati 1D e 2D comuni, tra cui QR, Code‑128, DataMatrix e UPC.  
- **Posso estrarre i codici a barre da una pagina specifica?** Sì—GroupDocs.Parser consente di mirare a pagine individuali o a regioni rettangolari.  
- **La libreria è compatibile con Java 8+?** Assolutamente, funziona con Java 8 e versioni runtime più recenti.  
- **Quanto è veloce l'estrazione su PDF di grandi dimensioni?** Limitare la ricerca a una singola pagina e a un'area definita può ridurre il tempo di elaborazione fino al 70 % rispetto alla scansione dell'intero documento.

## Cos'è read QR code java?
`Read QR code java` è il processo di scansione programmata di un documento PDF con codice Java, rilevando i simboli QR‑code e decodificando i dati che contengono. GroupDocs.Parser astrae la gestione delle immagini a basso livello, così puoi concentrarti sulla logica di business invece che sulle complessità dell'OCR.

## Perché usare GroupDocs.Parser per l'estrazione di codici a barre?
GroupDocs.Parser supporta **oltre 50 formati di input e output** e può elaborare PDF con centinaia di pagine senza caricare l'intero file in memoria. Il suo motore pure‑Java elimina la necessità di dipendenze native, e il filtro integrato per l'area della pagina riduce l'uso della CPU fino a 2× su documenti di grandi dimensioni. Questi vantaggi quantificati lo rendono una scelta affidabile per applicazioni Java di livello enterprise.

## Prerequisiti
- Java Development Kit (JDK) 8 o successivo.  
- Maven o Gradle per la gestione delle dipendenze.  
- Una licenza valida di GroupDocs.Parser per Java (una licenza temporanea è sufficiente per la valutazione).

## Lettura del codice QR da una pagina PDF specifica
Carica il PDF con un'istanza `Parser`, configura `BarcodeOptions` per puntare alla pagina desiderata (e opzionalmente a un'area rettangolare `PageArea`), quindi chiama `extractBarcodes`. Il metodo restituisce una collezione di oggetti barcode che includono il valore decodificato del codice QR, il tipo e la posizione—consentendoti di elaborare o memorizzare i dati in poche righe di Java.

### Passo 1: aggiungi GroupDocs.Parser al tuo progetto
**La libreria `Parser` fornisce l'API principale per leggere PDF ed estrarre codici a barre.** Aggiungi la dipendenza Maven (o lo snippet Gradle equivalente) al tuo `pom.xml` affinché le classi siano disponibili nel classpath.

### Passo 2: carica il documento PDF
**La classe `Parser` rappresenta un singolo file PDF in memoria.** Crea un'istanza, passando il percorso del file e, se necessario, una password tramite `LoadOptions`. Questo passaggio prepara il documento per tutte le operazioni successive.

### Passo 3: configura `BarcodeOptions`
**`BarcodeOptions` definisce cosa e dove scansionare.** Imposta la proprietà `pageNumber` sulla pagina esatta che desideri analizzare. Se sai che il codice a barre appare in una regione particolare, imposta anche il rettangolo `pageArea` (x, y, larghezza, altezza) per limitare l'area di ricerca e migliorare le prestazioni.

### Passo 4: esegui l'estrazione
Il metodo `extractBarcodes` scansiona le pagine configurate e restituisce una collezione di codici a barre rilevati. Chiama `extractBarcodes(barcodeOptions)`. Il metodo elabora la pagina selezionata, la rasterizza internamente e restituisce una `List<Barcode>` dove ogni elemento contiene:
- `value` – la stringa decodificata,
- `type` – la simbologia del codice a barre (ad es., QR, CODE_128),
- `rectangle` – le coordinate di posizione sulla pagina.

### Passo 5: elabora i risultati
Itera sulla lista restituita, registra il valore di ciascun codice a barre o serializza la collezione in JSON/XML per i sistemi a valle. Poiché l'API restituisce oggetti Java semplici, puoi utilizzare qualsiasi libreria JSON come Jackson o Gson senza passaggi di conversione aggiuntivi.

> **Consiglio professionale:** Quando estrai codici QR da molti PDF di grandi dimensioni, riutilizza una singola istanza `Parser` tra i file e elabora le pagine con stream paralleli. Questo riduce l'overhead di creazione degli oggetti e può migliorare il throughput fino a 2× su server multicore.

## Come rileva GroupDocs.Parser i codici QR?
GroupDocs.Parser rasterizza ogni pagina PDF in una bitmap, quindi esegue un motore di riconoscimento di codici a barre ad alte prestazioni che valuta oltre 30 simbologie in parallelo. Il motore applica soglia adattiva e rilevamento dei bordi per massimizzare l'accuratezza della rilevazione anche su scansioni a bassa risoluzione. Supporta inoltre l'elaborazione multithread, che può migliorare ulteriormente le prestazioni su sistemi multicore.

## Quali formati sono supportati per l'estrazione?
GroupDocs.Parser supporta **oltre 30 tipi di codici a barre 1D e 2D**, tra cui QR, DataMatrix, PDF417, Code‑128, EAN‑13, UPC‑A e Aztec. La libreria passa automaticamente all'algoritmo di decodifica ottimale per ogni formato, offrendo tassi di rilevazione superiori al 98 % su scansioni di qualità standard. Inoltre, l'API può restituire punteggi di confidenza per ogni rilevazione, aiutandoti a filtrare letture di bassa qualità.

## Problemi comuni e soluzioni
- **Nessun codice a barre rilevato:** Verifica che il PDF non sia crittografato; se lo è, fornisci la password in `LoadOptions`.  
- **Rilevamento del formato errato:** Imposta esplicitamente `BarcodeOptions.setBarcodeTypes(Arrays.asList(BarcodeType.QR))` per focalizzare il motore solo sui codici QR.  
- **Colli di bottiglia delle prestazioni su PDF di grandi dimensioni:** Limita l'estrazione al `pageNumber` richiesto e, quando possibile, definisci un `pageArea`. Questo evita di caricare l'intero documento in memoria e può ridurre il tempo di elaborazione da minuti a secondi.  
- **Scansione di un documento scansionato:** GroupDocs.Parser rasterizza automaticamente le pagine scansionate, quindi non è necessario alcun passaggio di conversione aggiuntivo.

## Domande frequenti

**Q: Posso estrarre i codici a barre da PDF protetti da password?**  
A: Sì. Passa la password al costruttore `Parser` o all'oggetto `LoadOptions` prima dell'estrazione.

**Q: Quali tipi di codice a barre non sono supportati?**  
A: La maggior parte dei codici a barre 1D/2D standard è supportata; formati proprietari molto rari potrebbero richiedere una gestione personalizzata.

**Q: Devo convertire prima il PDF in immagini?**  
A: No. GroupDocs.Parser legge direttamente il PDF ed esegue la rasterizzazione interna solo quando necessario.

**Q: Come limitare l'estrazione a una singola pagina?**  
A: Usa la proprietà `pageNumber` in `BarcodeOptions` per mirare alla pagina desiderata.

**Q: Esiste un modo per esportare i codici a barre estratti in JSON?**  
A: Sì—dopo l'estrazione, puoi serializzare gli oggetti risultato con qualsiasi libreria JSON (ad es., Jackson o Gson).

**Q: Cosa succede se devo leggere QR code java da un documento scansionato?**  
A: GroupDocs.Parser rasterizza automaticamente ogni pagina, così puoi **read QR code java** da PDF scansionati senza passaggi di conversione aggiuntivi.

**Q: Come posso migliorare la velocità di rilevazione quando estraggo QR code java da molte pagine?**  
A: Limita l'area di ricerca con `pageArea`, restringi i formati tramite `BarcodeOptions` e elabora le pagine con stream paralleli.

## Tutorial disponibili

- [Verifica il supporto dei codici a barre Java con GroupDocs.Parser: una guida completa](./java-barcode-support-check-groupdocs-parser/)
- [Estrazione efficiente di codici a barre PDF Java e esportazione XML usando GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Estrai codici a barre dai documenti usando GroupDocs.Parser per Java](./extract-barcodes-groupdocs-parser-java/)
- [Estrai codici a barre da PDF usando GroupDocs.Parser per Java | guida passo‑passo](./extract-barcode-pdf-groupdocs-parser-java/)
- [Padroneggia l'analisi dei codici a barre Java con GroupDocs.Parser: una guida completa](./java-barcode-parsing-groupdocs-parser-guide/)

## Risorse aggiuntive

- [Documentazione di GroupDocs.Parser per Java](https://docs.groupdocs.com/parser/java/)
- [Riferimento API di GroupDocs.Parser per Java](https://reference.groupdocs.com/parser/java/)
- [Download di GroupDocs.Parser per Java](https://releases.groupdocs.com/parser/java/)
- [Forum di GroupDocs.Parser](https://forum.groupdocs.com/c/parser)
- [Supporto gratuito](https://forum.groupdocs.com/)
- [Licenza temporanea](https://purchase.groupdocs.com/temporary-license/)

## Riferimenti

- [Verifica il supporto dei codici a barre Java con GroupDocs.Parser: una guida completa](./java-barcode-support-check-groupdocs-parser/)
- [Estrazione efficiente di codici a barre PDF Java e esportazione XML usando GroupDocs.Parser](./java-pdf-barcode-extraction-xml-export-groupdocs-parser/)
- [Estrai codici a barre dai documenti usando GroupDocs.Parser per Java](./extract-barcodes-groupdocs-parser-java/)
- [Estrai codici a barre da PDF usando GroupDocs.Parser per Java | guida passo‑passo](./extract-barcode-pdf-groupdocs-parser-java/)
- [Padroneggia l'analisi dei codici a barre Java con GroupDocs.Parser: una guida completa](./java-barcode-parsing-groupdocs-parser-guide/)
- [Documentazione di GroupDocs.Parser per Java](https://docs.groupdocs.com/parser/java/)
- [Riferimento API di GroupDocs.Parser per Java](https://reference.groupdocs.com/parser/java/)
- [Download di GroupDocs.Parser per Java](https://releases.groupdocs.com/parser/java/)
- [Forum di GroupDocs.Parser](https://forum.groupdocs.com/c/parser)
- [Supporto gratuito](https://forum.groupdocs.com/)
- [Licenza temporanea](https://purchase.groupdocs.com/temporary-license/)

## Tutorial correlati

- [Verifica il supporto dei codici a barre Java con GroupDocs.Parser - Guida completa](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [Come caricare PDF da URL con GroupDocs.Parser per Java](/parser/java/document-loading/)
- [Estrazione testo PDF Java con GroupDocs.Parser – Guida completa](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)

---

**Ultimo aggiornamento:** 2026-12-11  
**Testato con:** GroupDocs.Parser per Java 23.12  
**Autore:** GroupDocs  

## Tutorial correlati

- [Verifica il supporto dei codici a barre Java con GroupDocs.Parser - Guida completa](/parser/java/barcode-extraction/java-barcode-support-check-groupdocs-parser/)
- [Come caricare PDF da URL con GroupDocs.Parser per Java](/parser/java/document-loading/)
- [Estrazione testo PDF Java con GroupDocs.Parser – Guida completa](/parser/java/text-extraction/java-pdf-parsing-groupdocs-parser-guide/)