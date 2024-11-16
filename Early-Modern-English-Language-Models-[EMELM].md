Alphabetical listing with links

### [EAHistoriChat](https://github.com/UG-Team-Data-Science/ea-historichat/blob/main/README.md)

XXXX

### [MonadGPT](https://huggingface.co/Pclanglais/MonadGPT): 

A finetune of [Mistral-Hermes 2](https://huggingface.co/teknium/OpenHermes-2-Mistral-7B) on 11,000 early modern texts in English, French and Latin, mostly coming from EEBO and Gallica. It can be used in conversation mode, answering in an historical language and style, and using historical and dated references.  The training dataset for MonadGPT consists of 10,797 rows, and is 10,3 M+B in size (auto-converted Parquet files).

Developed by French digital humanities researcher [Pierre-Carl Langlais](https://huggingface.co/Pclanglais), aka [Alexander Doria](https://bsky.app/profile/did:plc:vg3thtvfbgfrr3u6pf6hy3yk). [Langlais](https://www.linkedin.com/in/pierre-carl-langlais-b0105b10/?originalSubdomain=fr) is co-founder of the French private company [Pleias](https://huggingface.co/PleIAs), which focuses on open source large language models.

### [OCRonos-Vintage](https://huggingface.co/PleIAs/OCRonos-Vintage)

A small specialized model for OCR correction of cultural heritage archives pre-trained with [llm.c](https://github.com/karpathy/llm.c). OCRonos-Vintage was pre-trained from scratch on a dataset of cultural heritage archives from the Library of Congress, Internet Archive and Hathi Trust totalling 18 billion tokens. Can run on a CPU as well as a GPU. Tokenization is currently done with the GPT-2 tokenizer. Roughly 65% of the content has been published between 1880 and 1920. The model has a hard cut-off date of December 29th, 1955, with the vast majority prior to 1940, and none before 1800.

The configuration json file can be accessed [here](https://huggingface.co/PleIAs/OCRonos-Vintage/blob/main/config.json)

The distribution of pre-training tokens by year of publication can be seen [here](https://huggingface.co/PleIAs/OCRonos-Vintage/blob/main/distribution_ocronos.png)