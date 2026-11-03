```mermaid
classDiagram
direction LR


namespace Loaders {

    class Loader {
        <<abstract class>>
        load()
    }

    class CSVLoader {
        path :: str
    }

    class DbLoader {
        db_url
        engine
        table
        tablecols
    }

    class EmailDbLoader {
    }

    class TranscriptDbLoader {
    }

}

namespace Corpora {

    class CorpusComponent {
        <<abstract class>>
        documents
        documents_untokenized
        timestamps
        load()
        build_stopwords()
        preprocess_docs()
        frame()
    }

    class Corpus {
        loader :: Loader
        preprocessor :: Preprocessor
        min_tokens :: int
    }

    class CorpusComposite {
        corpora :: list[CorpusComponent]
    }

}

namespace Preprocessing {

    class Preprocessor {
        <<abstract class>>
        clean_text()
        lemmatize()
    }

    class EmailPreprocessor {
    }

    class TranscriptPreprocessor {
    }

}

CorpusComponent <|-- Corpus
CorpusComponent <|-- CorpusComposite
CorpusComposite o-- "1..*" CorpusComponent

Corpus *-- Loader
Corpus *-- Preprocessor

Loader <|-- CSVLoader
Loader <|-- DbLoader
DbLoader <|-- EmailDbLoader
DbLoader <|-- TranscriptDbLoader

Preprocessor <|-- EmailPreprocessor
Preprocessor <|-- TranscriptPreprocessor


```
