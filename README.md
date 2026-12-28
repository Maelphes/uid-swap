<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="UID Swap logo" width="120">
  </picture>
</p>

# UID Swap

**Convert between DOI, PMID and PMCID, in your browser.**

A small web tool that converts between the three most common identifiers of biomedical articles:

* **DOI** (Digital Object Identifier), e.g. `10.1186/s12871-021-01362-1`
* **PMID** (PubMed ID), e.g. `34082712`
* **PMCID** (PubMed Central ID), e.g. `PMC8173983`

Paste a list of identifiers (they may be mixed), and get a table plus clean PMID, PMCID and DOI lists. The whole tool is a single HTML file that runs in your browser. There is nothing to install and no server involved.

It is the browser-based successor of the shell script [`doi2pmid`](https://github.com/Maelphes/doi2pmid), which looked up one DOI at a time on the command line.

**Use it now:** <https://maelphes.github.io/uid-swap/>

## What it is for

When you have a reference list and need the matching identifiers, for example to import records into PubMed, to deduplicate references, to build a search, or to find the free full text in PubMed Central. Typical conversions:

* DOI → PMID (the original purpose)
* DOI → PMCID, to see which articles have a free full-text copy in PMC
* PMID → DOI or PMCID
* PMCID → PMID or DOI
* a mixed list of all of the above → one uniform list of PMIDs

## How to use it

1. **Open the page** (the link above), or open `index.html` from this repository in any modern browser (Chrome, Edge, Firefox, Safari).
2. **Enter identifiers.** Paste them into the text box or click *Load file…*. You do not have to say what kind they are; the tool recognises them, and shows a count such as "12 DOI, 5 PMID, 3 PMCID". See [What is recognised](#what-is-recognised).
3. **Choose a service** (next step) and, if you like, enter your email address.
4. **Choose a service:**

   | Service | Notes |
   |---|---|
   | **PubMed via NCBI Entrez** (default) | Queries PubMed itself. Use this as the reference standard. Articles that exist only in PubMed Central, not in PubMed, are not found. |
   | **Europe PMC** | Mirrors PubMed and PubMed Central, so it also finds PMC-only articles. |
   | **OpenAlex** | Fast and open, but derived from other sources, so identifiers can lag behind PubMed. |

5. **Optional:** enter your email address (recommended) and, for Entrez, a free NCBI API key. See [Being a good API citizen](#being-a-good-api-citizen).
6. Click **Look up.** The page shows how many requests it expects to send before it starts, and a progress bar while it works. *Cancel* stops it at any time.
7. **Use the results:**
   * The table shows each input, its DOI, PMID and PMCID (PMIDs and PMCIDs link to PubMed and PubMed Central), and a status.
   * The **table** shows each input, its DOI, PMID and PMCID (PMIDs and PMCIDs link to PubMed and PubMed Central) and a status. It always keeps your input order. A blank cell means the service returned no value for it; the *Status* column tells you whether the whole record was not found or only that value is missing.
   * **Export** offers a PMID list, a PMCID list and a DOI list, each with *Copy* and *Download (.txt)*, and the whole table as CSV. *List format* decides whether the lists skip gaps, keep one line per input line, or are sorted and deduplicated; see [Lists, order and gaps](#lists-order-and-gaps).
   * *Download table (.csv)* gives `input,input_type,doi,pmid,pmcid,status` for every input, so you can see exactly which input produced which result.

### What is recognised

| Kind | Accepted forms |
|---|---|
| **DOI** | `10.1186/s12871-021-01362-1`, `doi:10.…`, `https://doi.org/10.…`, `https://dx.doi.org/10.…` (also `http://`, and URL-encoded `10.1002%2F…`). Upper/lower case is ignored. |
| **PMCID** | `PMC8173983` (case-insensitive), also inside PMC links such as `https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8173983/` |
| **PMID** | a line containing only numbers (5 to 9 digits each; several can share a line, separated by commas, semicolons, spaces or `OR`, so a list such as `43209274 OR 43209193` works, and so do search strings like `12345678[UID] OR 23456789[UID]` or `("12345678" or "23456789").ui.`), `PMID: 34082712`, `PubMed ID 34082712`, or a PubMed link such as `https://pubmed.ncbi.nlm.nih.gov/34082712/` |

Notes:

* Inside running text, a bare number is **not** treated as a PMID, because it could just as well be a year or a page number. Label it (`PMID: 123456`) or put it on its own line.
* Trailing punctuation after a DOI (`.`, `,`, `;`, an unbalanced `)`) is removed.
* Duplicates, including the same DOI written in different cases or as a link, are merged and looked up only once.
* Identifiers inside links are found too, for example in the `UR` line of an RIS export: `…&doi=10.1055%2Fa-3014-3024&pmid=43166667&sid=…` gives the DOI and the PMID. A DOI ends where the next `&name=` or `?name=` of the link begins.
* Only the rare older DOIs that contain `<` or `>` are cut at that character. Clean these by hand if you have them.

Lists written as `a OR b OR c` are read piece by piece, so numbers, DOIs and PMCIDs can be mixed freely: `25861711 or "25248922" or 10.1111/111111 or 77777777` gives three PMIDs and a DOI. Each piece must be a single token, so a sentence that merely contains "or" is not read as a list. Combined search strings from this tool (a PMID part and a DOI part, for any of the databases below) can be pasted back in as well.

Anything in such a list, or on a line of its own, that looks like an identifier but cannot be recognised is **reported under the text box** ("Not recognised and ignored: …") instead of being dropped silently. A typical case is a mistyped DOI such as `77.7777/4432`: DOIs start with `10.`. Free running text is not checked this way, because it contains too many words that are not identifiers.

### What the statuses mean

| Status | Meaning |
|---|---|
| found | Exactly one record matched. |
| found, but no PMCID (or PMID, DOI) available | The article was found, but the record does not contain the field you asked for. For example, many articles have no free PMC copy. |
| not found | The service has no matching record. This is normal for book chapters, many conference abstracts and journals not indexed in PubMed. |
| ambiguous | More than one distinct record matched. All values are shown; check them by hand. They are left out of the list. |
| error | The request kept failing (network problem, service overloaded). This does **not** mean the identifier is missing. Use *Retry failed*. |
| skipped | You cancelled before this identifier was processed. |

### Lists, order and gaps

The **table and the CSV** always follow your input order and contain every row. The **lists** (PMID, PMCID, DOI) are controlled by *List format* in the Export section, which you can change at any time:

| List format | What each list contains |
|---|---|
| **Found identifiers only, in input order** (default) | one value per table row that has one, in input order; gaps are skipped |
| **Found identifiers only, sorted, deduplicated** | sorted (numerically for PMIDs and PMCIDs, alphabetically for DOIs), each value listed once |
| **All lines, in input order (blank where not found)** | exactly one line for every input line, blank where nothing was found |

* **Gaps in the table and CSV:** an identifier that was not found still has its row, with empty cells and the status `not found`, so you can see exactly where the gaps are. "Not found" means the selected service has no matching record; it does not prove that the identifier does not exist (book chapters and conference abstracts, for example, are not in PubMed).
* **Gaps in the lists:** the lists have **no placeholders for gaps**, except with *All lines, in input order*.
* **Duplicates in the table:** each unique identifier you entered has its own row. If the same article is entered in different forms (say as a DOI and as a PMID), each form has its own row, because each was entered. Only the sorted, deduplicated format merges them; the other formats repeat such a value, since they list one value per row. Identical inputs (the same DOI or PMID entered twice) are always merged into one row.
* **Rows do not map one to one onto input lines.** Duplicates are merged into the first occurrence, lines without a recognisable identifier are ignored, and a line with several identifiers gives several rows. If you need a result for every input line, choose *All lines, in input order*.
* **All lines, in input order:** each list has exactly one line for every line you entered, so it can be pasted next to your original column. A line is blank when it has no identifier, when the identifier was not found (or the record lacks that identifier), or when the match is ambiguous. Repeated input lines repeat their result and your own blank lines stay blank. **A line that is itself a list** (pieces separated by commas, `; `, `|`, `OR` or spaces) gives one output line per piece, blank for empty pieces and for placeholder words such as `blank`. So `32767477, 99999999, , blank, 34082712` gives five lines. Any other line with several identifiers (a reference, say) uses the first one.

Example (input, then results):

```
10.1186/s12871-021-01362-1          ← found, PMID 34082712
10.9999/does-not-exist              ← not found
10.1111/tbj.13999                   ← found, PMID 32767477
10.1007/978-3-030-56081-2_6         ← not found (book chapter, not in PubMed)
HTTPS://DOI.ORG/10.1186/S12871-021-01362-1   ← duplicate of line 1, merged
17197840                            ← a PMID; found, DOI 10.1097/00000542-200701000-00007
a comment line                      ← ignored
```

The table has five rows (lines 1 to 4 and the PMID). With the default list format the PMID list is `34082712, 32767477, 17197840`; sorted and deduplicated it is `17197840, 32767477, 34082712`. The table keeps all five rows in input order, with the two gaps. With *All lines, in input order* the same input gives seven lines: `34082712`, blank, `32767477`, blank, `34082712`, `17197840`, blank (the comment line).

### What happens if a DOI does not exist or has no PMID

The tool cannot tell the two cases apart. It asks the chosen service for the identifier and gets either a record or nothing. Both a DOI that does not exist (a typo, for instance) and a real DOI that is not in PubMed (a book chapter, many conference abstracts, journals PubMed does not index) come back as **not found**: the row stays in the table, the PMID cell is empty, the status says `not found`, the count above the table includes it, and the identifier is left out of the PMID list. A wrong-looking DOI is therefore worth a check by hand, for example at `https://doi.org/<the DOI>`. If a record is found but lacks the field you asked for (for example no PMCID because there is no free full text), the status says `found, but no PMCID available`. Failed requests are shown as `error`, never as `not found`.

## Optional: create a search string (for testing a search strategy against seed papers)

Below the results table there is a separate, always visible box that chains the retrieved identifiers into one search string, to be pasted into a database. Searching for a set of known "seed" papers is a quick way to check that a database really contains them, and that a search strategy would find them.

1. Choose the **database / interface**.
2. Choose which identifiers to use: **PMIDs, plus DOIs for papers without a PMID** (default; handy for databases such as Embase that index papers PubMed does not), **both PMIDs and DOIs for every paper** (the most thorough choice: a paper is found if either identifier is indexed, which helps when a database record lacks one of them), **PMIDs only**, or **DOIs only**.
3. Copy the string, run it, and compare the number of hits with the number of seed papers. Fewer hits than seeds usually means some papers are not indexed in that database, or the identifier is not searchable there.

Papers are included once, even if you entered them as a DOI, a PMID and a PMCID. Inputs that are ambiguous or failed are left out, and the box says how many.

| Database / interface | PMIDs | DOIs |
|---|---|---|
| PubMed | `12345678[UID] OR 23456789[UID]` | `"10.1/a"[doi] OR "10.1/b"[doi]` |
| Ovid MEDLINE | `("12345678" or "23456789").ui.` | `("10.1/a" or "10.1/b").do.` |
| Embase via Ovid (and other Ovid databases) | `("12345678" or "23456789").pm.` | `("10.1/a" or "10.1/b").do.` |
| Embase.com | `'12345678':ui OR '23456789':ui` | `'10.1/a':do OR '10.1/b':do` |
| Web of Science | `PMID=(12345678 OR 23456789)` | `DO=("10.1/a" OR "10.1/b")` |
| CINAHL (EBSCOhost) | `PM ("NLM12345678" OR "NLM23456789")` | `DO ("10.1/a" OR "10.1/b")` |
| Scopus | `PMID ( 12345678 OR 23456789 )` | `DOI ( "10.1/a" OR "10.1/b" )` |
| Cochrane Library | no PMID search | `(10.1002/14651858.CD014418 OR 10.1002/14651858.CD015886):doi` |

Notes:

* Where a database has no PMID syntax in the table (Cochrane Library: its accession-number field `:an` does not accept PMIDs), the default setting uses the DOI for every paper. Papers that have no DOI are then left out, and the box says how many.
* In PubMed, PMIDs are written **without quotes**. In testing against NCBI's search service, `"12345678"[UID]` found nothing while `12345678[UID]` worked. DOIs need the quotes.
* In CINAHL the PMID is written with the prefix `NLM`. In Embase.com the DOIs are written in lower case. The Cochrane Library search only finds Cochrane reviews, which have DOIs of the form `10.1002/14651858.…`.
* When PMIDs and DOIs are combined, the two parts are joined with the database's OR into one line.
* The PubMed syntax was tested against NCBI's service. The other syntaxes were supplied from working searches by the maintainer and are checked by an automatic test that they reproduce those strings exactly. The tool cannot test them against the databases themselves, which need a subscription. If a string misbehaves, please report it as a GitHub issue.
* To add or correct a database, edit the `SEARCH_DBS` table in `index.html`: each entry states how one identifier is written, what joins them, and what wraps the group.

## How it works, in simple terms

The page is a small program that talks directly to the public APIs of the chosen service. No data passes through any server of ours.

1. **Find the identifiers.** The text is scanned line by line for DOIs, PMCIDs and PMIDs (rules above). Each one is tagged with its type, cleaned and de-duplicated.
2. **Group them into batches.** Instead of one request per identifier (which is what made the old script slow), identifiers of the same type are sent together: 100 per request for Entrez (200 for PMIDs), 25 for Europe PMC, 50 for OpenAlex.
3. **Ask the service.** Every answer is turned into a small record of three fields: DOI, PMID and PMCID.
   * *Entrez:* for DOIs and PMCIDs, one `esearch` request asks PubMed for `"id1"[aid] OR "id2"[aid] OR …`, which returns PMIDs. A second `esummary` request fetches those records, which carry their DOI, PMID and PMCID. For PMIDs, only the `esummary` request is needed.
   * *Europe PMC:* one search for `DOI:"…" OR PMCID:"…"`, or `EXT_ID:… AND SRC:MED` for PMIDs. Each result carries all three identifiers.
   * *OpenAlex:* one request filtered by a list of `doi`, `pmid` or `pmcid` values. The identifiers are read from each result and cleaned up (OpenAlex returns them as URLs).
4. **Match records back to your inputs.** A record belongs to an input if the relevant field matches exactly. No match means "not found", one record means "found", several different records mean "ambiguous". Records that obviously describe the same article (for example the same PMID listed twice) are merged first.
5. **Show and export.** The table is built in the page, and the downloads are generated locally in your browser.

Everything above lives in `index.html`: the layout (HTML), the styling (CSS) and the logic (JavaScript). The lookup logic is kept separate from the page-drawing code inside the file, so it can be tested on its own.

## Being a good API citizen

The services are free and shared, so the tool is deliberately polite:

* Identifiers are de-duplicated and sent in **batches**, using POST for the large Entrez queries.
* Requests are sent **one at a time** with a pause between them (about 400 ms for Entrez, or 150 ms with an API key; 300 ms for the others). NCBI's published limit is 3 requests per second, or 10 with an API key.
* Temporary errors (HTTP 429 and 5xx, or NCBI's "rate limit exceeded" message) are **retried with increasing waits** and honour `Retry-After` when the server sends it. After five failed attempts the identifiers are marked *error* rather than silently counted as not found.
* Results are **cached for the browser session**, so re-running the same list, or changing only the list format, sends nothing new.
* Requests identify the tool with `tool=uid-swap`. If you enter your **email address**, it is sent to NCBI (as `email`) or OpenAlex (as `mailto`) so they can contact you instead of blocking you if something goes wrong. Europe PMC does not use it. The address is **not stored** unless you tick *Remember email and key in this browser*, in which case it stays in your browser's local storage only.
* An **NCBI API key** is optional. You can create one for free in your NCBI account settings. It raises the limit from 3 to 10 requests per second; the tool stays well below either limit.
* NCBI asks that very large jobs (many thousands of identifiers) be run on weekends or between 21:00 and 05:00 US Eastern time.

## Security

* The page is one HTML file with no third-party scripts, libraries or fonts.
* A Content Security Policy (a `<meta>` tag at the top of the file) allows the page to connect only to `eutils.ncbi.nlm.nih.gov`, `www.ebi.ac.uk` and `api.openalex.org`. Code that got into the page by mistake or attack could therefore not send your input, email or key to another server. Inline scripts are allowed because the tool is a single file, so the policy limits where data can go; it does not prevent injected code from running.
* In the CSV download, a cell that starts with `=`, `+`, `-` or `@` gets a leading `'`, so a spreadsheet program shows it as text instead of running it as a formula.
* Protect your GitHub account with two-factor authentication if you host your own copy: the code on the page is the only thing that handles your key.

## Privacy

* Identifiers are sent only to the service you select, directly from your browser.
* There are no analytics, trackers or third-party scripts.
* Your email and API key are sent to the service that uses them (NCBI; for the email also OpenAlex) with your requests. They are saved in your browser only if you tick *Remember…*.
* "Remember" stores them **unencrypted** in the browser's `localStorage`. That storage is shared by every page under the same address (`maelphes.github.io`), so do not tick it on a shared computer or browser profile. The API key only affects NCBI's rate limit and can be revoked and recreated in your NCBI account.
* The identifiers you enter show what you are working on. They are sent to the service you select, which sees them together with your IP address. Do not use the tool with lists that must stay confidential.
* GitHub Pages, which hosts the page, may log visits (including IP addresses), as any web host does.
* The API key is sent as a request parameter to NCBI, as their API requires. Do not share a browser profile where you saved it.

## Limitations

* Entrez searches PubMed only. Articles that are in PubMed Central but not in PubMed have no PMID and are "not found" there; use Europe PMC for those.
* Items without a record in the chosen service (many books, chapters and abstracts) cannot be resolved.
* Europe PMC and OpenAlex are separate indexes and can differ from PubMed, especially for very recent or very old records. If it matters, use Entrez.
* PMIDs on their own are recognised only when they have 5 to 9 digits and stand alone on a line (or are labelled), to avoid mistaking years and page numbers for PMIDs.
* The tool needs an internet connection and a browser that allows requests to the three services (all current mainstream browsers do).
* It converts identifiers only. It does not check whether an article was retracted, and it cannot look up references that have no identifier at all.

## Running it locally

No installation is needed. Download `index.html` (the `assets/` folder is only needed for this README) and open it in a browser. If you prefer to serve it, run `python3 -m http.server 8000` in the folder and open `http://localhost:8000`.

## Running it from your browser

See <https://maelphes.github.io/uid-swap/>.

## Disclaimer

UID Swap is an independent tool. It is **not** an NLM, NCBI, Europe PMC or OpenAlex tool and is not affiliated with, sponsored by or endorsed by any of them. It only makes use of their public APIs. "PubMed" is a service of the U.S. National Library of Medicine (NLM). The identifiers returned come from the selected service and are provided as is, without any guarantee.

## Data sources and terms of use

* [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/) (see their usage guidelines on that page)
* [Europe PMC REST API](https://europepmc.org/RestfulWebService)
* [OpenAlex API](https://docs.openalex.org/)

## Credits

The sun and moon icons of the theme toggle are based on icons from [Lucide](https://github.com/lucide-icons/lucide) (ISC licence) and [Feather](https://github.com/feathericons/feather) (MIT licence); see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). The UID Swap logo is original work.

## License

This project is released under the [MIT License](LICENSE). The sun and moon icons come from third-party icon sets with their own (compatible) licences; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
