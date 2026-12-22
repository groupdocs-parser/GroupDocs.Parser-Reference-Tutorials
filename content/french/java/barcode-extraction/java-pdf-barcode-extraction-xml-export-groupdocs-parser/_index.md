---
date: '2026-12-22'
description: Apprenez à lire les codes QR à partir de PDF en Java en utilisant GroupDocs.Parser
  et à exporter les données du code-barres vers XML pour le traitement en aval.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Apprenez à lire les codes QR à partir de PDF en Java avec GroupDocs.Parser,
  puis à exporter les données décodées vers XML pour une intégration fluide avec les
  systèmes ERP ou d'analyse. (158 caractères)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Lire les codes QR à partir de PDF en Java avec GroupDocs.Parser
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
title: Comment lire les codes QR à partir de PDF en Java avec GroupDocs.Parser
type: docs
url: /fr/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Comment lire les codes QR à partir d'un PDF en Java avec GroupDocs.Parser

Dans les flux de travail modernes, **read QR codes from PDF** peuvent transformer un goulot d'étranglement de saisie manuelle en une chaîne entièrement automatisée. Que vous manipuliez des manifestes d'expédition, des reçus de vente au détail ou des catalogues de produits, extraire rapidement et de manière fiable les informations QR est essentiel pour les systèmes en aval tels que ERP, l'inventaire ou les plateformes d'analyse. Ce tutoriel vous guide à travers l'utilisation de **GroupDocs.Parser for Java** pour détecter les codes QR (et autres codes-barres) dans les PDF et exporter les résultats vers un fichier XML propre que vos services en aval peuvent consommer.

## Réponses rapides
- **What does GroupDocs.Parser for Java do?** Il lit les fichiers PDF et extrait des données structurées telles que les codes-barres, les tableaux et le texte.  
- **How to read QR codes from PDF?** Configurez `BarcodeOptions` avec le type QR et appelez `parser.getBarcodes()`.  
- **Can I read QR codes in Java?** Oui—définissez le type de code-barres sur `"QR"` dans les options.  
- **Do I need a license?** Un essai fonctionne pour les tests ; une licence commerciale est requise pour la production.  
- **What Java version is required?** Java 8 ou supérieur est recommandé.

## Qu'est-ce que « read QR from PDF » dans le contexte du traitement PDF ?
Lire les QR depuis un PDF signifie scanner chaque page à la recherche de graphiques encodés en QR, décoder les données intégrées et les renvoyer dans un format adapté aux programmes. GroupDocs.Parser abstrait l'analyse d'image de bas niveau, gérant la conversion d'image, la binarisation et la correction d'erreurs afin que les développeurs puissent se concentrer sur la logique métier plutôt que sur la manipulation de pixels.

## Pourquoi utiliser GroupDocs.Parser pour l'extraction de QR ?
GroupDocs.Parser prend en charge **plus de 30 formats d'entrée** et peut traiter des PDF jusqu'à **500 Mo** sans charger le fichier complet en mémoire, offrant des résultats haute précision même sur des scans basse résolution. Vous pouvez choisir `QualityMode.Low` pour la rapidité ou `QualityMode.High` pour une précision maximale, et la même API fonctionne pour les PDF, les images et les documents Office, éliminant le besoin de plusieurs bibliothèques.

## Prérequis
- **GroupDocs.Parser for Java** (version 25.5 ou plus tard).  
- Maven ou téléchargement manuel du JAR.  
- Environnement de développement Java 8+ (IntelliJ IDEA, Eclipse, ou tout éditeur).  

## Configuration de GroupDocs.Parser pour Java
### Utilisation de Maven
Ajoutez le dépôt GroupDocs et la dépendance à votre `pom.xml` :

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

