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

From the first book published in English through the age of Spenser and Shakespeare, Early English Books Online (EEBO) contains over 146,000 titles listed in Pollard & Redgrave's Short-Title Catalogue (1475-1640) and Wing's Short-Title Catalogue (1641-1700) and their revised editions, as well as the Thomason Tracts (1640-1661) collection and the Early English Books Tract Supplement. Libraries possessing this collection find they are able to fulfill the most exhaustive research requirements of graduate scholars in many subject areas, including English literature, history, philosophy, linguistics, theology, music, fine arts, education, mathematics, and science.

For more information about the Early English Books Online, navigate to the [Content Page](https://proquest.libguides.com/eebopqp/content). 

Early English Books Online resides on the ProQuest Platform. For additional information about basic and advanced functionality or administrative capabilities, visit the [ProQuest Platform LibGuide](https://proquest.libguides.com/proquestplatform).

[EEBO Wing 147 - content release November 20, 2023](https://proquest.libguides.com/ld.php?content_id=74421825)
[EEBO Wing 146 - content release December 12, 2022.](https://proquest.libguides.com/ld.php?content_id=69780780)
[EEBO New content release in 2021](https://proquest.libguides.com/ld.php?content_id=65501712)
[EEBO 2020 release details and title samples](https://proquest.libguides.com/ld.php?content_id=58559998)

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

**Huygens Institute**

Official letters of the United East India Company (VOC), 1610-1795, Compiled by W.Ph. Coolhaas, J. van Goor and J.E. Schooneveld-Oosterling (2021).
Available in digital form: image; PDF; OCR
The web application was developed for the Huygens ING by [Gerbrandy Software](http://www.gerbrandy.com/) in collaboration with E.C.M. Huysman.
Digitization of the documents: [Vector Eyes](http://www.vectoreyes.nl/). Coordination: E.C.M. Huysman.
The copyright of the texts rests with the Huygens ING.
If you are interested in a PDF file of the entire book, please contact [retro@huygens.knaw.nl](mailto:retro@huygens.knaw.nl).. You should bear in mind that these are very large files and that you can only consult them for your own use.
Post-processing: L. Dokter, M. Gutierrez Rojas, S. Koopmans and F. Gutierrez Rojas.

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

**Text Creation Partnership (TCP I and TCP II)**

To accompany the citations and page images of EEBO, a separate initiative, the Text Creation Partnership (TCP) created accurate full-text transcriptions for a large selection of EEBO works. The TCP partnership began in 1999 as an innovative collaboration between ProQuest LLC, the University of Michigan, and Oxford University. The aim was to convert half of EEBO into fully-searchable, TEI-compliant SGML/XML texts. This collaboration extended to a funding partnership with JISC and a collection of libraries so that now TCP texts are jointly owned by more than 150 libraries worldwide, creating a significant database of foundational scholarship.

Selection of Titles for Transcription

Selection is based on the New Cambridge Bibliography of English Literature (NCBEL). Works are eligible to be encoded if the name of their author appears in NCBEL. Anonymous works may also be selected if their titles appear in the bibliography. The NCBEL was chosen as a guideline because it includes foundational works as well as less canonical titles related to a wide variety of fields, not just literary studies.
In general, priority is given to first editions and works in English (although in the past Latin and Welsh texts have also been tackled).
Titles requested by users at partner institutions are placed at the head of the production line.

----

**Vrije Universiteit Amsterdam**

VOC GM NER corpus
[Sophie Arnoult](https://research.vu.nl/en/persons/sophie-arnoult) (Creator), Lodewijk Petram (Contributor), [Piek Vossen](https://research.vu.nl/en/persons/piek-vossen) (Contributor), Dirk Roorda (Contributor), Jesse de Does (Contributor);
[Vrije Universiteit Amsterdam](https://research.vu.nl/en/organisations/vrije-universiteit-amsterdam-2); [Language](https://research.vu.nl/en/organisations/language-2), [Network Institute](https://research.vu.nl/en/organisations/network-institute-2)

<html>
<body>
<!--StartFragment--><h2 class="subheader" style="box-sizing: border-box; font-size: 1.625rem; color: rgb(50, 50, 50); font-weight: normal; margin: 15px 0px 5px; padding: 0px; font-family: &quot;Nexus Sans Pro&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Description</h2><div class="textblock" style="box-sizing: border-box; color: rgb(102, 102, 102); font-family: &quot;Nexus Sans Pro&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Corpus and training data for Named-Entity Recognition from the VOC General Letters. The corpus consist of a selection of letters from the Generale Missiven, a subset of the Overgebleven Brieven en Papieren corpus of the United East India Company (VOC). These letters were reports sent by governor generals and administrators of the VOC to the board, from locations where the VOC was active (Indonesia and other parts of Asia as well as South Africa). The letters for the current corpus were edited and digitalized by the Huygens Institute of Netherlands History between 1960 and 2007 as part of the Rijks Geschiedkundige Publicatiën (RGP) series. In this edition, letters were transcribed in part, while other parts were summarized. The data in the current package consist of a selection of these letters, spread in time, where the original text and modern additions (notes and passage summaries) are extracted into separate documents to allow for training on either the historical text or modern additions. The entities identified in the data are: persons, locations, organisations (mainly the VOC itself) and ships. These are completed with forms derived from location or religion names. The 'corpus' folder contains files for the historical text and modern notes of each letter, in CoNLL 2002 format, taking paragraphs or separate notes as units for segmentation. The 'datasplit_all_standard' folder contains training, validation and test data for the 'standard' NER experiment on all the data referred in the companion publication, splitting sequences longer than 256 subtokens. For more information, see Arnoult et. al, 2021. Batavia asked for advice. Pretrained language models for Named Entity Recognition in historical texts. In Proceedings of the 5th Joint SIGHUM Workshop on Computational Linguistics for Cultural Heritage, Social Sciences, Humanities and Literature. Code, intermediary data and more information on the collection process can be found on the cltl/voc-missives package on Zenodo and GitHub.</div><div class="dataset" style="box-sizing: border-box; margin-top: 15px; color: rgb(102, 102, 102); font-family: &quot;Nexus Sans Pro&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Date made available | 2022
-- | --
VU
1 Jan 2021 - 22 Sept 2021
Asia

</div><!--EndFragment-->
</body>
</html>

----

### Bibliography

[Catherine Arnett](https://huggingface.co/catherinearnett), [Eliot Jones](https://huggingface.co/eliotj), [Ivan P. Yamshchikov](https://huggingface.co/ivan-the-bearable), Pierre-Carl Langlais, Toxicity of the Commons: Curating Open-Source Pre-Training Data, Published October 29, 2024. [Arxiv: 2410.22587](https://arxiv.org/abs/2410.22587)

Arnoult, Sophie, L. Petram, P. Vossen, Batavia asked for advice. Pretrained language models for Named Entity Recognition in historical texts. 2021, LATECHCLFLm https://aclanthology.org/2021.latechclfl-1.3/

[Arnoult, S.](https://research.vu.nl/en/persons/sophie-arnoult) (Creator), Petram, L. (Contributor), [Vossen, P.](https://research.vu.nl/en/persons/piek-vossen) (Contributor), Roorda, D. (Contributor) & de Does, J. (Contributor), [VOC GM NER corpus](https://research.vu.nl/en/datasets/voc-gm-ner-corpus) VU, 2022 DOI: [10.48338/vu01-hi67kl](https://doi.org/10.48338/vu01-hi67kl), https://publication.yoda.vu.nl/full/VU01/HI67KL.html

Manjavacas, Enrique & Lauren Fonteyn. 2022. Adapting vs. Pre-training Language Models for Historical Languages. Journal of Data Mining & Digital Humanities jdmdh:9152. https://doi.org/10.46298/jdmdh.9152

Manjavacas, Enrique & Lauren Fonteyn. 2022. Non-Parametric Word Sense Disambiguation for Historical Languages. Proceedings of the 2nd International Workshop on Natural Language Processing for Digital Humanities (NLP4DH), 123-134. Association for Computational Linguistics. https://aclanthology.org/2022.nlp4dh-1.16

Iiro Rastas, Yann Ryan, Iiro Tiihonen, Mohammadreza Qaraei, Liina Repo, Rohit Babbar, Eetu Mäkelä, Mikko Tolonen, Filip Ginter. 2022. [Explainable Publication Year Prediction of Eighteenth Century Texts with the BERT Model](https://aclanthology.org/2022.lchange-1.7.pdf). Proceedings of the 3rd Workshop on Computational Approaches to Historical Language Change, 68 - 77.