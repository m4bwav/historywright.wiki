Every `hw.py` command, with output from 0.6.0 (commit 1288691) run on 2026-11-02 on Ubuntu (WSL) and Windows 11 with Python 3.14; the two runs printed the same answers, apart from path separators. `hw.py` is `skills/historywright/scripts/hw.py`; the commands below are written `python hw.py` for short. Each prints one JSON object and exits 0, or prints `{"ok": false, "error": ...}` and exits 1 ([Errors and edge cases](Errors-and-Edge-Cases) has the exceptions).

The outputs come from live public sources (Wikidata, Wikipedia, Pleiades, CHGIS, OpenAlex, Crossref, the Wayback Machine), read with no keys and no contact address. Your answers will differ where those sources have been edited since.

## All commands and options

| Command | Options | Does |
|---|---|---|
| `doctor` | `--net` | Python, home folder, contact, keys, registry, era outline, the East Asian table, cache size, and a to-do list |
| `wd search NAME` | `--lang` (en), `--limit` (7) | Wikidata items for a name: QID, label, description |
| `wd claims QID` | `--prop P569,P570`, `--lang` | every statement with rank, the decoded date, qualifiers and references, plus notes |
| `wd entity QID` | `--lang` | label, description, aliases and Wikipedia titles |
| `wd sparql QUERY_OR_FILE` | `--scholarly`, `--limit` | the Wikidata Query Service (main or scholarly graph); warns on `wdt:` with time properties |
| `wp summary TITLE`, `wp search QUERY`, `wp assess TITLE` | `--lang` | the article's extract and QID; article search; quality class and redirects |
| `wp refs TITLE` | `--near PHRASE`, `--lang`, `--limit` (40) | the article's footnotes, or only those cited in the sentence that holds the phrase |
| `place search NAME` | `--source auto\|pleiades\|chgis\|whg\|wikidata\|ohm`, `--year N`, `--limit` (5) | gazetteer hits with `[lon, lat]`; `ohm` (OpenHistoricalMap) only when named |
| `place pleiades ID` | | one Pleiades place |
| `oa search TOPIC` | `--page N`, `--limit` (10), `--filter` | OpenAlex works; page 2 and later need the free key |
| `doi DOI` | `--title`, `--author`, `--year` | Crossref, then OpenAlex; `all_match` says whether every detail given matches, and the warning says when only the year differs |
| `src ID QUERY` | `--limit` (10), `--detail N` | any registry source with a JSON search; `--detail` fetches the first N records |
| `cal date DATE` | `--cal auto\|julian\|gregorian`, `--country CC`, `--cjk` | one date read into every calendar ([How dates are computed](How-Dates-Are-Computed)) |
| `cal jdn N`, `cal span START END`, `cal era NAME`, `cal cjk DATE`, `cal setup` | `--cjk`, `--force` (setup) | one Julian Day's readings; the exact length between two dates; East Asian eras |
| `cache get QUESTION`, `cache put FILE`, `cache list` | `--max-age DAYS` | saved answers with their sources |
| `verify url URL...` | | live, dead, likely_hallucinated or unknown ([How claims are checked](How-Claims-Are-Checked)) |
| `verify quote` | `--url`, `--quote`, `--refetch` | is the quote a span of the page (web pages and PDFs) |
| `fetch URL` | `--find WORD` (repeatable), `--refetch` | read a page into the run's page store and fetch log without a quote, write its text to a `.txt` file, and count each `--find` term in context, also in long-s spellings ("fhot" for "shot") |
| `verify doi DOI`, `verify qid QID` | `--title --author --year`; `--label` | does the reference exist and match |
| `verify sources FILE` | `--offline`, `--any-url` | every source fetched, every quote on its page, independence |
| `pack init DIR`, `pack add-ref DIR`, `pack csl DIR` | `--question`, `--name`, `--period`, `--commercial`, `--mechanism`; the add-ref fields, with `--canvas`, `--ia` and `--size` for IIIF and Internet Archive pages (0.5.0) | the [research pack](The-Research-Pack) |
| `validate-pack DIR` | `--network` | the pack contract |
| `probe` | `--only ID,ID` | call registry endpoints; ok, moved, gone, blocked, unreachable |
| `keys status`, `keys contact`, `keys openalex`, `keys whg` | `--set`, `--email`, `--yes`, `--token`, `--no-browser`, `--offline` | optional free keys |
| `lint` | `--ids` | registry and era outline checks |

