## Why not let the model answer from memory?

Models answer history questions fluently and wrongly in predictable ways. They cite references that do not exist or do not say what they are cited for. They recall dates instead of computing them (year 0, Old Style, Roman dates). And they count several websites as agreeing when all of them copied Wikipedia. Each failure is a rule in the skills, with its source in [RESEARCH.md](https://github.com/m4bwav/historywright/blob/main/RESEARCH.md). In the evals, runs without the skill missed Mommsen's 102 BC for Caesar and Qianlong's rule to 1799 in every run ([The skills](The-Skills#what-the-evals-measured)).

## Does it need Claude Code?

No. The skills are plain Agent Skills folders, and `hw.py` is a Python script any agent can run. The evals ran in Claude Code; GitHub Copilot, Cursor and Codex read the same folders, but no run with them is recorded ([Getting started](Getting-Started#install)).

## Do I need any keys or accounts?

No. Every command works without them. A contact address raises Wikimedia's limit from 10 to 200 requests a minute, and the free OpenAlex key and WHG token add scholarship pages and worldwide places ([Getting started](Getting-Started#keys)). The skills never sign up for anything, pay, or request a key without your yes.

## Does it use paid databases?

No. Paid and gated sources (the ctext.org API, JSTOR, the Oxford Classical Dictionary and the like) are never queried; the registry lists them as places a person can look, with their access status.

## What leaves my machine?

Only the requests the command you ran needs, to the public sources it names, with a User-Agent that carries the tool's name and your contact address if you set one. There is no historywright server. Keys, the answer cache, the fetch log and the pages read stay in the home folder (`~/.historywright`).

## Why does an answer start with "Unverified:"?

The sources could not be reached, or the only support was Wikipedia and pages that copy it. The answer then says what it found and what would settle the question, and nothing is filled in from memory.

## Why does a date answer come as a range?

Because the sources disagree or are imprecise. Caesar's birth is "12 or 13 July 100 BC": one source gives each day. A date at month or year precision covers every day in it, and `cal date` prints the first and last as `jdn`.

## Why does it say "proleptic"?

A proleptic date is one written in a calendar that was not yet in use: any Gregorian date before 15 October 1582, or any Julian date before 45 BC, when Rome still used its republican calendar. The day is right by the calendar's rules, but no one at the time wrote it that way.

## How many sources does it know?

The registry holds 85 sources at 29bc397: 53 in tier 1 (primary or expert-curated), 27 in tier 2 (curated reference and aggregators) and 5 in tier 3 (crowd-sourced). 22 have a JSON search that `src` runs, 9 are reached through their own commands (`wd`, `wp`, `place`, `oa`, `doi`, `cal`), and 54 are linked, not queried. `hw.py lint` prints the counts; the README and the `historywright-sources` skill still say "about 60" ([Versions and upgrading](Versions-and-Upgrading#known-doc-errors)).

## How does it stay current?

Endpoints, limits and licences move every month. The three skills share one evergreen unit that schedules a research refresh every 30 days (the next is due on 2026-11-16). Each refresh starts with `hw.py probe`, which calls every source and reports what moved ([Development](Development#maintenance)).

## Is the East Asian calendar data free to use?

The DILA Time Authority Database is CC BY-SA 3.0. `hw.py` downloads it from DILA and builds the table on your machine; it is not redistributed in the repository. Credit DILA in any answer that uses it.

## Can it make the pictures or the 3D model?

No. `historywright-pack` writes the research a picture or model needs (sources, dates, places, licensed museum references, an anachronism list) for tools such as polywright to build from ([The research pack](The-Research-Pack)). Pictures generated later are reconstructions, never evidence.
