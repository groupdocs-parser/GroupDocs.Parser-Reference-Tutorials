---
date: '2026-12-22'
description: Узнайте, как считывать QR‑коды из PDF в Java с использованием GroupDocs.Parser
  и экспортировать данные штрихкода в XML для последующей обработки.
images:
- /java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/og-image.png
keywords:
- read qr codes from pdf
- extract qr codes java
- how to extract qr from pdf
- parse qr codes java
lastmod: '2026-12-22'
og_description: Узнайте, как считывать QR‑коды из PDF в Java с GroupDocs.Parser, а
  затем экспортировать декодированные данные в XML для бесшовной интеграции с ERP
  или аналитическими системами. (158 characters)
og_image_alt: Guide showing Java code that extracts QR codes from PDF files with GroupDocs.Parser
  and saves results as XML
og_title: Считывание QR‑кодов из PDF в Java с GroupDocs.Parser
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
title: Как считывать QR‑коды из PDF в Java с помощью GroupDocs.Parser
type: docs
url: /ru/java/barcode-extraction/java-pdf-barcode-extraction-xml-export-groupdocs-parser/
weight: 1
---

# Как считывать QR‑коды из PDF в Java с помощью GroupDocs.Parser

В современных бизнес‑процессах **чтение QR‑кодов из PDF** файлов может превратить узкое место ручного ввода данных в полностью автоматизированный конвейер. Независимо от того, работаете ли вы с транспортными накладными, розничными чеками или каталогами продукции, быстрое и надёжное извлечение QR‑информации необходимо для downstream‑систем, таких как ERP, инвентарь или аналитические платформы. В этом руководстве мы покажем, как использовать **GroupDocs.Parser for Java** для обнаружения QR‑кодов (и других штрихкодов) в PDF и экспорта результатов в чистый XML‑файл, который могут потреблять ваши downstream‑службы.

## Быстрые ответы
- **Что делает GroupDocs.Parser for Java?** Он читает PDF‑файлы и извлекает структурированные данные, такие как штрихкоды, таблицы и текст.  
- **Как считывать QR‑коды из PDF?** Настройте `BarcodeOptions` с типом QR и вызовите `parser.getBarcodes()`.  
- **Могу ли я считывать QR‑коды в Java?** Да — установите тип штрихкода `"QR"` в параметрах.  
- **Нужна ли лицензия?** Пробная версия подходит для тестирования; для продакшна требуется коммерческая лицензия.  
- **Какая версия Java требуется?** Рекомендуется Java 8 или новее.

## Что означает «чтение QR из PDF» в контексте обработки PDF?
Чтение QR из PDF означает сканирование каждой страницы в поисках графики, закодированной QR, декодирование встроенных данных и возврат их в удобном для программы формате. GroupDocs.Parser абстрагирует низкоуровневый анализ изображений, обрабатывая конвертацию изображений, бинаризацию и коррекцию ошибок, чтобы разработчики могли сосредоточиться на бизнес‑логике, а не на работе с пикселями.

## Почему использовать GroupDocs.Parser для извлечения QR?
GroupDocs.Parser поддерживает **более 30 форматов ввода** и может обрабатывать PDF до **500 МБ** без загрузки всего файла в память, обеспечивая высокую точность даже при сканах низкого разрешения. Вы можете выбрать `QualityMode.Low` для скорости или `QualityMode.High` для максимальной точности, и тот же API работает с PDF, изображениями и документами Office, устраняя необходимость в нескольких библиотеках.

## Предварительные требования
- **GroupDocs.Parser for Java** (версия 25.5 или новее).  
- Maven или ручная загрузка JAR.  
- Среда разработки Java 8+ (IntelliJ IDEA, Eclipse или любой редактор).  

## Настройка GroupDocs.Parser для Java
### Использование Maven
Добавьте репозиторий GroupDocs и зависимость в ваш `pom.xml`:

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

