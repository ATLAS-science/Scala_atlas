# Scala Authors Atlas

**Open the atlas: https://atlas-science.github.io/Scala_atlas/**

A map of the people of **Scala, the ACM SIGPLAN Scala Symposium**: a meeting on Scala, a programming language that joins two styles: programming with objects and programming with functions.

- Every circle is a person who took part in Scala.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at Scala.
Type a name or a word of a title in the search box.

## Where it was held

Scala has its own organizers. It met with several conferences on programming languages: ECOOP, PLDI, SPLASH and ICFP.

| Host | Conference | Years in this atlas |
|---|---|---|
| ECOOP | The European Conference on Object-Oriented Programming | 2013, 2014, 2019, 2022 |
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2015 |
| SPLASH | The ACM SIGPLAN Conference on Systems, Programming, Languages, and Applications: Software for Humanity | 2016, 2017, 2020, 2021 |
| ICFP | The ACM SIGPLAN International Conference on Functional Programming | 2018 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/scala/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the first three meetings (2010 to 2012), the chairs of 2013 and 2022, and the talks without a paper.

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
