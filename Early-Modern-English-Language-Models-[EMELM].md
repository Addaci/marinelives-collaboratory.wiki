Alphabetical listing with links

### [EAHistoriChat](https://github.com/UG-Team-Data-Science/ea-historichat/blob/main/README.md)
<ins>C18th</ins>

A chatbot designed to respond in the style of Early American written texts. It has limited ability to deal with multi-turn conversations, and has some formatting issues in its answers, due to training on data which retained linebreaks.

A Fine-tuned version of [Mistral-Hermes 2](https://huggingface.co/teknium/OpenHermes-2-Mistral-7B), trained on synthetic question-answer pairs to replicate Early American prose. The training dataset consists of curated paragraphs from the [Evans-TCP](https://textcreationpartnership.org/tcp-texts/evans-tcp-evans-early-american-imprints/) corpus and uses a quantized version of [Mistral-Nemo-Instruct](https://huggingface.co/neuralmagic/Mistral-Nemo-Instruct-2407-FP8) to generate questions for which these paragraphs serve as appropriate answers. Fine-tuning was conducted using the Axolotl framework on this custom dataset.

The idea came from [Mark L. Thompson](https://www.rug.nl/staff/m.l.thompson) at the University of Groningen, with design and implementation by [Michiel van der Ree](https://www.rug.nl/staff/michiel.van.der.ree/), also at the University of Groningen.

**Resources:** (1) [GitHub repository](https://github.com/UG-Team-Data-Science/ea-historichat) (2) [Hugging Face model card](XX)

----

### [MonadGPT](https://huggingface.co/Pclanglais/MonadGPT):
<ins>C17th</ins>

A finetune of [Mistral-Hermes 2](https://huggingface.co/teknium/OpenHermes-2-Mistral-7B) on 11,000 early modern texts in English, French and Latin, mostly coming from EEBO and Gallica. It can be used in conversation mode, answering in an historical language and style, and using historical and dated references.  The training dataset for MonadGPT consists of 10,797 rows, and is 10,3 M+B in size (auto-converted Parquet files).

Developed by French digital humanities researcher [Pierre-Carl Langlais](https://huggingface.co/Pclanglais), aka [Alexander Doria](https://bsky.app/profile/did:plc:vg3thtvfbgfrr3u6pf6hy3yk). [Langlais](https://www.linkedin.com/in/pierre-carl-langlais-b0105b10/?originalSubdomain=fr) is co-founder of the French private company [Pleias](https://huggingface.co/PleIAs), which focuses on open source large language models.

----

### [OCRonos-Vintage](https://huggingface.co/PleIAs/OCRonos-Vintage)
<ins>C19th-mid-C20th</ins>

A small specialized model for OCR correction of cultural heritage archives pre-trained with [llm.c](https://github.com/karpathy/llm.c). OCRonos-Vintage was pre-trained from scratch on a dataset of cultural heritage archives from the Library of Congress, Internet Archive and Hathi Trust totalling 18 billion tokens. Can run on a CPU as well as a GPU. Tokenization is currently done with the GPT-2 tokenizer. Roughly 65% of the content has been published between 1880 and 1920. The model has a hard cut-off date of December 29th, 1955, with the vast majority prior to 1940, and none before 1800.

**Resources:** (1) [Try out model with CPU instance](https://huggingface.co/spaces/PleIAs/OCRonos-Vintage-CPU) (2) [Try out model with GPU instance](https://huggingface.co/spaces/PleIAs/OCRonos-Vintage-GPU) (3) [Configuration json file](https://huggingface.co/PleIAs/OCRonos-Vintage/blob/main/config.json) 4) [Chart: distribution of pre-training tokens by year of publication](https://huggingface.co/PleIAs/OCRonos-Vintage/blob/main/distribution_ocronos.png) (5) [PleIAs bad data toolbox](https://huggingface.co/collections/PleIAs/bad-data-toolbox-66981c2d0df662459252844e)

----

### Training resources:

**[BHOL](https://www.british-history.ac.uk/)**

[PLACE HOLDER]

**Resources:"" (1) API

----

**Common Corpus**

- Launched November 15th 2024
- estimated 396,953,971 rows
- available as auto converted Parquet files

**Resources:** (1) [Hugging Face Common Corpus dataset](https://huggingface.co/datasets/PleIAs/common_corpus)

----

**EEBO**

[PLACE HOLDER]

**Resources:** (1) API

----

**[Evans-TCP](https://textcreationpartnership.org/tcp-texts/evans-tcp-evans-early-american-imprints/) corpus**

[PLACE HOLDER]

**Resources:** (1) API

----

**[Hathitrust](https://www.hathitrust.org/)**

[PLACE HOLDER]

**Resources:** (1) API

----

**Library of Congress**

[PLACE HOLDER]

**Resources:** (1) API

----

**National Archives (TNA)**

[PLACE HOLDER]

**Resources:** (1) API

----

### Bibliography

[Catherine Arnett](https://huggingface.co/catherinearnett), [Eliot Jones](https://huggingface.co/eliotj), [Ivan P. Yamshchikov](https://huggingface.co/ivan-the-bearable), Pierre-Carl Langlais, Toxicity of the Commons: Curating Open-Source Pre-Training Data, Published October 29, 2024. [Arxiv: 2410.22587](https://arxiv.org/abs/2410.22587)
