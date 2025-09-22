
# Last.fm Music Recommender (HetRec 2011)

A learning-first project that implements **item–item** and **user–user** collaborative filtering on the **HetRec 2011 Last.fm 2K** dataset, with clean artifacts you can extend to **matrix factorization**, **content-based**, and **hybrid** recommenders.

## Project Structure
```
lastfm-recommender/
├─ notebooks/
│  └─ 01_lastfm_setup_and_cf.ipynb
├─ artifacts/                # saved matrices & lookup tables
├─ hetrec2011-lastfm-2k/     # place the unzipped .dat files here (not tracked by git)
├─ README.md
└─ .gitignore
```

## Data
Download the dataset from GroupLens (HetRec 2011 – Last.fm 2k) and unzip into `hetrec2011-lastfm-2k/`.

## Environment
```
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -U pandas numpy scipy scikit-learn tqdm jupyter
```

## Run
Open Jupyter and run the notebook in order:
```
jupyter lab
# then open notebooks/01_lastfm_setup_and_cf.ipynb
```

## What You'll Get
- Sparse **user×item** matrix (CSR) built from implicit feedback (play counts)
- Working **similar-artists** function (item–item cosine)
- Working **personalized recommendations** (user–user CF)
- Saved artifacts in `artifacts/`:
  - `user_item_csr.npz`
  - `artist_lookup.csv`
  - `user_index.csv`, `artist_index.csv`

## Next Steps
- Add **Matrix Factorization** (ALS with `implicit`, or SVD with `surprise`)
- Pull **tags** to build **content-based** similarities
- Build a **hybrid** scorer (weighted CF + CBF)
- Implement **evaluation** (Precision@K, Recall@K, NDCG)
- Ship a **Streamlit** demo

## Resume Blurb (Template)
- Built a music recommender on HetRec 2011 (Last.fm 2k) using user–item implicit feedback.
- Implemented item–item and user–user collaborative filtering; saved artifacts for MF and hybrid extensions.
- Achieved top-N recommendations with cosine similarity on sparse CSR matrices; prepared evaluation pipeline for Precision@K/Recall@K.
