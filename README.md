# Evaluating the Accessibility of Simplified Wikipedia Articles

**Author:** Yueran (Hannah) Sun | yuerans@uw.edu

**Course:** DATA 512: Human-Centered Data Science 

**Institution:** University of Washington  

**Date:** December 4, 2026

## Abstract

Plain language is widely used to improve information accessibility, yet conventional readability metrics do not directly assess whether meaningful information has been preserved. This study investigates the relationship between linguistic complexity and information preservation by comparing 50 matched article pairs from English and Simple English Wikipedia across science and health topics. A mixed-methods approach combines conventional readability metrics, structural comparisons, and qualitative analysis of 96 information units across a stratified random subsample of 12 article pairs.

Simple English articles exhibited a mean Flesch Reading Ease improvement of 16.75 points and a mean Flesch-Kincaid Grade Level reduction of 3.58 grade levels. Both differences were statistically significant after multiple-testing correction (p < 0.001). However, the median within-pair word count ratio was only 10.6%. Of the selected information units, 61.46% were preserved or condensed, 35.42% were omitted, and 3.13% exhibited material differences in content. Definitions were consistently preserved or condensed, while explanations and contextual details were more frequently omitted. Correlation analyses provided limited evidence of systematic associations between readability improvements and information reduction.

These findings highlight the limitations of using readability and article length as standalone indicators of accessible information and suggest the importance of incorporating semantic information preservation into the evaluation of plain-language materials.

## Research Questions

- **RQ1:** How does the linguistic complexity of Simple English Wikipedia articles compare with their corresponding English Wikipedia articles, as measured by conventional readability metrics?
- **RQ2:** To what extent do Simple English Wikipedia articles preserve the information coverage and explanatory detail found in their English Wikipedia counterparts?
- **RQ3:** What patterns emerge between improvements in readability and changes in information coverage or explanatory detail? In particular, are articles with greater reductions in linguistic complexity more likely to omit contextual information?

## Repository Organization

| File or Directory | Description |
|---|---|
| `final_report.ipynb` | Primary research report, methodology, statistical analyses, findings, and visualizations |
| `final_report.pdf` | PDF version of the primary research report |
| `data_collection.ipynb` | Data collection, article matching, preprocessing, sampling, and annotation material preparation |
| `data_collection.pdf` | PDF version of the data collection notebook |
| `supplementary_analysis.ipynb` | Supporting analyses, diagnostic checks, detailed comparisons, and additional visualizations |
| `supplementary_analysis.pdf` | PDF version of the supplementary analysis notebook |
| `data/raw/` | Intermediate collection artifacts, screening records, and cached article revisions |
| `data/processed/` | Fixed matched article dataset, inventories, and reproducibility metadata |
| `data/annotations/` | Qualitative sample, completed annotations, pair-level notes, and article review documents |
| `results/` | Exported statistical results and analytical datasets |
| `figures/` | Primary and supplementary research visualizations |
| `requirements.txt` | Python dependencies |
| `LICENSE` | MIT License for original research code |
| `.gitignore` | Files and directories excluded from version control |

## Data

The dataset contains 50 matched article pairs, comprising 100 individual Wikipedia articles and 178,424 words of cleaned prose.

Articles were sampled from the Science and Health categories of Simple English Wikipedia and their immediate subcategories. Articles were matched to their English Wikipedia counterparts using interlanguage links, with matches verified through shared Wikidata entity identifiers.

The final dataset contains 25 article pairs from each topic stratum. Both articles in each pair contain at least 100 words of cleaned prose.

Specific article revisions were retrieved and cached to preserve the content used in the analysis.

### Primary Data Files

| File | Description |
|---|---|
| `data/processed/article_pairs.json` | Complete matched dataset, including cleaned article text, section structure, and revision metadata |
| `data/processed/article_inventory.csv` | Article-level metadata and structural characteristics |
| `data/processed/pair_inventory.csv` | Matched article pair inventory |
| `data/processed/dataset_metadata.json` | Sampling configuration, preprocessing parameters, and reproducibility metadata |
| `data/annotations/qualitative_sample.csv` | Twelve article pairs selected for qualitative analysis |
| `data/annotations/qualitative_annotations.csv` | Ninety-six information-unit annotations with evidence passages and coding rationales |
| `data/annotations/qualitative_pair_notes.csv` | Additional information and comparative observations |
| `data/annotations/review/` | Article texts used for qualitative comparison |

The complete processed dataset is included in this repository. No additional data collection or subsampling is required to reproduce the reported findings.

### Data Sources and Licensing

Wikipedia article text is generally licensed under the Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) license.

Source URLs, permanent revision URLs, page identifiers, and retrieval timestamps are preserved in the dataset to support attribution and verification. Article contributor histories can be accessed through the corresponding Wikipedia pages.

