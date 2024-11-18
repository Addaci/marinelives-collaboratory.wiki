## TABLE OF CONTENTS
(alphabetical)

* **Common Corpus**

* **Common Crawl**

* **Evans-TCP**

----

## **[Common Corpus](https://huggingface.co/datasets/PleIAs/common_corpus)**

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

### Dataset Structure

<details >
  <summary>Data Fields</summary>
  
  *  identifier: unique text identifier
  *  text: post-processed text
  *  char_count: number of UTF-8 characters in text
  *  file_name: original file path, organized by collection
  *  set_id: set id (1-10)
  *  subset_id: subset id (1-100)

</details > 
<br />

### How to Use

#### Considerations for Using the Data

All data in Common Corpus are permissibly licensed and may be used for both commercial and non-commercial purposes. 

The dataset is multilingual. The language text is included in the metadata, so data can be filtered by language. Additionally, some of the text data are historical. The year each text is written is included in the metadata, therefore it is possible to construct a dataset with a custom date cutoff if desired.

### Discussion of Bias

Some of the dataset sources contain biased and toxic content, such as stereotypes about certain minoritized groups. We have removed texts which had high toxicity scores according to our toxicity classifier, [Celadon](https://huggingface.co/PleIAs/celadon), or which contain offensive terms and slurs. See our [preprint](https://arxiv.org/pdf/2410.22587) for more details.

### Personal and Sensitive Information

We have attempted to remove personally identifiable information (PII). We primarily use [Microsoft Presidio](https://microsoft.github.io/presidio/), but make additional modifications to account for language- and country-specific considerations, such as European phone number formats.

----

## **[Common Crawl](https://commoncrawl.org/overview)**

### Wikipedia entry: Common Crawl

Link to [Wikipedia article: Common Crawl](https://en.wikipedia.org/wiki/Common_Crawl)

Common Crawl is a [nonprofit](https://en.wikipedia.org/wiki/Nonprofit_organization) [501(c)(3)](https://en.wikipedia.org/wiki/501(c)_organization#501.28c.29.283.29) organization that [crawls](https://en.wikipedia.org/wiki/Web_crawler) the web and freely provides its archives and datasets to the public.[[1]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-latimes-1)[[2]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-pressheretv-2) Common Crawl's [web archive](https://en.wikipedia.org/wiki/Web_archiving) consists of [petabytes](https://en.wikipedia.org/wiki/Petabyte) of data collected since 2008.[[3]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-ready-3) It completes crawls generally every month.[[4]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-theverge-4)

Common Crawl was founded by [Gil Elbaz](https://en.wikipedia.org/wiki/Gil_Elbaz).[[5]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-twist-5) Advisors to the non-profit include [Peter Norvig](https://en.wikipedia.org/wiki/Peter_Norvig) and [Joi Ito](https://en.wikipedia.org/wiki/Joi_Ito).[[6]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-technologyreview-6) The organization's crawlers respect [nofollow](https://en.wikipedia.org/wiki/Nofollow) and [robots.txt](https://en.wikipedia.org/wiki/Robot_exclusion_standard) policies. Open source code for processing Common Crawl's data set is publicly available.

The Common Crawl dataset includes copyrighted work and is distributed from the US under [fair use](https://en.wikipedia.org/wiki/Fair_use) claims. Researchers in other countries have made use of techniques such as shuffling sentences or referencing the common crawl dataset to work around copyright law in other [legal jurisdictions](https://en.wikipedia.org/wiki/Jurisdiction).[[7]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-7)

English is the primary language for 46% of documents in the March 2023 version of the Common Crawl dataset. The next most common primary languages are German, Russian, Japanese, French, Spanish and Chinese, each with less than 6% of documents.[[8]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-8)

### History

[Amazon Web Services](https://en.wikipedia.org/wiki/Amazon_Web_Services) began hosting Common Crawl's archive through its Public Data Sets program in 2012.[[9]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-semanticweb_1-9)

The organization began releasing [metadata](https://en.wikipedia.org/wiki/Metadata) files and the text output of the crawlers alongside [.arc](https://en.wikipedia.org/wiki/Heritrix#Arc_files) files in July 2012.[[10]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-semanticweb_2-10) Common Crawl's archives had only included .arc files previously.[[10]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-semanticweb_2-10)

In December 2012, [blekko](https://en.wikipedia.org/wiki/Blekko) donated to Common Crawl search engine [metadata](https://en.wikipedia.org/wiki/Metadata) blekko had gathered from crawls it conducted from February to October 2012.[[11]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-semanticweb_3-11) The donated data helped Common Crawl "improve its crawl while avoiding spam, porn and the influence of excessive [SEO](https://en.wikipedia.org/wiki/Search_engine_optimization)."[[11]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-semanticweb_3-11)

In 2013, Common Crawl began using the [Apache Software Foundation](https://en.wikipedia.org/wiki/Apache_Software_Foundation)'s [Nutch](https://en.wikipedia.org/wiki/Nutch) webcrawler instead of a custom crawler.[[12]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-ccnutch-12) Common Crawl switched from using .arc files to [.warc](https://en.wikipedia.org/wiki/Web_ARChive) files with its November 2013 crawl.[[13]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-ccnov2013-13)

A filtered version of Common Crawl was used to train OpenAI's [GPT-3](https://en.wikipedia.org/wiki/GPT-3) language model, announced in 2020.[[14]](https://en.wikipedia.org/wiki/Common_Crawl#cite_note-14)

### External links

* [Common Crawl](http://commoncrawl.org) in California, United States

* [Common Crawl GitHub Repository](https://github.com/commoncrawl/) with the crawler, libraries and example code

* [Common Crawl Discussion Group](https://groups.google.com/forum/?fromgroups#!forum/common-crawl)
* [Common Crawl Blog](https://commoncrawl.org/blog/)

----

## [Evans-TCP](https://textcreationpartnership.org/tcp-texts/evans-tcp-evans-early-american-imprints/)

Evans Early American Imprints (Evans) TCP. [Evans-TCP](http://quod.lib.umich.edu/e/evans), a partnership among the TCP,  the Readex division of NewsBank, and the American Antiquarian Society (AAS), created 5,000 accurately keyed and fully searchable SGML/XML text editions from among the 40,000 titles available in the online Evans Early American Imprints collection (series I).

[Readex](http://www.readex.com/readex/) and AAS undertook a project to digitize the entire Evans collection, which now includes every item previously issued in microform, plus a series of supplements drawn from both the AAS collection and that of the Library Company of Philadelphia — some 1,200 additional works located, catalogued, and digitized since completion of the earlier effort (a total of more than 36,000 works and 2,400,000 images). The comprehensive online version of “Evans”  uses OCR technology to support searching the full text of the corpus. As with the ECCO materials, therefore (much of it contemporary with the Evans materials), the task of Evans-TCP was not to produce the first ever searchable text, but to produce more accurate, more reliably searchable text of a subset of the entire body of pre-1800 American imprints.

The TCP sought initially to convert 6,000 (and ended up converting 5,000) of the most frequently studied books from the Evans bibliography.  Selection of items to transcribe was left entirely to the AAS, drawing on its already significant knowledge of these materials and its contacts with relevant specialists and scholars. It is our belief that by relying on the expertise (as well as on the catalogue records) of the AAS, Evans-TCP was able to provide a diverse text collection comprising the best possible core of significant titles. With the support of more than 90 institutions, Evans-TCP keyed and encoded 4,977 early American texts, which are available online to the public at large through either [interactive search](http://quod.lib.umich.edu/e/evans/) or [bulk download](https://umich.box.com/s/vael0mzdioctraixuglh).

The [American Antiquarian Society](http://www.americanantiquarian.org/) (AAS), a learned society and research library founded in 1812, is the third oldest historical organization in the United States and the first to be national rather than regional in its purpose and the scope of its collections. It preserves the largest single collection of printed source material relating to the history, literature, and culture of the first 250 years of what is now the United States, and holds copies of nearly two-thirds of all books, pamphlets, and broadsides known to have been printed in this country between 1640 and 1821. In partnership with Readex (a division of NewsBank), AAS produced what has been called one of the most important microform collections ever, a reproduction of the contents of titles listed in Charles Evans’ bibliography of American imprints through 1800.
