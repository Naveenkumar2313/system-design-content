# CS-057 — Hashtag Search Data Flows

## Post indexing

```mermaid
sequenceDiagram
    participant P as Post Service
    participant B as Broker
    participant E as Extractor
    participant N as Normalizer
    participant I as Indexer
    participant S as Search Engine
    P->>P: Store post and outbox
    P->>B: Post created event
    B-->>E: Post text
    E->>N: Raw hashtags
    N->>I: Canonical hashtag IDs
    I->>S: Add post to posting lists
    I-->>P: Index acknowledgement
```

## Search request

```mermaid
flowchart TD
    A[Search hashtag] --> B[Normalize exact/prefix]
    B --> C{Exact or prefix?}
    C -- Exact --> D[Resolve hashtag ID]
    C -- Prefix --> E[Autocomplete trie/index]
    D --> F[Open posting list]
    F --> G[Apply privacy/delete/moderation]
    G --> H[Rank recent/popular]
    H --> I[Hydrate posts and return cursor]
    E --> I
```

## Delete/reindex

```mermaid
sequenceDiagram
    participant P as Post Service
    participant B as Broker
    participant I as Indexer
    participant S as Search Engine
    P->>B: Post deleted/edited
    B-->>I: Change event
    I->>S: Remove old hashtag postings
    I->>S: Insert added hashtag postings
    I->>S: Update usage/tombstone/cache
```
