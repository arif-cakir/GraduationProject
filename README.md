# Clustering five languages with Word2Vec

[Notebook](Application.ipynb) · [Thesis PDF](Word%20Embeddings%20and%20Language%20Trees.pdf) · [Text sources](data/README.md) · [Türkçe](docs/README.tr.md)

Does switching from Skip-gram to continuous bag of words (CBOW) change which languages cluster together? I compared the two Word2Vec models using Dutch, English, Finnish, German and Italian texts from Dante’s *Divine Comedy*.

**Italian changed groups.** In the saved Skip-gram tree, Italian joins the Dutch–English–German group before Finnish does. In the CBOW tree, Italian and Finnish form a separate pair.

![Dutch and English pair up and then join German in both trees. Only CBOW pairs Italian with Finnish.](docs/language-trees.svg)

*The branches show groupings only. The original plots, including merge distances, appear at the end of the [notebook](Application.ipynb).*

## How I compared the texts

1. **Select words.** I tokenized the texts and removed stopwords with NLTK, then used pandas to select the 50 most frequent remaining words per language.
2. **Build representations.** I used SimAlign with multilingual BERT to compare each list with English, then trained separate 50-dimensional Skip-gram and CBOW models in Gensim. With this input format, Gensim reads each word as a sequence of characters.
3. **Compare trees.** I flattened each model’s vectors and computed cosine similarities with scikit-learn. SciPy’s Ward linkage grouped texts with similar rows in the resulting matrix.

These trees describe one experiment on five texts. The editions cover different passages, and the models have independent coordinate systems. The groupings alone cannot establish language ancestry.

<details>
<summary>How to read the alignment table</summary>

The alignment step uses the English indices from SimAlign to reorder each target list. The table shows the model inputs. Two words in the same row may have different meanings.

</details>

## Run the notebook

The repository includes the texts and saved outputs. To rerun the analysis, start in the repository root with Python 3.12.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m nltk.downloader punkt_tab stopwords wordnet
jupyter lab Application.ipynb
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`. The first run downloads multilingual BERT for SimAlign.

**Reproducibility.** A Python 3.12 rerun completed with different groupings. The diagram above and the saved outputs show the original 2023 run.

## Thesis and follow-up

**Arif Çakır** · Mathematics Engineering, Istanbul Technical University · June 2023

The [thesis](Word%20Embeddings%20and%20Language%20Trees.pdf) introduces the experiment on page 14 and discusses the results on page 26. The [LaTeX source](tex/GradProject.tex) and [original notebook export](docs/Application.html) are also available.

In the [follow-up study](https://github.com/arif-cakir/Word-Embeddings-and-Phylogenetic-Trees), I applied the same clustering idea to bacterial DNA and compared the trees with a taxonomy reference.
