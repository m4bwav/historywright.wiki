Every error and odd answer a run of 0.1.0 (commit 6d06bb0) showed on 2026-10-18, with its exact output.

## Exit codes

| Exit | Output | When |
|---|---|---|
| 0 | one JSON object with `"ok": true` | the command did its job; a check can still list `warnings` |
| 1 | one JSON object with `"ok": false` and `error` or `problems` | a refused input, a failed fetch, or a check that found problems (`validate-pack`, `verify sources`) |
| 2 | argparse's usage text on stderr, no JSON | an unknown command, a missing argument or an unknown option |

Exit 2 is the exception to "one JSON object per command": the argument parser stops before hw.py runs.

```sh
python hw.py wd claims
```

<!-- outputs: check -->
```text
[stderr] usage: hw.py wd [-h] [--prop PROP] [--lang LANG] [--limit LIMIT] [--scholarly]
                {search,claims,entity,sparql} value
hw.py wd: error: the following arguments are required: value
```

## Dates

There is no year 0 in BC and AD counting:

```sh
python hw.py cal date "0 AD"
```

```text
{
 "ok": false,
 "error": "historical years start at 1 (there is no year 0 in BC/AD counting)"
}
```

Roman day counts are refused rather than guessed (before 2026-10-18 this input failed with "cannot read a year"):

```sh
python hw.py cal date "Ides of March 44 BC"
```

```text
{
 "ok": false,
 "error": "cannot read 'Ides of March 44 BC': Roman day counts (Kalends, Nones, Ides) are not read; give the day of the month (the Ides of March are 15 March: '15 March 44 BC')"
}
```

Islamic month names are not read. Before 2026-10-18 this input came back as the year AD 1 (labelled "1 AD 1") with no warning:

```sh
python hw.py cal date "1 Muharram 1 AH"
```

```text
{
 "ok": false,
 "error": "cannot read '1 Muharram 1 AH': AUC and AH dates are a year ('AUC 709', '709 AUC', 'AH 1300') or a tabular year-month-day ('AH 1300-09-01'); month names of those calendars are not read"
}
```

Words the parser does not use are listed in `notes`, so a reading can be checked. "c." (circa) is one of them: `cal date` gives the year, not an approximate date. Write EDTF's `~` yourself (`-0099~`) when the date is approximate.

```sh
python hw.py cal date "c. 100 BC"
```

The output begins:

```text
 "input": "c. 100 BC",
 "read_as": {
  "astronomical_year": -99,
  "month": null,
  "day": null,
  "calendar": "julian",
  "label": "100 BC"
 },
 "precision": "year",
```

and ends with the note:

```text
 "notes": [
  "ignored words: c. (check the reading)"
 ]
```

Two more:

- Before 2026-10-18, `"709 AUC"` and `"1300 AH"` (the year first) were read as AD 709 and AD 1300 with no warning, and `"AH 1300"` gave the days of 1882 instead of those of AH 1300. Both are fixed on main ([How dates are computed](How-Dates-Are-Computed#roman-and-islamic-years)).
- `read_as` for an AH year shows the Western year it begins in (`"label": "1882"` for AH 1300). Read `jdn` and `edtf` for the year's real extent.

## Not a QID

`wd claims`, `wd entity` and `verify qid` take only a QID, never a name:

```sh
python hw.py wd claims Caesar
```

```text
{
 "ok": false,
 "error": "not a QID: 'Caesar' (discover it with wd search first; never invent one)"
}
```

## Rate limits and blocked sites

- A 401, 403 or 429 is reported as `unknown`, never as a missing page. Before 0.1.0 the Wayback Machine's availability API answered 429 to every request at hw.py's half-second pace, so a missing page with no archive came back `unknown`; 0.1.0 waits 4 seconds per Internet Archive request and got answers ([How claims are checked](How-Claims-Are-Checked#urls-live-dead-likely-hallucinated-or-unknown)).
- Without a contact address, Wikimedia allows 10 requests a minute; with one, 200. hw.py keeps a per-host pace across separate runs (`pace.json` in the home folder) and waits up to 30 seconds before a request. Set a contact before long sessions ([Getting started](Getting-Started#keys)).
- Some servers refuse a User-Agent that names a library. hw.py's agent names the tool, its repository and the contact, and no library.

## Duplicate Wayback captures

The Wayback Machine's capture index lists some captures more than once. `src wayback microsoft.com --limit 3` returned the same 1996 capture three times ([Commands](Commands#registry-sources)). Ask for more results, or read the dates. The query `src` sends also asks for 10 rows, whatever `--limit` says; `--limit` cuts the list afterwards.

## Gazetteer order

Each gazetteer ranks its own results. Pleiades lists Alesiai in Lakonia before Caesar's Alesia in Gaul ([Commands](Commands#places)), so read every result and its description before taking a coordinate.

## Windows consoles

Windows consoles default to the cp1252 code page, which cannot print 康熙. hw.py switches its own output to UTF-8. A script of yours that reads hw.py's output, or prints Chinese characters itself, needs `PYTHONIOENCODING=utf-8`.

## Python 3.13 and old certificates

Python 3.13 and later reject some archive certificates that curl accepts ("Missing Subject Key Identifier"). On that error only, `cal setup` retries once with the strict check off (the chain and host name are still checked), then falls back to DILA's copy of the same data on GitHub.

## Keys

Keys are never printed in full: `keys status` shows whether each is set and, for a set key, only its last characters. OpenAlex and WHG keys travel in an `Authorization` header, and any `key=`, `api_key=`, `wskey=` or `token=` value in a URL is hidden in the fetch log and in `src` output.
