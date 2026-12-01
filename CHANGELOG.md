# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/) as
closely as a CLI toolkit can. A PATCH release means *fixes* — it does not
promise that every flag is frozen, so a behaviour-changing default can
appear in one. Where it does, the entry leads with that fact rather than
burying it.

## [Unreleased]

> **Behaviour change:** a browser that closes mid-run (a Scraping Browser
> session ended by the remote side, a local Chromium that crashed) now ends
> the run as exit 6 with the rows already gathered written, or exit 5 before
> any row, instead of a traceback and exit 1 with nothing written.

### Fixed

- **A browser that closes mid-run no longer crashes the run or throws away its rows** (Playwright and pyppeteer). With a local Chromium killed 1.5 s after a navigation, Playwright's `TargetClosedError` and pyppeteer's `NetworkError` ("Session closed") escaped from the readiness wait as a traceback. The page now ends as a failed load with `stop_reason: browser_closed`, and the run takes its ordinary partial path. Reads that used to swallow the error (the endpoint text, the markup re-read, the `--mode facets` category counts) pass it on instead of reporting an unreadable page. A page that is only navigating is still retried as before.
- **Selenium and pyppeteer raised `UnboundLocalError` on every page they loaded.** The markup re-read for the endpoint route (the challenge entry below) was handed `body`, a name only the Playwright engine defines; the other two call it `html`. Every run through either engine ended as a traceback and exit 1 before page 1 was parsed. Introduced after v0.1.4, which is not affected.
- `--url` with a listing address from the site: `experience-level=` and `employment-type=` now become endpoint filters, and any other query parameter (for example `remote=yes`) is refused with exit 2 naming it, instead of being dropped while the run looked filtered.
- The Docker image installs `libatomic1`, which Playwright's bundled node driver needs; the build failed without it (arm64, and amd64 with Playwright 1.65).
- Ctrl+C between pages ends the run as `interrupted` (`status: partial`, exit 6) and writes the pages already fetched, in all three engines; before, they were lost to a traceback.
- Arguments refused before the first request, with exit 2: `--pages` below 1, `--out` in a directory that does not exist, `--slugs-file` that does not exist.
- Configuration precedence: an explicit empty flag (`--proxy ""`, `--url ""`, `--cdp-endpoint ""`) now overrides the `.env` / environment value instead of falling through to it.
- A lone `-` (the site's "no street") is no longer written as `'-` in CSV.
- `--allow-empty` with a finished, genuinely empty run writes `status: complete` instead of `failed`.
- `--mode offer`: a queue shorter than `--pages` ends as `queue_exhausted`, not `page_cap_reached`; `--concurrency` now applies to an offer queue.
- Solve allowance: a page's one paid solve is spent when a task is actually created, not when the captcha check merely ran, so a challenge that appears one step later is no longer refused.
- `--fingerprint` in Selenium and Puppeteer: the user agent, screen size and timezone from the fingerprint are applied; Puppeteer's init script was a syntax error and ran nothing. The WebGL vendor and renderer are read from `glParameters` in every engine.
- `diff_runs.py`: refuses `--route api` against `--route ssr`; warns when a listings run took less than 100% of its query; says "no such file" for a missing input.
- `scraper_api_client.py`: a listing page (`/job-offers/...`) is parsed as the rendered page; an offer page, a non-justjoin.it host, `--timeout` outside 1-120 and `--mode` mismatches are refused before the paid request; `--mode facets` defaults to the facets endpoint; the help no longer carries text from another scraper.
- A mistyped `--proxy` entry is shown in the error instead of `?://?`.
- A proxy that refuses its login (HTTP 407 to a CONNECT) is named at once and exits 2, instead of two minutes of timeouts ending in `page_load_timeout`. The password is not echoed.
- Puppeteer with a proxy login: credentials are answered over the CDP `Fetch` domain. `page.authenticate()` needs a method current Chromium no longer has, so the browser died before the first request. Checked against a local authenticating proxy and Chromium 154.
- A refused sitemap in `--mode offer` (HTTP 403/429 or a challenge page) now moves to the next exit like a refused listing page does, and ends as exit 3 (`blocked_sitemap`) instead of `enumeration_empty` ("the sitemap is empty").
- On the endpoint route a challenge page that carries its marker only in the markup is classified as blocked (exit 3, not 4/5), and a refused page is saved with its markup instead of 41 bytes of `innerText`.
- A dead proxy ends the run as `proxy_unreachable` in the sidecar, not `page_load_timeout`.
- A reCAPTCHA token is no longer thrown away by a page reload: the page's own callback runs, or the form holding the token field is submitted, and the page is left as it is. Checked on a local page; no paid solve was bought for this.
- Puppeteer without a usable Chromium (Apple Silicon's bundled x86_64 one) prints a `--chromium-path` hint instead of a traceback.
- A misspelt `--category` is flagged with a close match; the `html` category, which the site no longer serves, is gone from the hint list and the README loop. `sample_output.*` was regenerated from a live run and now shows rows with several contract types.
- The `--route ssr` help and warnings say about 50 rows, not 100; the README loop no longer lists the `html` category, and states that only the Playwright engine fetches pages in parallel.

### Changed

- CI only: the canary now runs weekly (Mondays 05:40 UTC) instead of daily, and on a manual dispatch.

## [0.1.4] — 2026-10-15

> **Behaviour changes for existing users.** `--route ssr` now refuses, with
> exit 2, any filter other than category, city, remote and keyword (it used
> to accept them and ignore them). `diff_runs.py` now refuses a run with no
> sidecar unless `--force` is passed. `--retries 0` is refused.
>
> CSV output now prefixes a cell that starts with
> `=`, `+`, `-`, `@`, a tab, CR or LF with an apostrophe (JSON is
> unchanged), and the sidecar gains `csv_cells_escaped`. `.env.example`
> no longer sets `JUSTJOIN_URL`; a `JUSTJOIN_URL` from the environment that
> names a different mode than `--mode` is now ignored with a log line
> instead of exiting 2.

### Fixed

- **An offer queue no longer ends at the first delisted offer** (all three
  engines). A 404 on one offer was read as the end of the run.
- **`--mode offer` works in Selenium and pyppeteer**, and pyppeteer no
  longer crashes without a proxy pool.
- **`--route ssr` no longer accepts filters it ignores**, and no longer
  records a sort, order or total the page does not carry.
- **`--mode facets` is partial when a group is missing**, and the parity
  engines now request the categories.
- **`diff_runs.py` refuses runs without a sidecar**, and tells an absent
  `filters` key from an empty one. Engines always record `filters`.
- **The Scraper API client writes a sidecar** and picks the row class by
  mode (its facets CSV had the wrong header).
- **Output writes are atomic.** A failed write no longer replaces the
  previous good JSON, CSV or sidecar with a truncated one.
- **CSV cells are formula-escaped.** Every string in a row is written by an
  employer, and a spreadsheet runs a cell starting with `=`, `+`, `-` or
  `@` as a formula. Escaped in the CSV only, after list cells are joined;
  numbers stay numbers and JSON keeps the site's bytes. The count goes in
  the sidecar as `csv_cells_escaped`, under any caller-provided field of
  the same name.
- **`JUSTJOIN_URL` no longer breaks `--mode offer` and `--mode facets`.**
  The listings URL that `.env.example` shipped was read as if `--url` had
  been typed, so a copied example made both modes exit 2. The engines now
  record what was typed before reading the environment; only a typed URL is
  checked against `--mode`. The example now shows the variable commented
  out.
- **`diff_runs.py` sees changes in a facets run.** It compared the job
  columns on facet rows, which have none of them, so an `offer_count`
  going from 100 to 250 reported "0 changed". Facets runs are now compared
  on `title`, `offer_count`, `is_cumulative` and `overlaps_other_keys`.
- **The credential scan works from any parent directory.** Its skip list
  was matched against the absolute path, so a clone under a directory
  named `build`, `env` or `venv` scanned 0 files and reported clean. It now
  matches the path inside the repo, and the suite runs the scan from such a
  copy with a planted key.
- `--dump-html` help pointed at a `TROUBLESHOOTING.md` this repo does not
  have; it now points at the README section on traps that look like bugs.
- Engine comments said the paid captcha path runs only for a `challenge`
  state that does not exist here; they now describe what
  `page_flow.STATE_POLICY` does.
- `.gitignore` covers `--dump-html` page files of any extension
  (`*.page[0-9]*`), a `live/` scratch directory and HTML dumps at the root.
- CI tests Python 3.13, which the README badge already claimed.
- Comments, docstrings and changelog entries no longer cite internal notes
  that are not public; each rule is stated in place. A suite check keeps it
  that way.

- **Scraper API: `waitFor` is now sent as a JSON object.** Measured
  2026-09-23 against `scraper.2captcha.com/tasks/sync`: the JSON-encoded
  string this client sent (the form older docs described) is refused with
  HTTP 422 "params.waitFor must be an object" -- and the task is still
  billed ($0.0005) -- so every run with `--wait-text` or its sibling wait flags
  failed with exit 5. The object form answers HTTP 200.
- **Scraper API: the target page's status is read from `http_code`.** The
  response's `status` field is the API's own verdict string (`"success"`),
  not the target site's HTTP code, so a target 403/503 was never seen by
  this client. `http_code` (an int) is read now, with `status` kept as a
  fallback only when it is an int.

Leftovers from the repos this one was bootstrapped from, each describing
another site as if it were this one:

- `CONTRIBUTING.md` described Mercor's sources, markers, captcha, live-run
  notes and scope (and Wellfound's pagination and pay strings). Rewritten
  for justjoin.it from this repo's own README measurements.
- `SECURITY.md` asked for "mercor-scraper security" in the subject line and
  named Mercor in the out-of-scope list; it also said the project has no
  releases, and pointed at a README section that does not exist.
- The issue templates were Etsy's: DataDome advice, `etsy.com` example
  URLs, a JSON-LD evidence recipe for a site whose parser reads JSON, and
  links to a `TROUBLESHOOTING.md` this repo does not have.
- `requirements.txt` was headed `# mercor-scraper`.
- `.gitignore` and `.dockerignore` ignored `wellfound_jobs.*` instead of
  this repo's own default output prefix `justjoin_jobs`.
- `smoke_test.py`: the sidecar check used Mercor run metadata
  (`mercor.com`, `/explore`, 390 records); it now uses a real
  `--route ssr` sidecar from this repo. The suite's `--help` description
  said "mercor-scraper offline suite", and three comments described
  Mercor's routes as this site's.

- `captcha_solver.py`'s docstring pointed at a "No DataDome solver" section
  that does not exist in this repo (it came with the copied core). Removed.

[0.1.4]: https://github.com/2scraper/justjoin-scraper/releases/tag/v0.1.4

## [0.1.3] — 2026-09-18

An audit against the family's own checklist, run after publishing rather
than before it. Everything here was found by a check or a live run, not by
reading.

### Fixed

- **`scraper_api_client.py` reported an upstream failure as an empty
  board.** It did not consult `page_flow.should_parse()` the way the three
  browser engines do, so a body the site never served came back as
  "Parsed 0 job(s)" and exit 4 — "the query matched nothing". Measured: the
  Scraper API rendering justjoin.it's 1.8 MB listing page returned upstream
  HTTP 500 with **zero bytes**, and that path called it an empty result. It
  now names the state, saves the body and exits 5. Blocked,
  empty and failed are three different answers.

- **A latent `NameError` in the same client** — `EXIT_NO_PRODUCTS` was used
  on the new `not_found` branch and never imported. Caught by the suite's
  undefined-name walk, and the control was verified: planting the fault
  makes the check name that exact symbol.

- **`--url` was checked against `HOST` while `HOSTS` sat unread.** The
  tuple is now the single source of truth rather than decoration.

### Corrected

- **The README had the Scraper API backwards.** It said the service suits
  the rendered listing page better than the endpoint, which was reasoned
  rather than measured. Measured 2026-09-18:

  | `--url` | result |
  |---|---|
  | `/api/candidate-api/offers?…` (47 KB) | HTTP 200 in 12s, 20 rows, $0.0005 |
  | `/job-offers/all-locations` (1.8 MB) | HTTP 408 at the default 60s |
  | the same page at `--timeout 120` | API 200, upstream HTTP 500, 0 bytes |

  The opposite of what was written: point it at the endpoint.

- **An inherited figure replaced with a measured one.** A comment repeated
  an inherited "17 of 18 repos" for the fingerprint flags. Re-counted across
  the 26 sibling repos: 25 of 26, with the command beside it.

### Removed

- `SITE_TOTAL_HINT` and `EXPIRED_SITEMAP_INDEX`: two constants nothing
  read. A sweep for public names with no consumer now finds exactly two,
  both in the shared captcha client and both dead in every sibling repo
  checked — those are pinned by a check rather than removed, so the list
  cannot grow silently.

### Verified live, against a real 2Captcha key

- **`--fingerprint` applies what it fetches.** Four
  defects shipped on this path in four repos at once; none is present
  here. A PL fingerprint reached the browser intact: user agent
  `Windows NT 10.0 … Chrome/151`, locale `pl-PL` (not `en-PL`), timezone
  `Europe/Warsaw`, and `--fp-tags Windows` is accepted by the API.
- **Credentials never reach a log**, including an exception message. A dead
  proxy with `secretuser:secretpass123` in the URL logged
  `http://***:***@127.0.0.1:9` — host and port kept, both credentials
  masked, zero occurrences of either in the whole run — and was named a
  PROXY failure rather than a timeout. Identical on all three engines.

[0.1.3]: https://github.com/2scraper/justjoin-scraper/releases/tag/v0.1.3

## [0.1.2] — 2026-09-18

### Fixed

- **`--mode offer` walked the sitemap from its most stale end**, so a small
  run could come back with nothing at all while the site was serving
  perfectly. The canary did exactly that.

  justjoin.it serves `active-jobs/part0.xml` OLDEST FIRST — its first
  `lastmod` was 2026-09-14 and its last 2026-09-18 — and generates it ahead
  of any fetch, so its head is where offers that have since been taken down
  collect. Measured by asking the endpoint for a sample of each end:

  | sample | alive | gone |
  |---|---|---|
  | first 12 entries | 10 | 2 |
  | last 12 entries | 12 | 0 |
  | 12 at random | 12 | 0 |

  The enumeration is now sorted by `lastmod` descending, which is also what
  `--pages N` should have meant all along: the N most recently updated
  offers, not the N most stale. Entries with no `lastmod` are kept and sort
  last rather than being dropped.

- The offer canary asks for five offers rather than three, so one delisted
  offer is an ordinary event rather than a red check — while zero rows out
  of five still means something real broke.

[0.1.2]: https://github.com/2scraper/justjoin-scraper/releases/tag/v0.1.2

## [0.1.1] — 2026-09-18

### Fixed

- **A delisted offer was read as a parse error instead of a 404**, so
  `--mode offer` retried an address that will never exist again, wrote a
  debug dump for it, and spent a fetch doing so.

  All three engines were discarding what the navigation returned, so the
  404 reached the classifier as `status=None`. This is ordinary in that
  mode — justjoin.it's sitemap is generated ahead of the fetch, and the
  first slug in `active-jobs/part0.xml` had been taken down — and the
  canary found it on its first run.

  Playwright and pyppeteer now keep `response.status`. Selenium cannot:
  `driver.get()` returns None and WebDriver exposes no HTTP status at all,
  so `product_parser.problem_status` reads the status out of the site's own
  RFC 7231 problem document, which justjoin.it states in the body of every
  404. That reader is what makes the three engines agree rather than two of
  them being better informed than the third.

  Verified live against the real delisted offer: all three now report
  `not_found`, exit 4, no retry and no dump.

[0.1.1]: https://github.com/2scraper/justjoin-scraper/releases/tag/v0.1.1

## [0.1.0] — 2026-09-18

First release. Reads [justjoin.it](https://justjoin.it), the Polish IT job
board, through Playwright, Selenium, Puppeteer or the 2Captcha Scraping
Browser API over CDP.

### Added

- **`--mode listings`** (default): the board through justjoin.it's own
  offers endpoint, with offset pagination and nine filters measured to
  change what the site sends — `--category`, `--city` (+`--city-radius`),
  `--remote`, `--keyword`, `--experience`, `--employment`,
  `--working-time`, `--language`, `--with-salary`.
- **`--mode offer`**: one offer in full — the description body, per-skill
  levels, the company website and size, the country — enumerated from
  justjoin.it's own sitemap (10,646 offer URLs on 2026-09-18), from
  `--url`, or from `--slugs-file` pointed at a previous run's output.
- **`--mode facets`**: the board's own taxonomy with its own counts, in a
  second row schema (`Facet`). These counts are not subject to the
  per-query cap, which makes them the tool for planning runs that reach
  past it.
- **`--route ssr`**: reads the rendered listing page instead of the
  endpoint. One page of 100 rows with a poorer schema, and the only route
  justjoin.it's `robots.txt` permits — see the README.
- **`--sort` / `--order` / `--per-page`**: the query's shape. Recorded in
  the sidecar, because on a capped result set the ordering decides *which*
  offers are in the file.
- Three engines with byte-identical output, a fourth path through the
  Scraper API, proxy pools with per-run and per-page rotation, fingerprint
  support, and `--concurrency` for the routes whose pages are
  independently addressable.
- 573 offline checks, a daily canary that runs a real 3-page scrape with no
  credentials, and `diff_runs.py` keyed on the offer's UUID.

### Measured on 2026-09-18, from a netcup VPS in Nuremberg (AS197540)

- **Nothing on the read path is gated.** HTTP 200 to `curl` with no headers
  at all, to `python-requests`, to `wget` and to a headless Chromium.
  Sixteen candidate bot-challenge markers counted across seven captures,
  all zero. One exception: a `Python-urllib/*` User-Agent gets HTTP 403 —
  a denylist entry, not a gate.
- **The captcha is reCAPTCHA v2 on the application form**, and on no route
  this scraper reads. The site publishes its own key
  (`googleRecaptchaV2Key`); in a live browser `window.grecaptcha` was
  undefined on a rendered listing, an offer page and the endpoint alike —
  the script is never loaded on the read path.
- **`api.justjoin.it` — the host the page config names as `baseApiUrl` —
  answers HTTP 503 to everything.** The route that works is the
  same-origin proxy at `justjoin.it/api/candidate-api/`.
- **Every query is capped at 10,000 results** while the board held 19,381,
  and `from=10000` answers HTTP 500 rather than an empty page.
- **The salary is not `employmentTypes[0]`.** The employer's own figure
  carries `currencySource: "original"` and sits elsewhere on 321 of 1,000
  listing rows and 29 of 40 detail records.
- **`from` is the rate normalised to a month while `unit` names the
  employer's unit** — reading them together is out by a factor of 168 on
  307 of 582 quoted entries.
- **`?page=2` on a rendered listing returns page 1 again** under HTTP 200.
- **The site's default ordering is not a paid placement**: `isSuperOffer`
  was spread through the result (9–34 per hundred at five offsets) rather
  than banked at the top, so this scraper keeps the site's own default
  sort.

### Fixed in the family core

Both were inherited from the repo this one was ported from, and both are
the same shape — copied code with no evidence behind it.

- **The two parity engines crashed instead of retrying when no proxy pool
  was configured.** `mask(pool.current)` was called unguarded in the
  block-retry path of `puppeteer_scraper.py` and `selenium_scraper.py`
  while `playwright_scraper.py` guarded it, so any retryable state on a run
  without `--proxy` died with `AttributeError: 'NoneType' object has no
  attribute 'current'`. Found by a live run in under a minute.
- **`scraper_api_client.py` could not import.** It called a parser entry
  point that had been renamed, so `--help` itself was an `ImportError`.
  Caught by the suite's signature-binding check.

[0.1.0]: https://github.com/2scraper/justjoin-scraper/releases/tag/v0.1.0
