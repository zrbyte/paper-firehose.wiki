# To do:
- separate journal list for each topic
- Change main prompt to give higher preference for experimental studies in the llm summary.
- Load website URLs and load missing abstracts.
- Persist the sqlite database over multiple github actions runs.
- improve summarization. Rank the regexp sorted papers via some metric. The most relevant papers should be summarized in whole, perhaps integrating with [paper-qa](https://github.com/Future-House/paper-qa).