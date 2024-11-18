Alphabetical listing with links

### [EAHistoriChat](https://github.com/UG-Team-Data-Science/ea-historichat/blob/main/README.md)
<ins>C18th</ins>

A chatbot designed to respond in the style of Early American written texts. It has limited ability to deal with multi-turn conversations, and has some formatting issues in its answers, due to training on data which retained linebreaks.

A Fine-tuned version of [Mistral-Hermes 2](https://huggingface.co/teknium/OpenHermes-2-Mistral-7B), trained on synthetic question-answer pairs to replicate Early American prose. The training dataset consists of curated paragraphs from the [Evans-TCP](https://textcreationpartnership.org/tcp-texts/evans-tcp-evans-early-american-imprints/) corpus and uses a quantized version of [Mistral-Nemo-Instruct](https://huggingface.co/neuralmagic/Mistral-Nemo-Instruct-2407-FP8) to generate questions for which these paragraphs serve as appropriate answers. Fine-tuning was conducted using the Axolotl framework on this custom dataset.

The idea came from [Mark L. Thompson](https://www.rug.nl/staff/m.l.thompson) at the University of Groningen, with design and implementation by [Michiel van der Ree](https://www.rug.nl/staff/michiel.van.der.ree/), also at the University of Groningen.

**Resources:** (1) [GitHub repository](https://github.com/UG-Team-Data-Science/ea-historichat) (2) [Hugging Face model card](XX)

----

### [MacBERTh](https://macberth.netlify.app/)

MacBERTh and GysBERT are language models (more specifically, BERT models) pre-trained on historical textual material (date range: 1450-1950). MacBERTh is trained on English and GysBERT is trained on Dutch.

Pretrained on ca. 3.9B tokens, drawn from EEBO, ECCO, COHA, CLMET3.1, EVANS, Hansard Corpus.

MacBERTh has been utilized in studies to assess its performance on Early Modern English data. For instance, the paper "How BERT Speaks Shakespearean English? Evaluating Historical Bias in Contextual Language Models" (2024) examines MacBERTh's capabilities in understanding Shakespearean English.

Resources:

(1) [Hugging Face MacBERTh model card and model](https://huggingface.co/emanjavacas/MacBERTh) (2) Manjavacas, Enrique & Lauren Fonteyn. 2022. Adapting vs. Pre-training Language Models for Historical Languages. Journal of Data Mining & Digital Humanities jdmdh:9152. https://doi.org/10.46298/jdmdh.9152 (3) [Miriam Cuscito](https://arxiv.org/search/cs?searchtype=author&query=Cuscito,+M), [Alfio Ferrara](https://arxiv.org/search/cs?searchtype=author&query=Ferrara,+A), [Martin Ruskov](https://arxiv.org/search/cs?searchtype=author&query=Ruskov,+M), How BERT Speaks Shakespearean English? Evaluating Historical Bias in Contextual Language Models, submitted 7 Feb 2024, <html> [https://doi.org/10.48550/arXiv.2402.05034](https://arxiv.org/abs/2402.05034)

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


### Bibliography

[Catherine Arnett](https://huggingface.co/catherinearnett), [Eliot Jones](https://huggingface.co/eliotj), [Ivan P. Yamshchikov](https://huggingface.co/ivan-the-bearable), Pierre-Carl Langlais, Toxicity of the Commons: Curating Open-Source Pre-Training Data, Published October 29, 2024. [Arxiv: 2410.22587](https://arxiv.org/abs/2410.22587)

Arnoult, Sophie, L. Petram, P. Vossen, Batavia asked for advice. Pretrained language models for Named Entity Recognition in historical texts. 2021, LATECHCLFLm https://aclanthology.org/2021.latechclfl-1.3/

[Arnoult, S.](https://research.vu.nl/en/persons/sophie-arnoult) (Creator), Petram, L. (Contributor), [Vossen, P.](https://research.vu.nl/en/persons/piek-vossen) (Contributor), Roorda, D. (Contributor) & de Does, J. (Contributor), [VOC GM NER corpus](https://research.vu.nl/en/datasets/voc-gm-ner-corpus) VU, 2022 DOI: [10.48338/vu01-hi67kl](https://doi.org/10.48338/vu01-hi67kl), https://publication.yoda.vu.nl/full/VU01/HI67KL.html

Manjavacas, Enrique & Lauren Fonteyn. 2022. Adapting vs. Pre-training Language Models for Historical Languages. Journal of Data Mining & Digital Humanities jdmdh:9152. https://doi.org/10.46298/jdmdh.9152

Manjavacas, Enrique & Lauren Fonteyn. 2022. Non-Parametric Word Sense Disambiguation for Historical Languages. Proceedings of the 2nd International Workshop on Natural Language Processing for Digital Humanities (NLP4DH), 123-134. Association for Computational Linguistics. https://aclanthology.org/2022.nlp4dh-1.16

Iiro Rastas, Yann Ryan, Iiro Tiihonen, Mohammadreza Qaraei, Liina Repo, Rohit Babbar, Eetu Mäkelä, Mikko Tolonen, Filip Ginter. 2022. [Explainable Publication Year Prediction of Eighteenth Century Texts with the BERT Model](https://aclanthology.org/2022.lchange-1.7.pdf). Proceedings of the 3rd Workshop on Computational Approaches to Historical Language Change, 68 - 77.