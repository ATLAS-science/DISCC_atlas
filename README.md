# DISCC Authors Atlas

**Open the atlas: https://atlas-science.github.io/DISCC_atlas/**

A map of the people of **DISCC, the Workshop on Data Integrity and Secure Cloud Computing**: a workshop on two worries about computing in the cloud: is the result right, and does nobody else see the data.

- Every circle is a person who took part in DISCC.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at DISCC.
Type a name or a word of a title in the search box.

## A workshop with several hosts

DISCC has its own organizers. It met with MICRO in 2022 and 2023, and with HPCA in 2025.

| Host | Conference | Years in this atlas |
|---|---|---|
| MICRO | The IEEE/ACM International Symposium on Microarchitecture | 2022, 2023 |
| HPCA | The IEEE International Symposium on High-Performance Computer Architecture | 2025 |

## Where the data come from

- The programme comes from the pages of the workshop (https://dtrilla.github.io/discc-workshop-2022/, https://dtrilla.github.io/discc-workshop-2023/, https://disccworkshop.org/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
