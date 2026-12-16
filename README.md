# Papers by Year

**Papers by Year** turns the supplied ADARC papers into two independent Streamlit collaboration visualizations: one for 2025 and one for 2026. It uses the maintained PI roster as an allowlist. Within each year, two PIs are connected when both appear as authors on the same supplied paper, and edge weight is that year's number of coauthored publications.

The current source represents:

- 83 reviewed PDF documents
- 78 publications with at least one rostered PI author
- 145 publication–PI authorship records
- 14 rostered PIs represented in those publications
- 2025 view: 41 papers, 12 PIs, and 22 PI coauthor pairs
- 2026 view: 37 papers, 14 PIs, and 28 PI coauthor pairs
- 5 publications with no roster match, retained in `data_source/unmatched_publications.txt`

The combined `Ho-Huang` roster entry is matched to author forms for David D. Ho or Yaoxing Huang, following the maintained PI list. Common bibliographic forms such as `Kwong PD`, `Shapiro L`, `Meyers KA`, and `Yin MT` were reconciled to their roster display names.

## Data sources

`data_source/pi_roster.txt` is the maintained PI allowlist. `data_source/project_participant.txt` is the app-ready UTF-8 tab-separated authorship file. Its legacy internal headers remain:

```text
project	participant
```

In this dataset, `project` means publication title (prefixed with publication date) and `participant` means rostered PI author. Each row is one publication–PI authorship record. `data_source/unmatched_publications.txt` documents supplied papers that did not match any rostered PI.

The app offers two separate year pages:

- **2025 papers**: PI-by-PI count matrix and weighted 2025 coauthorship network.
- **2026 papers**: PI-by-PI count matrix and weighted 2026 coauthorship network.

Selecting a PI or coauthor pair reveals the exact source papers for that year.

A coauthorship edge means that two rostered PIs appear in the author list of the same supplied paper. It does not infer contribution, authorship order, or collaboration beyond the publication record.

## Run locally

Use Python 3.11 or newer:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
./appctl start
```

Manage the local app with:

```sh
./appctl status
./appctl restart
./appctl stop
```

Pass `--port 8502` to use another port. The wrapper writes PID records and logs under the ignored `.run/` directory.

The prebuilt Cytoscape browser bundles are committed in `frontend/dist/`. After changing a network component:

```sh
npm --prefix frontend ci
npm --prefix frontend run build
```

Run validation with:

```sh
.venv/bin/python -m unittest discover -s tests -v
npm --prefix frontend test
```

## Deploy

Connect this public repository to Streamlit Community Cloud and choose `app.py` as the entry point. The deployed app exposes publication titles and rostered PI names from the maintained TSV files.