### Прямая загрузка
В качестве альтернативы загрузите последнюю JAR с [выпусков GroupDocs.Parser для Java](https://releases.groupdocs.com/parser/java/).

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

#### Шаги получения лицензии
- **Бесплатная пробная версия:** 30‑дневный пробный период с полным набором функций.  
- **Временная лицензия:** запросите временный ключ для расширенной оценки через [заявку на временную лицензию](https://purchase.groupdocs.com/temporary-license/).  
- **Покупка:** получите коммерческую лицензию для продакшн‑развертываний.

### Базовая инициализация и настройка
`Parser` — основной класс в GroupDocs.Parser, представляющий документ и предоставляющий методы для извлечения содержимого, такого как текст, таблицы и штрихкоды.

Создайте экземпляр `Parser`, указывающий на PDF, который вы хотите проанализировать:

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

## Как считывать QR‑коды в PDF на Java с помощью GroupDocs.Parser
Загрузите PDF, настройте параметры, специфичные для QR, вызовите метод извлечения, а затем экспортируйте результаты в XML. Этот сквозной процесс позволяет интегрировать QR‑данные в любую downstream‑службу Java всего несколькими строками кода.

### Шаг 1: проверка поддержки штрихкодов
Перед попыткой извлечения убедитесь, что формат документа поддерживает сканирование штрихкодов:

```java
if (!parser.getFeatures().isBarcodes()) {
    System.out.println("Document does not support barcode extraction.");
    return; // Exit if the document does not support barcode extraction
}
```

*Объяснение:* Эта проверка предотвращает ошибки выполнения при неподдерживаемых типах файлов.

### Шаг 2: настройка параметров штрихкода (чтение QR‑кодов в Java)
`BarcodeOptions` — объект конфигурации, позволяющий указать, какие символьные наборы штрихкодов обнаруживать, установить режим качества сканирования и точно настроить параметры, такие как пороги обнаружения, обеспечивая оптимальную производительность для целевых QR‑кодов.

```java
import com.groupdocs.parser.options.BarcodeOptions;
import com.groupdocs.parser.options.QualityMode;

BarcodeOptions options = new BarcodeOptions(QualityMode.Low, QualityMode.Low, "QR");
```

*Объяснение:* `QualityMode.Low` ускоряет обработку; переключитесь на `High`, если нужна повышенная точность. Аргумент `"QR"` указывает движку искать только штрихкоды типа QR.

### Шаг 3: извлечение QR‑данных
`parser.getBarcodes(options)` сканирует документ с использованием предоставленных `BarcodeOptions` и возвращает коллекцию объектов `PageBarcodeArea`, каждый из которых содержит декодированное значение QR, номер страницы и точные координаты штрихкода на странице, позволяя точно обрабатывать их downstream.

```java
import com.groupdocs.parser.data.PageBarcodeArea;
import java.util.List;

Iterable<PageBarcodeArea> barcodes = parser.getBarcodes(options);
```

*Объяснение:* `parser.getBarcodes` возвращает итерируемую коллекцию объектов `PageBarcodeArea`, каждый из которых содержит декодированное значение QR и его расположение на странице.

## Экспорт извлечённых данных в XML
### Шаг 4: инициализация экспортёра XML
`XmlExporter` — вспомогательный класс, преобразующий коллекцию объектов штрихкода в хорошо структурированный XML‑документ, автоматически создающий элементы для каждого штрихкода с атрибутами индекса страницы, позиции и декодированного значения, которые затем можно сохранить или передать другим системам.

```java
import com.groupdocs.parser.export.XmlExporter;

XmlExporter exporter = new XmlExporter();
```

*Объяснение:* `XmlExporter` обрабатывает сериализацию объектов штрихкода в стандартный XML, готовый для интеграции с ERP или системами учёта.

### Шаг 5: запись XML‑файла
Сохраните извлечённую QR‑информацию на диск:

```java
exporter.exportBarcodes(barcodes, "YOUR_OUTPUT_DIRECTORY/data.xml");
```

*Объяснение:* Полученный `data.xml` содержит один элемент `<Barcode>` на каждый QR‑код, с атрибутами номера страницы, координат и декодированного значения.

## Практические применения
1. **Управление запасами:** Автоматическое заполнение баз данных запасов путём чтения QR‑меток на входящих PDF‑документах о поставках.  
2. **Прозрачность цепочки поставок:** Отслеживание посылок в реальном времени путём извлечения QR‑идентификаторов, встроенных в логистические документы.  
3. **Розничные чеки:** Получение рекламной или гарантийной информации из QR‑кодов, напечатанных на цифровых чеках.

## Соображения по производительности
- **Управление памятью:** Для очень больших PDF обрабатывайте страницы потоково, а не загружайте весь файл в память.  
- **Выбор QualityMode:** Используйте `Low` для массовой обработки; переключайтесь на `High`, когда работаете со сканами низкого разрешения.  
- **Обновления библиотеки:** Поддерживайте GroupDocs.Parser в актуальном состоянии, чтобы получать последние улучшения производительности и исправления ошибок.

## Распространённые проблемы и их устранение
| Симптом | Вероятная причина | Решение |
|---------|-------------------|--------|
| Штрихкоды не возвращаются | Указан неправильный тип штрихкода | Измените `"QR"` на соответствующий тип (например, `"CODE_128"`). |
| Ошибка Out‑of‑memory при больших PDF | Весь документ загружается сразу | Обрабатывайте страницы по отдельности или увеличьте размер кучи JVM (`-Xmx2g`). |
| Пустой XML‑файл | `exportBarcodes` вызван до извлечения | Убедитесь, что `parser.getBarcodes(options)` возвращает данные перед экспортом. |

## Часто задаваемые вопросы
**Q: Могу ли я извлекать штрихкоды из файлов изображений с помощью GroupDocs.Parser?**  
A: Да, библиотека поддерживает извлечение штрихкодов из распространённых форматов изображений (PNG, JPEG, TIFF).

**Q: Какие форматы штрихкодов распознаются?**  
A: QR, Code 39, Code 128, DataMatrix, PDF417 и многие другие. См. документацию API для полного списка.

**Q: Как обрабатывать PDF, защищённые паролем?**  
A: Передайте пароль в конструктор `Parser`: `new Parser(filePath, "password")`.

**Q: Достаточна ли пробная версия для тестирования в продакшн?**  
A: Пробная версия предоставляет полный набор функций, но добавляет водяной знак к извлечённым данным. Для продакшна приобретите коммерческую лицензию.

**Q: Что делать, если мой PDF содержит как QR, так и линейные штрихкоды?**  
A: Создайте несколько экземпляров `BarcodeOptions` или передайте массив типов для сканирования всех необходимых форматов за один проход.

---

**Последнее обновление:** 2026-12-22  
**Тестировано с:** GroupDocs.Parser 25.5  
**Автор:** GroupDocs  

## Ресурсы
- [Документация GroupDocs.Parser Java](https://docs.groupdocs.com/parser/java/)
- [Справочник API](https://reference.groupdocs.com/parser/java)
- [Скачать GroupDocs.Parser](https://releases.groupdocs.com/parser/java/)
- [Репозиторий GitHub](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)
- [Бесплатный форум поддержки](https://forum.groupdocs.com/c/parser)

## Связанные руководства
- [Извлечение штрихкода PDF GroupDocs Parser Java](/parser/java/barcode-extraction/extract-barcode-pdf-groupdocs-parser-java/)
- [Как загрузить PDF из URL с GroupDocs.Parser для Java](/parser/java/document-loading/)
- [Извлечение данных формы PDF с GroupDocs.Parser в Java](/parser/java/form-extraction/groupdocs-parser-java-pdf-form-extraction/)