The processed dataset differs from the original articles through the removal of non-prose elements, citation markers, references, and selected sections, as well as whitespace normalization.

Redistributed Wikipedia-derived text remains subject to applicable attribution and share-alike requirements. Wikidata structured data is available under the Creative Commons CC0 public domain dedication.

Relevant resources:

- [English Wikipedia](https://en.wikipedia.org/)
- [Simple English Wikipedia](https://simple.wikipedia.org/)
- [Wikidata](https://www.wikidata.org/)
- [Wikidata Licensing](https://www.wikidata.org/wiki/Wikidata:Licensing)
- [Wikimedia Foundation Terms of Use](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use)
- [CC BY-SA 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/)
- [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## Methodology

The study combines three complementary analytical approaches:

1. **Readability analysis:** Flesch Reading Ease, Flesch-Kincaid Grade Level, and supporting linguistic measures, including average sentence length, word length, and syllables per word.
2. **Information coverage analysis:** Structural comparisons of article length and organization, supplemented by qualitative coding of selected information units according to information type, preservation status, and explanatory approach.
3. **Relationship analysis:** Spearman rank correlations examining associations between readability improvements, structural characteristics, and semantic information preservation.

The complete analytical methodology, statistical procedures, annotation framework, ethical considerations, and limitations are documented in `final_report.ipynb`. Additional diagnostic checks and supporting analyses are provided in `supplementary_analysis.ipynb`.

## Installation

The project was developed locally using Python 3.10 and Jupyter notebooks in Visual Studio Code.

Open a terminal in the repository root and create a virtual environment:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Register the Jupyter kernel:

```bash
python -m ipykernel install --user \
    --name wikipedia-accessibility \
    --display-name "Python (Wikipedia Accessibility)"
```

Select the registered kernel when opening the notebooks.

### Linguistic Resource Dependency

The readability analysis requires the CMU Pronouncing Dictionary (`cmudict`), which is accessed through NLTK for English syllable estimation.

The final report notebook attempts to download this resource automatically if it is unavailable.

If automatic installation fails, macOS and Linux users can install the dictionary manually using:

```bash
mkdir -p "$HOME/nltk_data/corpora"

curl -fL https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/corpora/cmudict.zip \
    -o "$HOME/nltk_data/corpora/cmudict.zip"

unzip -o "$HOME/nltk_data/corpora/cmudict.zip" \
    -d "$HOME/nltk_data/corpora/"
```

Verify installation:

```bash
python -c "from nltk.corpus import cmudict; print(len(cmudict.dict()))"
```

After successful installation, rerun the notebook's environment setup cell.

This manual installation procedure was necessary during development because the automatic NLTK download failed.

## Reproducing the Analysis

### Reproduce the Study Using the Fixed Dataset

This is the recommended approach for reproducing the reported findings.

The repository includes the complete processed dataset and qualitative annotations used in the study. No additional data collection or annotation is required.

After installing the required dependencies and linguistic resources, execute the following notebooks sequentially from the repository root:

1. **`data_collection.ipynb`** — Validates the fixed dataset and prepares supporting annotation materials. Keep `RUN_LIVE_COLLECTION = False` to preserve the original article revisions and completed annotations.
2. **`final_report.ipynb`** — Executes the primary analyses for all three research questions and generates the principal statistical results and visualizations.
3. **`supplementary_analysis.ipynb`** — Loads the exported analytical results and generates supporting diagnostics, detailed comparisons, and additional visualizations.

Restart the kernel before executing each notebook and run all cells sequentially.

The notebooks exchange data through saved JSON and CSV files rather than shared kernel variables. Each notebook must be executed separately.

The analytical results are exported to `results/`, and research visualizations are saved to `figures/`.

### Reproduce the Data Collection Procedure

The data collection notebook additionally contains the complete live collection pipeline, including:

- Candidate article discovery
- Sampling frame refinement
- Cross-language article matching
- Revision-specific article retrieval
- Text preprocessing
- Eligibility screening
- Stratified sample selection
- Dataset validation and export
- Annotation material preparation

To execute live data collection, set:

```python
RUN_LIVE_COLLECTION = True
```

The live collection procedure requires internet access to retrieve information from Wikimedia APIs. Newly collected data are stored separately in `live_collection/` to avoid overwriting the original research dataset.

Because Wikipedia is continuously updated, live collection may produce a different sampling frame or article revisions. A fixed random seed supports reproducible sampling conditional on the same candidate pool but does not prevent changes in the underlying data sources.

The included processed dataset and cached article revisions preserve the data used in the reported analysis. Newly collected articles should not be combined with the existing qualitative annotations without verifying article identities and revisions.

### Input and Output Preservation

The following directories contain research inputs and should be preserved:

- `data/raw/`
- `data/processed/`
- `data/annotations/`

In particular, the completed `qualitative_annotations.csv` and `qualitative_pair_notes.csv` files should not be replaced with empty annotation templates.

The `results/` and `figures/` directories contain generated analytical outputs and can be cleared before rerunning the notebooks.

### PDF Export

PDF versions of all three notebooks are provided for convenient review.

To regenerate the PDF documents, first execute all notebooks and save their outputs. Then convert the notebooks to HTML:

```bash
python -m jupyter nbconvert --to html \
    data_collection.ipynb \
    final_report.ipynb \
    supplementary_analysis.ipynb
```

Open the generated HTML files in a web browser and use the browser's Print to PDF function to save each document.

## Analytical Outputs

The research pipeline produces article-level readability measurements, paired structural comparisons, statistical test results, qualitative information preservation summaries, and correlation analyses.

The `results/` directory contains the exported CSV files, while `figures/` contains the primary and supplementary visualizations.

The main report presents the findings most directly relevant to the research questions. Additional diagnostic outputs, detailed topic-stratum comparisons, and supporting visualizations are documented in the supplementary analysis notebook.

## Ethical Considerations and Limitations

This study examines textual characteristics relevant to accessibility rather than directly measuring accessibility or reader comprehension.

English Wikipedia is treated as a comparative reference, not an authoritative ground truth. Differences between corresponding articles may reflect independent editorial decisions, article maturity, or differences in scope.

Qualitative preservation rates describe purposively selected information units rather than exhaustive semantic coverage. Discrepancies between article versions are not independently verified factual errors.

The findings are constrained by the selected topic categories, sample size, preprocessing decisions, limitations of conventional readability metrics, and interpretive nature of qualitative coding.

Additional considerations concerning sampling bias, annotator agreement, construct validity, preprocessing decisions, and statistical limitations are discussed in the final report.

## Documentation and Resources

### Wikimedia APIs

- [MediaWiki Action API](https://www.mediawiki.org/wiki/API:Main_page)
- [API Etiquette](https://www.mediawiki.org/wiki/API:Etiquette)
- [Category Members API](https://www.mediawiki.org/wiki/API:Categorymembers)
- [API Continuation](https://www.mediawiki.org/wiki/API:Continue)
- [Query API](https://www.mediawiki.org/wiki/API:Query)
- [Page Properties API](https://www.mediawiki.org/wiki/API:Pageprops)
- [Language Links API](https://www.mediawiki.org/wiki/API:Langlinks)
- [Parsing API](https://www.mediawiki.org/wiki/API:Parsing_wikitext)

### Software and Linguistic Resources

- [Python](https://www.python.org/)
- [Jupyter](https://jupyter.org/)
- [Requests](https://requests.readthedocs.io/)
- [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [Textstat](https://github.com/textstat/textstat)
- [NLTK](https://www.nltk.org/)
- [NLTK Data](https://www.nltk.org/data.html)
- [NLTK Data Repository](https://github.com/nltk/nltk_data)
- [CMU Pronouncing Dictionary](https://www.speech.cs.cmu.edu/cgi-bin/cmudict)
- [pandas](https://pandas.pydata.org/docs/)
- [NumPy](https://numpy.org/doc/)
- [SciPy](https://docs.scipy.org/doc/scipy/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [tqdm](https://tqdm.github.io/)
- [nbconvert](https://nbconvert.readthedocs.io/)

## License

The original research code in this repository is licensed
under the [MIT License](LICENSE).

Wikipedia-derived textual data, including article excerpts
and processed article text, is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International
(CC BY-SA 4.0) License](https://creativecommons.org/licenses/by-sa/4.0/),
subject to applicable third-party terms.

Wikidata structured data is available under the
[CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).

## Academic References

Coster, W., & Kauchak, D. (2011). Simple English Wikipedia: A new text simplification task. *Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics: Human Language Technologies*, 665–669. https://aclanthology.org/P11-2117/

Kincaid, J. P., Fishburne, R. P., Jr., Rogers, R. L., & Chissom, B. S. (1975). *Derivation of new readability formulas (Automated Readability Index, Fog Count and Flesch Reading Ease Formula) for Navy enlisted personnel*. Naval Technical Training Command.

Kumar, A., Glazko, K., Sun, Y., Harniss, M., Wang, L. L., & Mankoff, J. (2026). Beyond readability metrics: Plain language priorities in disability advocacy organizations. *Proceedings of the ACM Conference on Fairness, Accountability, and Transparency (FAccT)*. https://doi.org/10.1145/3805689.3806722