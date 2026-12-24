# Link Audit Report

**Date:** 2026-12-24
**Scope:** every link in this repository (`README.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`)
**Policy:** only links that are 100% confirmed dead are removed from the list. Any link that could not be conclusively verified is kept and recorded here.

## Summary

| Metric | Count |
| --- | --- |
| Unique URLs audited | 152 (README.md) + 11 (other files) |
| Verified live by direct fetch / GitHub API | 154 |
| Inconclusive automated checks (kept, listed below) | 9 |
| Confirmed dead → removed | 0 |

## Method

1. **GitHub repository links** (`github.com/owner/repo`) — checked twice against the GitHub REST API (`GET /repos/{owner}/{repo}`); all returned HTTP 200. Deep paths (file `blob/...` URLs, user profiles, Discussions categories) were checked individually via the contents API and page fetches.
2. **Web links** — each URL was fetched directly and its content verified to match the expected page.
3. **Inconclusive fetches** — when a fetch was blocked or errored, the URL was cross-checked with web search results. Because automated access was blocked (not a 404/DNS failure), these links were **kept** and are documented below.

## Inconclusive checks (kept — not 100% confirmed dead)

These URLs could not be opened by automated tooling. In every case the server responded with an access error rather than a "not found" error, and independent evidence shows the resource is alive.

| # | URL | Location | Automated result | Why inconclusive | Evidence it is alive | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `https://link.springer.com/book/10.1007/978-3-319-25023-6` | `README.md` line 398, *Books & Introductions* | Fetch failed 3 times (`page` error) | Springer Nature blocks automated fetchers; no HTTP status was returned | Web search returns this exact URL as the top result; the book ("Programmatic Advertising", ed. Oliver Busch, DOI `10.1007/978-3-319-25023-6`) is listed for sale | Kept |
| 2 | `https://www.reddit.com/r/adops/` | `README.md` line 464, *Practitioner Communities* | HTTP 403 | Reddit returns 403 to all non-browser clients (bot protection), not a missing page | Web search confirms the subreddit exists and is active (tens of thousands of subscribers, current threads) | Kept |
| 3 | `https://www.reddit.com/r/adtech/` | `README.md` line 466, *Practitioner Communities* | HTTP 403 | Same Reddit bot protection as above | Web search confirms the subreddit exists and carries active discussions | Kept |
| 4 | `https://www.reddit.com/r/programmatic/` | `README.md` line 468, *Practitioner Communities* | HTTP 403 | Same Reddit bot protection as above | Web search confirms the subreddit exists and is active | Kept |
| 5 | `https://awesome.re/badge.svg` | `README.md` line 9 (header badge) | HTTP 500 | The fetch tool cannot render raw SVG responses (same error for every SVG tried); `https://awesome.re` itself loads successfully | `awesome.re` fetched live; the badge is the standard awesome-list badge served for thousands of lists | Kept |
| 6 | `https://img.shields.io/badge/PRs-welcome-brightgreen.svg` | `README.md` line 10 (header badge) | HTTP 500 | Same SVG limitation of the fetch tool | shields.io is an actively maintained service; its current documentation documents this exact static-badge URL format | Kept |
| 7 | `https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg` | `README.md` line 11 (header badge) | HTTP 500 | Same SVG limitation of the fetch tool | Same as #6 | Kept |
| 8 | `https://img.shields.io/badge/Contributor_Covenant-2.1-4baaaa?style=for-the-badge&logo=opensourceinitiative&logoColor=white` | `CODE_OF_CONDUCT.md` line 3 | Not fetched directly | shields.io SVG responses fail the fetch tool (see #6/#7); the badge target page `https://www.contributor-covenant.org` was fetched successfully | shields.io service confirmed live; linked target page loads | Kept |
| 9 | `https://img.shields.io/badge/Be-Kind-brightgreen?style=for-the-badge&logo=heart&logoColor=white` | `CODE_OF_CONDUCT.md` line 4 | Not fetched directly | Same shields.io SVG limitation (see #6/#7) | shields.io service confirmed live | Kept |

## Notes

- The two URLs inside the fenced example in `CONTRIBUTING.md` (`https://github.com/org/repo`, `https://example.com`) are instructional placeholders in a code sample, not live links, and are excluded from this audit.
- No list entries were deleted: zero links met the "100% confirmed dead" threshold.
- This file should be updated (and entries promoted to removals) if any URL above later returns a definitive 404 / DNS failure on manual check.
