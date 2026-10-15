```mermaid
classDiagram
direction LR

namespace Corpora[" "] {

    class CorpusComponent {
        <<abstract class>>
        documents :: generator[str]
        timestamps :: generator[pd.Timestamp]

        load()
        preprocess_docs()
    }

    class Corpus {
        <<CorpusComponent>>
        preprocessor :: Preprocessor
        loader :: Loader
        documents :: generator[str]
        timestamps :: generator[pd.Timestamp]

    }

    class CorpusComposite {
        <<CorpusComponent>>
        documents :: generator[str]
        timestamps :: generator[pd.Timestamp]
    }
}

CorpusComposite --|> CorpusComponent
Corpus --|> CorpusComponent
Corpus --o CorpusComposite

namespace Loaders[" "] {

    class Loader {
        <<abstract class>>
        load()
    }

    class CSVLoader {
        path :: str
    }

    class DbLoader {
        -engine
        table
    }

    class EmailDbLoader {
    }

    class TranscriptDbLoader {
    }

}

Loader <|-- CSVLoader
Loader <|-- DbLoader

DbLoader <|-- TranscriptDbLoader
DbLoader <|-- EmailDbLoader

Corpus *-- Loader
Corpus *-- Preprocessor

namespace Preprocessors[" "] {

    class Preprocessor {
        <<abstractclass>>

        validate_data()
        clean_text()
        lemmatize()
    }

    class EmailPreprocessor {
    }

    class TranscriptPreprocessor {
    }

}

EmailPreprocessor --|> Preprocessor
TranscriptPreprocessor --|> Preprocessor
```