Environment: `HW_HOME` moves the home folder (default: a `.historywright` folder in the working directory when one exists, else `~/.historywright`); `HW_CONTACT`, `OPENALEX_API_KEY` and `WHG_TOKEN` override the config file; `HW_FIXTURES` and `HW_RECORD` replay and record HTTP for tests ([Development](Development#recording-fixtures)).

## Wikidata

Find the item first. hw.py never accepts a guessed QID ([Errors and edge cases](Errors-and-Edge-Cases#not-a-qid)).

```sh
python hw.py wd search "Julius Caesar" --limit 3
```

```text
{
 "ok": true,
 "api": "wbsearchentities",
 "query": "Julius Caesar",
 "results": [
  {
   "qid": "Q1048",
   "label": "Julius Caesar",
   "description": "Roman general and dictator"
  },
  {
   "qid": "Q215750",
   "label": "Julius Caesar",
   "description": "play by William Shakespeare"
  },
  {
   "qid": "Q1409",
   "label": "Caligula",
   "description": "third Roman emperor (37–41)"
  }
 ]
}
```

`wd claims` prints every statement, not only the best-ranked one that a plain query returns. For Caesar's date of birth there are four. The preferred statement, at month precision:

```sh
python hw.py wd claims Q1048 --prop P569
```

```text
    "rank": "preferred",
    "value": {
     "time": {
      "raw": "-0100-07-12T00:00:00Z",
      "calendar": "julian",
      "precision": "month",
      "as_written": "July 100 BC",
      "edtf": "-0099-07",
      "jdn": [
       1685080,
       1685110
      ],
      "flags": [
       "before 45 BC: Roman republican calendar date"
      ]
     }
    },
```

Its qualifiers give the earliest and latest dates (12 and 13 July 100 BC) and the sourcing circumstance "disputed". The third statement is Mommsen's 102 BC, at year precision, also flagged disputed, with its reference to a JSTOR article (the `labels` block of the output names `Q1420342` as JSTOR):

```text
    "rank": "normal",
    "value": {
     "time": {
      "raw": "-0102-00-00T00:00:00Z",
      "calendar": "julian",
      "precision": "year",
      "as_written": "102 BC",
      "edtf": "-0101",
      "jdn": [
       1684168,
       1684532
      ],
      "flags": [
       "before 45 BC: Roman republican calendar date"
      ]
     }
    },
    "qualifiers": {
     "P1480": [
      {
       "qid": "Q18912752"
      }
     ]
    },
    "sourcing_circumstances": [
     "disputed"
    ],
    "references": [
     {
      "stated_in": [
       "Q1420342"
      ],
      "other": {
       "P888": [
        {
         "value": "295588"
        }
       ]
      },
      "wikimedia_import_only": false
     }
    ],
    "referenced": true
```

The output ends with the labels of every property and item it mentions, and these notes:

```text
  "Q50358336": "datos.bne.es",
  "Q57255702": "The Oxford Encyclopedia of Ancient Greece and Rome",
  "Q746368": "Great Norwegian Encyclopedia"
 },
 "notes": [
  "P569 has 4 statements: a truthy (wdt:) read would show only the best-ranked one",
  "P569 carries a disputed flag: report the alternatives and who holds each"
 ],
 "url": "https://www.wikidata.org/wiki/Q1048"
```

`verify qid` proves an item exists and carries the label you expect:

```sh
python hw.py verify qid Q1048 --label "Julius Caesar"
```

```text
{
 "ok": true,
 "qid": "Q1048",
 "exists": true,
 "label": "Julius Caesar",
 "label_match": true
}
```

## Wikipedia

Wikipedia is a finder, never a source. `wp refs --near` returns the footnotes cited in the one sentence that holds the phrase, so the agent can open what the sentence rests on:

```sh
python hw.py wp refs "Microsoft" --near "April 4, 1975"
```

```text
{
 "ok": true,
 "title": "Microsoft",
 "references_total": 350,
 "url": "https://en.wikipedia.org/wiki/Microsoft",
 "role": "finder: read each reference and cite it, not the article",
 "sentence": "Gates and Allen established Microsoft on April 4, 1975, with Gates as CEO, and Allen suggested the name \"Micro-Soft\", short for micro-computer software.",
 "references": [
  {
   "id": "cite_note-BBCTL-6",
   "text": "\"Bill Gates: A Timeline\" . BBC News Online . BBC. July 15, 2006. Archived from the original on June 22, 2006 . Retrieved July 17, 2010 .",
   "links": [
    "https://news.bbc.co.uk/2/hi/business/5085630.stm",
    "https://web.archive.org/web/20060622201711/http://news.bbc.co.uk/2/hi/business/5085630.stm"
   ],
   "dois": [],
   "isbns": []
  },
  {
   "id": "cite_note-7",
   "text": "Schlender, Brent (October 2, 1995). \"Bill Gates & Paul Allen Talk Check Out The Ultimate Buddy Act in Business History\" . Fortune . Time Inc. Archived from the original on May 3, 2011 . Retrieved April 25, 2011 .",
   "links": [
    "https://web.archive.org/web/20110503155554/http://money.cnn.com/magazines/fortune/fortune_archive/1995/10/02/206528/index.htm",
    "https://money.cnn.com/magazines/fortune/fortune_archive/1995/10/02/206528/index.htm"
   ],
   "dois": [],
   "isbns": []
  },
  {
   "id": "cite_note-8",
   "text": "Allen, Paul (2011). Paul Allen: Idea Man . Penguin Group. p. 91. ISBN 978-0-14-196938-1 .",
   "links": [
    "https://books.google.com/books?isbn=0141969385"
   ],
   "dois": [],
   "isbns": [
    "978-0-14-196938-1"
   ]
  }
 ]
}
```

## Places

`place search` with no `--source` asks Pleiades and Wikidata, adds CHGIS when the name is written in Chinese characters, and adds the World Historical Gazetteer when a WHG token is set. OpenHistoricalMap is asked only when named (`--source ohm`). Coordinates are always `[lon, lat]`. Results come back in each gazetteer's own order, so read them all: for "Alesia", Pleiades lists a settlement in Lakonia first and Caesar's Gallic oppidum third.

```sh
python hw.py place search "Alesia" --source pleiades --limit 3
```

```text
{
 "ok": true,
 "query": "Alesia",
 "year": null,
 "sources": [
  "pleiades"
 ],
 "results": [
  {
   "source": "pleiades",
   "id": "570063",
   "name": "Alesiai",
   "names": [
    "Aghios Ioannis, Ag. Ioannis",
    "Alesiai"
   ],
   "coord": [
    22.40706598528756,
    37.05047157349865
   ],
   "types": [
    "settlement",
    "settlement-modern"
   ],
   "periods": [
    "twenty-first-ce"
   ],
   "description": "An ancient settlement of Lakonia, mentioned by Pausanias and placed by him to the southwest of Sparta. It is probably to be localized in the vicinity of modern Ag. Ioannis.",
   "url": "https://pleiades.stoa.org/places/570063",
   "licence": "CC BY 3.0 (Pleiades)"
  },
  {
   "source": "pleiades",
   "id": "573070",
   "name": "Alesiaion/Aleision",
   "names": [
    "Alesiaion",
    "Aleision"
   ],
   "coord": null,
   "types": [
    "settlement"
   ],
   "periods": [],
   "description": "An ancient settlement, attested by literary or documentary sources, whose precise location cannot be determined today",
   "url": "https://pleiades.stoa.org/places/573070",
   "licence": "CC BY 3.0 (Pleiades)"
  },
  {
   "source": "pleiades",
   "id": "177434",
   "name": "Alesia",
   "names": [
    "Alesia",
    "Alise-Ste.-Reine"
   ],
   "coord": [
    4.503884,
    47.536622
   ],
   "types": [
    "settlement"
   ],
   "periods": [],
   "description": "A Gallic oppidum, the site of Caesar's defeat of Vercingetorix, and afterward a Gallo-Roman town.",
   "url": "https://pleiades.stoa.org/places/177434",
   "licence": "CC BY 3.0 (Pleiades)"
  }
 ],
 "errors": [],
 "note": "coordinates are [lon, lat]"
}
```

`--year` asks CHGIS for the place as it was named and governed in that year:

```sh
python hw.py place search "長安" --source chgis --year 700
```

```text
{
 "ok": true,
 "query": "長安",
 "year": 700,
 "sources": [
  "chgis"
 ],
 "results": [
  {
   "source": "chgis",
   "id": "hvd_70625",
   "name": "长安县",
   "transcription": "Changan Xian",
   "years": "666 ~ 702",
   "coord": [
    108.90697,
    34.24642
   ],
   "parent": "京兆府 (Jingzhaofu)",
   "type": "县 (xian)",
   "url": "https://chgis.hudci.org/tgaz/placename/hvd_70625",
   "licence": "CHGIS terms (not redistributable); cite and link"
  }
 ],
 "errors": [],
 "note": "coordinates are [lon, lat]"
}
```

OpenHistoricalMap (`--source ohm`) holds dated borders and places. It matches the exact name or English name, keeps the features that existed in `--year` (a negative year is BC) and gives each one's `start_date`, `end_date`, kind and QID. It is never part of the default search: it is crowd-sourced (tier 3), and its query service gives each client only two request slots. A 429 answer says to wait 30 seconds.

```sh
python hw.py place search "Kingdom of Prussia" --source ohm --year 1800 --limit 2
```

<!-- outputs: skip (run from main at f890f1c on 2026-10-18 for this page; not in the verifier program) -->
```text
{
 "ok": true,
 "query": "Kingdom of Prussia",
 "year": 1800,
 "sources": [
  "ohm"
 ],
 "results": [
  {
   "source": "ohm",
   "id": "node/2092843089",
   "name": "Königreich Preußen",
   "name_en": "Kingdom of Prussia",
   "start_date": "1772-09-22",
   "end_date": "1867-07-01",
   "kind": "place=country",
   "wikidata": null,
   "coord": [
    16.84203,
    53.5990315
   ],
   "url": "https://www.openhistoricalmap.org/node/2092843089",
   "licence": "CC0 (OpenHistoricalMap; a license tag on a feature overrides)"
  },
  {
   "source": "ohm",
   "id": "relation/2748626",
   "name": "Königreich Preußen",
   "name_en": "Kingdom of Prussia",
   "start_date": "1795-10-24",
   "end_date": "1802-10-08",
   "kind": "boundary=administrative",
   "wikidata": "Q27306",
   "coord": [
    15.1413486,
    51.3722236
   ],
   "url": "https://www.openhistoricalmap.org/relation/2748626",
   "licence": "CC0 (OpenHistoricalMap; a license tag on a feature overrides)"
  }
 ],
 "errors": [],
 "note": "coordinates are [lon, lat]"
}
```

The first hit is the kingdom's label point, dated 1772 to 1867; the second is one of its dated boundaries, 1795 to 1802, which carries the QID.

## Scholarship and DOIs

```sh
python hw.py oa search "Julius Caesar late Roman Republic" --limit 2
```

```text
{
 "ok": true,
 "api": "openalex",
 "keyed": false,
 "count": 6569,
 "page": 1,
 "works": [
  {
   "id": "https://openalex.org/W2970535291",
   "title": "‘Portfolios of Power’: Julius Caesar in the Late Roman Republic",
   "year": 2019,
   "doi": "https://doi.org/10.20381/ruor-23791",
   "type": "dissertation",
   "cited_by": 0,
   "authors": [
    "Giuseppe L. Ficocelli"
   ],
   "venue": "uO Research (University of Ottawa)",
   "oa_url": "http://hdl.handle.net/10393/39548"
  },
  {
   "id": "https://openalex.org/W635603640",
   "title": "Julius Caesar and the late roman republic in the literature of the late 16th century : with especial reference to Shakespeare's Julius Caesar",
   "year": 1964,
   "doi": null,
   "type": "book",
   "cited_by": 0,
   "authors": [
    "Remington Edward. Rose"
   ],
   "venue": "University Microfilms International eBooks",
   "oa_url": null
  }
 ]
}
```

`"keyed": false` means the search ran without the free OpenAlex key, which caps the daily budget and stops at page 1. `doi` checks a reference: here the DOI, author and year are those of the first work above.

```sh
python hw.py doi 10.20381/ruor-23791 --title "Portfolios of Power: Julius Caesar in the Late Roman Republic" --author Ficocelli --year 2019
```

```text
{
 "ok": true,
 "exists": true,
 "record": {
  "source": "openalex",
  "doi": "10.20381/ruor-23791",
  "title": "‘Portfolios of Power’: Julius Caesar in the Late Roman Republic",
  "authors": [
   "Giuseppe L. Ficocelli"
  ],
  "year": 2019,
  "container": "uO Research (University of Ottawa)",
  "type": "dissertation",
  "url": "https://doi.org/10.20381/ruor-23791"
 },
 "match": {
  "title": true,
  "author": true,
  "year": true
 },
 "all_match": true
}
```

Crossref returned no record for this DOI, so the record comes from OpenAlex (`"source": "openalex"`). The same DOI with another title is what a blended reference looks like. When only the year is off, the warning says so and asks for the year printed on the work ([How claims are checked](How-Claims-Are-Checked#references)).

## Registry sources

`src` searches any registry source that has a JSON route; `hw.py lint --ids` lists the ids. The Wayback Machine's capture index for microsoft.com:

```sh
python hw.py src wayback microsoft.com --limit 3
```

```text
{
 "ok": true,
 "source": "wayback",
 "name": "Wayback Machine CDX",
 "tier": 1,
 "licence": "captures of third-party pages; per site",
 "url": "https://web.archive.org/cdx/search/cdx?url=microsoft.com&output=json&limit=10&fl=timestamp,original,statuscode&collapse=digest",
 "count": 3,
 "results": [
  {
   "date": "19961020014044",
   "title": "http://www.microsoft.com:80/",
   "original": "http://www.microsoft.com:80/",
   "status": "200",
   "link": "https://web.archive.org/web/19961020014044/http://www.microsoft.com:80/",
   "url": "https://web.archive.org/web/19961020014044/http://www.microsoft.com:80/"
  },
  {
   "date": "19961022175331",
   "title": "http://www.microsoft.com:80/",
   "original": "http://www.microsoft.com:80/",
   "status": "200",
   "link": "https://web.archive.org/web/19961022175331/http://www.microsoft.com:80/",
   "url": "https://web.archive.org/web/19961022175331/http://www.microsoft.com:80/"
  },
  {
   "date": "19961025122722",
   "title": "http://www.microsoft.com:80/",
   "original": "http://www.microsoft.com:80/",
   "status": "200",
   "link": "https://web.archive.org/web/19961025122722/http://www.microsoft.com:80/",
   "url": "https://web.archive.org/web/19961025122722/http://www.microsoft.com:80/"
  }
 ],
 "mirror_warning": null
}
```

The query asks the index to collapse adjacent identical captures (`collapse=digest`), so these are three different captures. In 0.1.0 the same capture came back three times ([Errors and edge cases](Errors-and-Edge-Cases#duplicate-wayback-captures)).

The Library of Congress's HABS/HAER/HALS collection has its own source, `loc-habs`, for measured drawings and photographs of US buildings and machinery. Each record carries its call number, a contents count and a 1,024-pixel image:

```sh
python hw.py src loc-habs "sawmill" --limit 2
```

```text
{
 "ok": true,
 "source": "loc-habs",
 "name": "HABS/HAER/HALS (Library of Congress)",
 "tier": 1,
 "licence": "public domain (US government documentation; LoC: no known restrictions)",
 "url": "https://www.loc.gov/collections/historic-american-buildings-landscapes-and-engineering-records/?q=sawmill&fo=json&c=10",
 "count": 2,
 "results": [
  {
   "title": "Buttery Sawmill, Silvermine, Fairfield County, CT",
   "url": "https://www.loc.gov/item/ct0117/",
   "id": "http://www.loc.gov/item/ct0117/",
   "call_number": "HABS CONN,1-SILM,1-",
   "contents": "Photo(s): 4 | Measured Drawing(s): 9 | Data Page(s): 4",
   "location": [
    "fairfield county",
    "connecticut",
    "silvermine"
   ],
   "image": "https://tile.loc.gov/storage-services/service/pnp/habshaer/ct/ct0100/ct0117/photos/022529pv.jpg#h=732&w=1024"
  },
  {
   "title": "Sawmill, U.S. Route 11, Sperryville, Rappahannock County, VA",
   "url": "https://www.loc.gov/item/va0880/",
   "id": "http://www.loc.gov/item/va0880/",
   "call_number": "HABS VA,79-SPER.V,2-",
   "contents": "Photo(s): 3",
   "location": [
    "rappahannock county",
    "sperryville",
    "virginia"
   ],
   "image": "https://tile.loc.gov/storage-services/service/pnp/habshaer/va/va0800/va0880/photos/305482pv.jpg#h=1024&w=743"
  }
 ],
 "mirror_warning": null
}
```

The Digital Public Library of America has its own source, `dpla`, for records from US libraries, archives and museums. It needs a free key ([Getting started](Getting-Started#keys)); without one it fails with the key's name. Each record carries the holder, the rights category, the holder's page and the DPLA record link. Run by hand from 0.6.0 with a key on 2026-11-02, not by the page verifier, which runs without keys; the key is masked in `url`:

```sh
python hw.py src dpla "sawmill" --limit 2
```

<!-- outputs: skip (keyed, run by hand 2026-11-02) -->
```text
{
 "ok": true,
 "source": "dpla",
 "name": "Digital Public Library of America",
 "tier": 2,
 "licence": "metadata CC0; objects per item (rightsCategory, rights)",
 "url": "https://api.dp.la/v2/items?q=sawmill&page_size=10&api_key=***",
 "count": 2,
 "results": [
  {
   "title": "Sawmill, Durango Sawmill",
   "date": "December 1947, December 1947",
   "id": "d2d8cf467cda2106636dd9fffe262885",
   "url": "https://5008.sydneyplus.com/HistoryColorado_ArgusNet_Final/Portal/Portal.aspx?component=AAFG&record=B1359BA2-D963-4A8A-922A-6526BB486581",
   "creator": null,
   "type": "physical object",
   "holder": "History Colorado",
   "rights": "Unspecified Rights Status",
   "image": "http://5008.sydneyplus.com/HistoryColorado_ArgusNet_Final/ViewImage.aspx?template=Image&field=DerivedIma&hash=AB60CC6BEEE2BF7BA64E2BC186F34EB2",
   "link": "https://dp.la/item/d2d8cf467cda2106636dd9fffe262885"
  },
  {
   "title": "Sawmill",
   "date": null,
   "id": "a4e942707c541489dc4e3f209c19017d",
   "url": "https://www.kchistory.org/documents/detail/7282",
   "creator": null,
   "type": null,
   "holder": "Kansas City Public Library",
   "rights": "Unspecified Rights Status",
   "image": "https://images.quartexcollections.com/kchistory/thumbnails/preview/f9373794-b0c9-41a9-b586-9a3e2baf52eb",
   "link": "https://dp.la/item/a4e942707c541489dc4e3f209c19017d"
  }
 ],
 "mirror_warning": null
}
```

"Unspecified Rights Status" means the holder stated none: check the holder's page before reusing an image.

## Reading a page without a quote

`verify url` only checks that a page exists and stores nothing. `fetch` reads the page into the run's page store and fetch log, so `verify sources` accepts it later, and writes its readable text to a `.txt` file. Each `--find` counts a word or phrase and shows it in context. For pre-1800 printing it also tries the long-s spellings that OCR produces ("fhot" for "shot"):

```sh
python hw.py fetch https://en.wikipedia.org/wiki/Ides_of_March --find "Kalends"
```

```text
{
 "ok": true,
 "url": "https://en.wikipedia.org/wiki/Ides_of_March",
 "source_text": "fetched now",
 "chars": 15199,
 "text_file": "<home>/pages/c6c2680d89960149e41dbb938936af69d830d277.txt",
 "finds": [
  {
   "term": "Kalends",
   "spelling": "kalends",
   "count": 1,
   "snippets": [
    "e 13th for most months, but the 15th in March, May, July, and October), and the Kalends (1st of the following month). Originally the Ides were supposed to be determine"
   ]
  }
 ]
}
```

## The cache

The hub saves every answer it researched. The entry is a JSON file with `question`, `reading`, `answer`, `confidence` and `sources`, each source with `url`, `title`, `retrieved` and the supporting `quote`.

```sh
python hw.py cache put entry.json
python hw.py cache get "when was caesar born"
python hw.py cache list
```

`cache put` writes the entry under the home folder:

```text
{
 "ok": true,
 "file": "<home>/cache/when-was-julius-caesar-born.json"
}
```

`cache get` matches the question loosely and returns the entry with its age:

```text
{
 "ok": true,
 "hits": [
  {
   "score": 0.67,
   "file": "<home>/cache/when-was-julius-caesar-born.json",
   "question": "When was Julius Caesar born?",
   "cached": "<today>",
   "age_days": 0.0,
   "answer": "12 or 13 July 100 BC",
   "confidence": "medium",
   "sources": [
    {
     "url": "https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Suetonius/12Caesars/Julius*.html",
     "title": "Suetonius, Life of Julius Caesar 88 (LacusCurtius)",
     "retrieved": "<today>",
     "quote": "He died in the fifty-sixth year of his age"
    }
   ]
  }
 ],
 "note": "a hit is a lead, not an answer: re-read at least one source if it is older than 180 days"
}
```

`cache list`:

```text
{
 "ok": true,
 "count": 1,
 "entries": [
  {
   "question": "When was Julius Caesar born?",
   "cached": "<today>",
   "file": "when-was-julius-caesar-born.json"
  }
 ]
}
```

## Registry checks and the endpoint probe

```sh
python hw.py lint
```

```text
{
 "ok": true,
 "sources": 96,
 "by_tier": {
  "3": 5,
  "1": 56,
  "2": 35
 },
 "by_route": {
  "wd": 2,
  "wp": 1,
  "place": 4,
  "link-out": 62,
  "src": 24,
  "cal": 1,
  "oa": 1,
  "doi": 1
 },
 "era_outline_bytes": 7254,
 "era_outline_band": "green",
 "problems": [],
 "warnings": [
  "dpla: no probe, so endpoint moves go unnoticed"
 ],
 "ids": null
}
```

`probe` calls each source's probe URL at its own pace and saves the result to `probe-latest.json` in the home folder. A refresh of the skills runs it over every source; `--only` takes a few:

```sh
python hw.py probe --only pleiades,chgis
```

```text
{
 "ok": true,
 "date": "<today>",
 "summary": {
  "ok": 2
 },
 "problems": [],
 "probed": 2
}
```

## Keys

```sh
python hw.py keys contact --set you@example.com
```

```text
{
 "ok": true,
 "contact": "you@example.com",
 "user_agent": "historywright/0.6.0 (https://github.com/m4bwav/historywright; you@example.com)"
}
```

Use your own address. Wikimedia allows 10 requests a minute to a client that does not identify itself and 200 to one with a contact in its User-Agent ([Getting started](Getting-Started#keys)).
