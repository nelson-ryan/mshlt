```mermaid
classDiagram
direction TD

namespace Microsoft {

    class MSExchange {}
    class MSGraph {}

}

namespace Database {

    class SQLServerDatabase {}
    class AzureDatabase {}

}

namespace Loaders {

    class Loader {
        <<abstract class>>
        load()
    }

    class CSVLoader {
        path :: str
    }

    class DatabaseLoader {
        -connection
        -cursor
    }

    %% class EmbeddingCache{
    %% }

    %% class VectorStore{
    %% }



}

namespace Corpora {

    class CorpusComponent {
        <<abstract class>>
        documents :: list[str]
        timestamps :: list[pd.Timestamp]
        load()
        build_stopwords()
        preprocess()
    }

    class Corpus {
        <<CorpusComponent>>
        preprocessor :: Preprocessor
        loader :: Loader
        documents :: list[str]
        timestamps :: list[pd.Timestamp]

        load() = Loader.retrieve_corpus()
        build_stopwords()
        preprocess()

    }

    class CorpusComposite {
        <<CorpusComponent>>
        build_stopwords()
        load()
        preprocess()
    }

}

namespace Preprocessing {

    class Preprocessor {
        <<abstractclass>>

        validate_data()
        build_stopwords()
        clean()
        lemmatize()
    }

    class EmailPreprocessor {
    }

    class TranscriptPreprocessor {
    }

}

Loader <|-- CSVLoader

CorpusComposite --|> CorpusComponent
Corpus --|> CorpusComponent
Corpus --* CorpusComposite

Corpus *-- Loader
Corpus *-- Preprocessor

CorpusComposite -- EmbeddingModel

EmailPreprocessor --|> Preprocessor
TranscriptPreprocessor --|> Preprocessor
%% EmbeddingCache o-- EmbeddingModel
%% EmbeddingCache -- DSATopic

%% VectorStore -- SQLServerDatabase
%% VectorStore -- AzureDatabase
%% VectorStore --o EmbeddingCache

namespace Model {

    class DSATopic {
        <<bertopic.BERTopic>>
        _cached_embeddings
        _cached_documents

        dsa_save_model()
        dsa_load_model()
        _dsa_make_topic_labels()
        dsa_plot_wordclouds()
        dsa_plot_heatmap()
        dsa_export_excel()
    }

    class BERTopic {
        <<bertopic.BERTopic>>
        fit_transform()
    }

    class VectorReduction {
        <<umap.UMAP>>
        n_neighbors = 5
        n_components = 5
        min_dist = 0.0
        metric = "cosine"
        random_state = 42
    }

    class Clustering {
        <<hdbscan.HDBSCAN>>
        min_cluster_size = 3
        min_samples = 1
        cluster_selection_epsilon = 0.1
        cluster_selection_method = "leaf"
        prediction_data = True
    }

    class EmbeddingModel {
        <<sentence_transformers.SentenceTransformer>>
        "all-MiniLM-L6-v2"
        encode(docs)
    }

    class Weighting {
        c-TF-IDF
    }

    class Tokenizer {
        <<sklearn.CountVectorizer>>
        stop_words : list
        ngram_range = "[1, 2]"
        min_df = 2
        max_features = 10000
    }

}

DSATopic --|> BERTopic
BERTopic o-- VectorReduction
BERTopic o-- EmbeddingModel
BERTopic o-- Clustering
BERTopic o-- Weighting
BERTopic o-- Tokenizer

AzureDatabase -- DatabaseLoader
SQLServerDatabase -- DatabaseLoader
DatabaseLoader --|> Loader

MSGraph -- MSExchange
MSGraph -- AzureDatabase
MSGraph -- SQLServerDatabase
```
