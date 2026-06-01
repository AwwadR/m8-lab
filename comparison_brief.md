# Comparison Brief - Module 8 Lab

## Metrics Table

| Retriever | recall@5 | recall@10 | MRR | factoid recall@5 | paraphrastic recall@5 |
|---|---:|---:|---:|---:|---:|
| BM25 | 0.567 | 0.650 | 0.550 | 1.000 | 0.133 |
| Dense | 0.900 | 0.933 | 0.670 | 0.833 | 0.967 |
| Hybrid (alpha=0.5) | 0.833 | 0.983 | 0.698 | 0.967 | 0.700 |

## Where BM25 Wins

BM25 is strongest when the query includes rare, exact surface forms. For "What is the AskDeveloperIfThereIsDocumentationLyingSomewhereAround pseudocode about?" the gold document `programmers:121844` was BM25 rank 1 while dense missed the top 10. The long identifier is almost unique lexical evidence, so the inverted index can lock onto it directly.

BM25 also won on "What is the FollowSymLinks RewriteEngine .htaccess pattern for redirecting yoursite.com?" where `webmasters:20302` was BM25 rank 1 and dense missed the top 10. Tokens like `FollowSymLinks`, `RewriteEngine`, and `.htaccess` are distinctive configuration terms; matching them exactly is more reliable than relying on semantic similarity.

## Where Dense Wins

Dense retrieval dominated the paraphrastic duplicate-question cases. For "What kind of programming languages have the highest pedagogical value?" the gold document `programmers:10675` was dense rank 2 while BM25 missed the top 10. The query is conceptually close to the target but shares very little exact wording, so embeddings recover the semantic match.

Dense also won on "How to make my page load faster?" where `webmasters:15380` was dense rank 1 and BM25 missed the top 10. The short query is broad and vocabulary-light; vector search can connect "make my page load faster" to performance and page-speed language that may not repeat the same terms.

## Alpha Recommendation

I would use hybrid with alpha=0.5 as the default for this corpus. The full evaluation shows dense has the best recall@5 overall, but hybrid has the best recall@10 and MRR, while preserving most of BM25's strength on factoid queries. A value around 0.5 is a good balance because the labeled set is intentionally mixed: exact identifiers need lexical matching, while duplicate-style questions need semantic matching. If the product favored support-style paraphrases over exact-code lookups, I would test alpha=0.6; if it favored identifiers, versions, and config strings, I would test alpha=0.4.

## Schema Choice - Cosine vs. Dot Product

The schema uses `vectorIndexConfig.distance = "cosine"`. The local `all-MiniLM-L6-v2` SentenceTransformer includes a final `Normalize()` module, so dot product and cosine should produce the same ranking for these normalized vectors. Cosine is still the safer schema choice because it continues to behave sensibly if a future embedding model, pooling setting, or preprocessing path produces vectors whose magnitudes vary.
