### **Common Crawl**

### **[PleIAs-Common Corpus](https://huggingface.co/datasets/PleIAs/common_corpus)**

Common Corpus is the largest open and permissible licensed text dataset, comprising over 2 trillion tokens (2,003,039,184,047 tokens). It is a diverse dataset, consisting of books, newspapers, scientific articles, government and legal documents, code, and more. 

Common Corpus differs from existing open datasets in that it is:
*  **Truly Open**: contains only data that is permissively licensed
*  **Multilingual**: mostly representing English and French data, but contains data for XX languages
*  **Diverse**: consisting of scientific articles, government and legal documents, code, and cultural heritage data, including books and newspapers
*  **Extensively Curated**: spelling and formatting has been corrected from digitized texts, harmful and toxic content has been removed, and content with low educational content has also been removed.

### About Common Corpus

Common Corpus is made of five carefully curated collections:
*  **OpenCulture**: our largest collection at 926,541,096,243 tokens, featuring public domain books, newspapers, and Wikisource content. We've developed innovative tools like OCROnos-Vintage to correct historical digitization errors, while implementing advanced toxicity filtering to ensure content meets modern ethical standards.
*  **OpenGovernment**: 387,965,738,992 tokens of financial and legal documents, including Finance Commons (from sources like SEC and WTO) and Legal Commons (including Europarl and Caselaw Access Project), providing enterprise-grade training data from regulatory bodies and administrative sources.
*  **OpenSource**: 334,658,896,533 tokens of high-quality code in open source from GitHub, filtered using ArmoRM to ensure only the top 80% of submissions by quality rating are included.
*  **OpenScience**: 221,798,136,564 tokens of academic content from Open Alex and other open science reposiories, processed using vision-language models to preserve crucial document structure and formatting.
*  **OpenWeb**: 132,075,315,715 tokens from Wikipedia (official releases from the [Wikimedia Foundation](https://huggingface.co/datasets/wikimedia/wikipedia) on Huggingface), YouTube Commons and other websites available under permissible licenses like Stack-Exchange.

| Collection     | Domain                   | Sources                                                                                   |
|----------------|--------------------------|-------------------------------------------------------------------------------------------|
| OpenGovernment | legal and administrative | [Finance Commons](https://huggingface.co/collections/PleIAs/finance-commons-66925e1095c7fa6e6828e26c) (e.g. SEC, WTO) and Legal Commons (e.g. Europarl, Caselaw Access Project) |
| OpenCulture    | cultural heritage        | public domain books and newspapers, Wikisource                                                        |
| OpenScience    | academic                 | OpenAlex, French theses                                                                  |
| OpenWeb        | web text                 | [YouTube Commons](https://huggingface.co/datasets/PleIAs/YouTube-Commons), Stack Exchange                                                           |
| OpenSource     | code                     | GitHub                                                                                    |