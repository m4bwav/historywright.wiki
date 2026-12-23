<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `hw.py` 0.8.3, printed from the tool's own help.

| command | what it does |
|---|---|
| [`doctor`](#doctor) | what works here: Python, home folder, contact, keys, date tables, registry |
| [`wd`](#wd) | Wikidata: full statements with precision, calendar, rank and references |
| [`wp`](#wp) | Wikipedia as a finder: the item behind a title, the references under a sentence |
| [`place`](#place) | where a place was: Pleiades, CHGIS, World Historical Gazetteer, Wikidata |
| [`oa`](#oa) | OpenAlex: search the scholarship |
| [`doi`](#doi) | look a DOI up in Crossref, then OpenAlex, and say whether each detail matches |
| [`src`](#src) | search any source of the registry that answers in JSON: museums, libraries, archives |
| [`cal`](#cal) | dates in code: Julian and Gregorian, BCE, old and new style, Islamic, East Asian eras |
| [`cache`](#cache) | answers already researched, with sources and retrieval dates |
| [`verify`](#verify) | check a URL, quote, DOI, Wikidata id, sources.json or a whole answer |
| [`fetch`](#fetch) | read a page, keep its text in the run's page store and find terms in it |
| [`pack`](#pack) | start a research pack, add a reference to it or export its citations |
| [`validate-pack`](#validate-pack) | check a research pack |
| [`probe`](#probe) | call every registry address, to catch moves between refreshes |
| [`keys`](#keys) | the optional free keys: which are set, and set one |
| [`lint`](#lint) | check the source registry and the era outline |

## doctor

What works here: Python, home folder, contact, keys, date tables, registry

<details><summary>Usage and options</summary>

```text
usage: hw.py doctor [-h] [--net]

options:
  -h, --help  show this help message and exit
  --net
```

</details>

## wd

Wikidata: full statements with precision, calendar, rank and references

<details><summary>Usage and options</summary>

```text
usage: hw.py wd [-h] [--prop PROP] [--lang LANG] [--limit LIMIT] [--scholarly] [--v1]
                {search,claims,entity,sparql} value

positional arguments:
  {search,claims,entity,sparql}
  value

options:
  -h, --help            show this help message and exit
  --prop PROP           comma list, e.g. P569,P570
  --lang LANG
  --limit LIMIT
  --scholarly           the scholarly-articles graph
  --v1                  the old Blazegraph service, until June 2027
```

</details>

## wp

Wikipedia as a finder: the item behind a title, the references under a sentence

<details><summary>Usage and options</summary>

```text
usage: hw.py wp [-h] [--near NEAR] [--lang LANG] [--limit LIMIT]
                {summary,refs,search,assess} value

positional arguments:
  {summary,refs,search,assess}
  value

options:
  -h, --help            show this help message and exit
  --near NEAR           only references cited in the sentence holding this phrase
  --lang LANG
  --limit LIMIT
```

</details>

## place

Where a place was: Pleiades, CHGIS, World Historical Gazetteer, Wikidata

<details><summary>Usage and options</summary>

```text
usage: hw.py place [-h] [--source {auto,pleiades,chgis,whg,wikidata,ohm}] [--year YEAR]
                   [--limit LIMIT]
                   {search,pleiades} value

positional arguments:
  {search,pleiades}
  value

options:
  -h, --help            show this help message and exit
  --source {auto,pleiades,chgis,whg,wikidata,ohm}
  --year YEAR
  --limit LIMIT
```

</details>

## oa

OpenAlex: search the scholarship

<details><summary>Usage and options</summary>

```text
usage: hw.py oa [-h] [--page PAGE] [--limit LIMIT] [--filter FILTER] {search} value

positional arguments:
  {search}
  value

options:
  -h, --help       show this help message and exit
  --page PAGE
  --limit LIMIT
  --filter FILTER
```

</details>

## doi

Look a DOI up in Crossref, then OpenAlex, and say whether each detail matches

<details><summary>Usage and options</summary>

```text
usage: hw.py doi [-h] [--title TITLE] [--author AUTHOR] [--year YEAR] doi

positional arguments:
  doi

options:
  -h, --help       show this help message and exit
  --title TITLE
  --author AUTHOR
  --year YEAR
```

</details>

## src

Search any source of the registry that answers in JSON: museums, libraries, archives

<details><summary>Usage and options</summary>

```text
usage: hw.py src [-h] [--limit LIMIT] [--detail DETAIL] id query

positional arguments:
  id
  query

options:
  -h, --help       show this help message and exit
  --limit LIMIT
  --detail DETAIL  fetch the detail record for the first N results
```

</details>

## cal

Dates in code: Julian and Gregorian, BCE, old and new style, Islamic, East Asian eras

<details><summary>Usage and options</summary>

```text
usage: hw.py cal [-h] [--cal {auto,julian,gregorian}] [--country COUNTRY] [--cjk] [--force]
                 {date,jdn,span,era,cjk,setup} [value] [value2]

positional arguments:
  {date,jdn,span,era,cjk,setup}
  value
  value2

options:
  -h, --help            show this help message and exit
  --cal {auto,julian,gregorian}
  --country COUNTRY     civil calendar in force: GB, US, RU, SE, FR, GR, JP, CN, KR, TR, ...
  --cjk                 also give concurrent Chinese, Japanese and Korean dates
  --force
```

</details>

## cache

Answers already researched, with sources and retrieval dates

<details><summary>Usage and options</summary>

```text
usage: hw.py cache [-h] [--max-age MAX_AGE] {get,put,list} [value]

positional arguments:
  {get,put,list}
  value

options:
  -h, --help         show this help message and exit
  --max-age MAX_AGE
```

</details>

## verify

Check a URL, quote, DOI, Wikidata id, sources.json or a whole answer

<details><summary>Usage and options</summary>

```text
usage: hw.py verify [-h] [--url URL] [--quote QUOTE] [--refetch] [--title TITLE] [--author AUTHOR]
                    [--year YEAR] [--label LABEL] [--offline] [--any-url]
                    {url,quote,doi,qid,sources,answer} [values ...]

positional arguments:
  {url,quote,doi,qid,sources,answer}
  values

options:
  -h, --help            show this help message and exit
  --url URL
  --quote QUOTE
  --refetch
  --title TITLE
  --author AUTHOR
  --year YEAR
  --label LABEL
  --offline             sources: structure only, no network
  --any-url             sources: do not require each URL in the fetch log
```

</details>

## fetch

Read a page, keep its text in the run's page store and find terms in it

<details><summary>Usage and options</summary>

```text
usage: hw.py fetch [-h] [--find FIND] [--refetch] url

positional arguments:
  url

options:
  -h, --help   show this help message and exit
  --find FIND  a word or phrase to count and show in context; repeatable; pre-1800 long-s
               spellings are tried too ('shot' as 'fhot')
  --refetch
```

</details>

## pack

Start a research pack, add a reference to it or export its citations

<details><summary>Usage and options</summary>

```text
usage: hw.py pack [-h] [--question QUESTION] [--name NAME] [--period PERIOD] [--commercial]
                  [--mechanism] [--image IMAGE] [--page PAGE] [--title TITLE] [--licence LICENCE]
                  [--object-date OBJECT_DATE] [--place PLACE] [--accession ACCESSION]
                  [--institution INSTITUTION] [--author AUTHOR] [--ia IA] [--canvas CANVAS]
                  [--size SIZE]
                  {init,add-ref,csl} dir

positional arguments:
  {init,add-ref,csl}
  dir

options:
  -h, --help            show this help message and exit
  --question QUESTION
  --name NAME
  --period PERIOD
  --commercial
  --mechanism           init: a machine or a building with machinery; anachronism.md gets the
                        Mechanism section
  --image IMAGE
  --page PAGE
  --title TITLE
  --licence LICENCE
  --object-date OBJECT_DATE
  --place PLACE
  --accession ACCESSION
  --institution INSTITUTION
  --author AUTHOR
  --ia IA               add-ref: an Internet Archive item id; --canvas picks the page (its IIIF
                        manifest)
  --canvas CANVAS       add-ref: 1-based canvas (page) in a IIIF manifest or --ia item
  --size SIZE           add-ref: IIIF images, long side in pixels (default 2000)
```

</details>

## validate-pack

Check a research pack

<details><summary>Usage and options</summary>

```text
usage: hw.py validate-pack [-h] [--network] dir

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
  --network   also re-read every quote and DOI
```

</details>

## probe

Call every registry address, to catch moves between refreshes

<details><summary>Usage and options</summary>

```text
usage: hw.py probe [-h] [--only ONLY]

options:
  -h, --help   show this help message and exit
  --only ONLY
```

</details>

## keys

The optional free keys: which are set, and set one

<details><summary>Usage and options</summary>

```text
usage: hw.py keys [-h] [--email EMAIL] [--yes] [--token TOKEN] [--set SET] [--no-browser]
                  [--offline]
                  {status,openalex,whg,contact}

positional arguments:
  {status,openalex,whg,contact}

options:
  -h, --help            show this help message and exit
  --email EMAIL
  --yes
  --token TOKEN
  --set SET
  --no-browser
  --offline
```

</details>

## lint

Check the source registry and the era outline

<details><summary>Usage and options</summary>

```text
usage: hw.py lint [-h] [--ids]

options:
  -h, --help  show this help message and exit
  --ids
```

</details>
