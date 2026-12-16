# Cancer Intervention Tutorial source

This repository holds the source of the Cancer Intervention Tutorial (CIT), a [QIIME 2](https://qiime2.org) tutorial built as a [Jupyter Book 2](https://jupyterbook.org) (mystmd) site.
The built tutorial is published at https://cancer-intervention-tutorial.readthedocs.io/en/latest/, and the [QIIME 2 documentation](https://docs.qiime2.org) embeds its tutorial page.
You don't need this repository to follow the tutorial.

Until 2026 it was the QIIME 2 Cancer Microbiome Intervention Tutorial, and this repository was `qiime2/cancer-microbiome-intervention-tutorial` (GitHub redirects the old address).
It was first a Jupyter Book 1 site that the old QIIME 2 documentation served at `https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/` until that site was retired in 2026.
That version is in this repository's history (its last commit is 7445d86) and in the [archive of the old documentation](https://doi.org/10.5281/zenodo.24082639) (`jupyterbooks.zip`).

## How the book is organized

- `book/cancer-intervention-tutorial.md` is the tutorial.
  It is one page because q2doc's usage examples share results only within a page (mystmd runs q2doc separately for each page), and every step of the tutorial uses results of earlier steps.
- `book/myst.yml` holds the table of contents and the site settings.
- `book/references.bib` holds the citations.
- `book/q2doc-plug.py` connects [q2doc](https://github.com/qiime2/q2doc), which renders the usage examples for each interface and runs them during the build, to mystmd.

The build configuration (`Makefile`, `.readthedocs.yaml`, `environment-files/readthedocs.yml` and `.github/workflows/build-docs.yaml`) follows the [gut-to-soil tutorial](https://github.com/qiime2/gut-to-soil-tutorial)'s.
The workflow builds the book on every pull request and push, and uploads it to Read the Docs (`main` as `latest`, release branches as their release, pull requests from branches of this repository as previews).

## The AWS "Get to Know a Dataset" notebook

`get-to-know-a-dataset-qiime2.ipynb` is a short tour of the `qiime2-data` S3 bucket, which hosts this tutorial's data, for the bucket's entry in the [Registry of Open Data on AWS](https://registry.opendata.aws/qiime2).
It follows AWS's [Get to Know a Dataset](https://github.com/awslabs/open-data-docs/tree/main/get-to-know-a-dataset) template, and the registry links it here on GitHub, which renders it.
It isn't part of the book, so it sits outside `book/`, and only `main`'s copy matters.
Its screenshots of the visualizations it makes, and of a BLAST result, are in `get-to-know-a-dataset-images/`.
It needs the QIIME 2 2026.10 distribution with JupyterLab added to its environment (the notebook says how), downloads about 9 MB, and runs in about a minute.
Its outputs are cleared, as AWS asks: clear them again before committing a change (`jupyter nbconvert --clear-output --inplace get-to-know-a-dataset-qiime2.ipynb`).

## Development instructions

### Create the development environment

```shell
cd cancer-intervention-tutorial
conda env create -n cancer-intervention-tutorial --file environment-files/readthedocs.yml
conda activate cancer-intervention-tutorial
q2doc refresh-cache
```

### Build the book

```shell
make html
```

`make html` runs every command in the tutorial, which takes a while and needs network access to download the tutorial data and the reference data for the taxonomic classifier.
`make preview` renders the usage examples without running them, and `make fast-preview` skips them entirely and is the quickest way to check the text.
`make clean` removes the built site and the results of the usage examples.

`make html` also runs `add_plausible.py` on the build output, before the data are copied in: it adds the snippet for the Plausible site `cancer-intervention-tutorial.readthedocs.io` at https://stats.rachis.org to every page, because the book theme's `analytics_plausible` option can't add the inline `plausible.init()` call that the tracker needs.
The tracker ignores visits from `localhost`, so local builds record nothing; remove the script and its line in the `Makefile` once the theme can add the snippet itself.

### Serve the book locally

```shell
make serve
```