### Téléchargement direct
Alternativement, téléchargez le dernier JAR depuis [GroupDocs.Parser for Java releases](https://releases.groupdocs.com/parser/java/).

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

#### Étapes d'acquisition de licence
- **Free trial:** essai de 30 jours avec l'ensemble complet des fonctionnalités.  
- **Temporary license:** demandez une clé temporaire pour une évaluation prolongée via la [Temporary license application](https://purchase.groupdocs.com/temporary-license/).  
- **Purchase:** obtenez une licence commerciale pour les déploiements en production.

### Initialisation et configuration de base
`Parser` est la classe principale de GroupDocs.Parser qui représente un document et fournit des méthodes pour extraire du contenu tel que du texte, des tableaux et des codes-barres.

Créez une instance `Parser` qui pointe vers le PDF que vous souhaitez analyser :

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

## Comment lire les codes QR dans les PDF Java en utilisant GroupDocs.Parser
Chargez le PDF, configurez les options spécifiques au QR, invoquez la méthode d'extraction, puis exportez les résultats vers XML. Ce flux de bout en bout vous permet d'intégrer les données QR dans n'importe quel service Java en aval avec seulement quelques lignes de code.

### Étape 1 : vérifier la prise en charge des codes-barres
Avant de tenter l'extraction, confirmez que le format du document prend en charge le scan des codes-barres :

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Explication :* Cette vérification empêche les erreurs d'exécution sur les types de fichiers non pris en charge.

### Étape 2 : configurer les options de code-barres (read QR codes Java)
`BarcodeOptions` est un objet de configuration qui vous permet de spécifier quelles symbologies de code-barres détecter, de définir le mode de qualité du scan, et d'ajuster finement des paramètres tels que les seuils de détection, assurant des performances optimales pour les QR ciblés.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Explication :* `QualityMode.Low` accélère le traitement ; passez à `High` si vous avez besoin d'une précision supplémentaire. L'argument `"QR"` indique au moteur de rechercher uniquement les codes-barres de type QR.

### Étape 3 : extraire les données QR
`parser.getBarcodes(options)` analyse le document en utilisant les `BarcodeOptions` fournies et renvoie une collection d'objets `PageBarcodeArea`, chacun encapsulant la valeur QR décodée, le numéro de page et les coordonnées exactes du code-barres sur la page, permettant une gestion précise en aval.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Explication :* `parser.getBarcodes` renvoie une collection itérable d'objets `PageBarcodeArea`, chacun contenant la valeur QR décodée et son emplacement sur la page.

## Exportation des données extraites vers XML
### Étape 4 : initialiser l'exportateur XML
`XmlExporter` est une classe utilitaire qui transforme une collection d'objets code-barres en un document XML bien structuré, générant automatiquement des éléments pour chaque code-barres avec des attributs pour l'index de page, la position et la valeur décodée, qui peuvent ensuite être enregistrés ou diffusés vers d'autres systèmes.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Explication :* Le `XmlExporter` gère la sérialisation des objets code-barres en XML standard, prêt pour l'intégration avec les systèmes ERP ou d'inventaire.

### Étape 5 : écrire le fichier XML
Enregistrez les informations QR extraites sur le disque :

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Explication :* Le `data.xml` résultant contient un élément `<Barcode>` par code QR, avec des attributs pour le numéro de page, les coordonnées et la valeur décodée.

## Applications pratiques
- **Gestion des stocks :** Auto‑remplissez les bases de données d'inventaire en lisant les tags QR sur les PDF d'expédition entrants.  
- **Visibilité de la chaîne d'approvisionnement :** Suivez les colis en temps réel en extrayant les identifiants QR intégrés aux documents logistiques.  
- **Reçus de vente au détail :** Récupérez les informations promotionnelles ou de garantie à partir des codes QR imprimés sur les reçus numériques.

## Considérations de performance
- **Gestion de la mémoire :** Pour les PDF très volumineux, traitez les pages en flux plutôt que de charger le fichier complet en mémoire.  
- **Sélection du QualityMode :** Utilisez `Low` pour le traitement en masse ; passez à `High` lorsque vous traitez des scans basse résolution.  
- **Mises à jour de la bibliothèque :** Gardez GroupDocs.Parser à jour pour bénéficier des dernières améliorations de performance et des corrections de bugs.

## Problèmes courants & dépannage
| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| Aucun code-barres retourné | Type de code-barres incorrect spécifié | Changez `"QR"` vers le type approprié (par ex., `"CODE_128"`). |
| Erreur de mémoire insuffisante sur les gros PDF | Document entier chargé en une fois | Traitez les pages individuellement ou augmentez la taille du tas JVM (`-Xmx2g`). |
| Fichier XML vide | `exportBarcodes` appelé avant l'extraction | Assurez-vous que `parser.getBarcodes(options)` renvoie des données avant l'exportation. |

## Questions fréquentes
**Q:** Peut‑je extraire des codes‑barres à partir de fichiers image avec GroupDocs.Parser ?  
**A:** Oui, la bibliothèque prend en charge l'extraction de codes‑barres à partir des formats d'image courants (PNG, JPEG, TIFF).

**Q:** Quels formats de codes‑barres sont reconnus ?  
**A:** QR, Code 39, Code 128, DataMatrix, PDF417, et bien d'autres. Consultez la documentation API pour la liste complète.

**Q:** Comment gérer les PDF protégés par mot de passe ?  
**A:** Transmettez le mot de passe au constructeur `Parser` : `new Parser(filePath, "password")`.

**Q:** La version d'essai suffit‑elle pour les tests en production ?  
**A:** L'essai offre toutes les fonctionnalités mais ajoute un filigrane aux données extraites. Pour la production, obtenez une licence commerciale.

**Q:** Que faire si mon PDF contient à la fois des QR et des codes‑barres linéaires ?  
**A:** Créez plusieurs instances `BarcodeOptions` ou passez un tableau de types pour scanner tous les formats nécessaires en une seule passe.

---

**Dernière mise à jour :** 2026-12-22  
**Testé avec :** GroupDocs.Parser 25.5  
**Auteur :** GroupDocs  

## Ressources
- [Documentation Java de GroupDocs.Parser](https://docs.groupdocs.com/parser/java/)
- [Référence API](https://reference.groupdocs.com/parser/java)
- [Télécharger GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [Dépôt GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Forum de support gratuit](https://forum.groupdocs.com/c/parser)

## Tutoriels associés
- [Extraire le code-barres PDF avec GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Comment charger un PDF depuis une URL avec GroupDocs.Parser pour Java](/parser/java/document-loading/)
- [Extraire les données de formulaire PDF avec GroupDocs.Parser en Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)