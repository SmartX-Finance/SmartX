# SmartX website

The source of **[smartx.finance](https://smartx.finance/)**, the live website for SmartX Finance:
an AI assistant for your Bitcoin assets that never holds your keys. It runs today on
Stacks, one of Bitcoin's layers.

The app itself is at [app.smartx.finance](https://app.smartx.finance/) and is not in this
repository. The live website is smartx.finance; any other copy of these files is not maintained.

## What is here

| Path | What it is |
|---|---|
| `index.html` | The whole site: one page of plain HTML, CSS and a little JavaScript. No framework and no build step. |
| `assets/` | Icons, the logo mark, and the link preview card shown when the site is shared |
| `screens/` | Real screenshots of the app, shown on the page |
| `favicon.svg`, `favicon.ico` | The browser tab icon |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.well-known/security.txt` | How to report a security problem, in the standard form (RFC 9116) |
| `tools/make-favicon.py` | Draws the icon set from geometry. Python standard library only. |
| `tools/make-sitemap.py` | Writes `sitemap.xml` with the date `index.html` last changed |

**Every file in this repository is served by the website**, so nothing private ever goes in it.

## View it locally

Serve the folder from its root, because the page loads some files from the site root (for example
`/favicon.svg`):

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Opening `index.html` straight from disk also works, but some
icons will be missing.

## How changes go out

1. **Staging first.** Every change is made on the `staging` branch and checked on a password
   protected staging copy of the site.
2. **Then production, only on the owner's word.** smartx.finance is served by our own web server,
   straight from a checkout of the `main` branch, so updating that checkout is a release. It
   happens only when the project owner says so, each time.
3. **Keep the sitemap date true.** After a change to `index.html` is committed, run
   `python3 tools/make-sitemap.py` and commit `sitemap.xml`, so search engines see the right date.

## The words on the site

Every claim, number and date on the page was checked against a public source. Change one only with
a source others can check, such as a transaction id or a pull request.

## Security

Please report security problems privately, never in a public issue. See
[`.well-known/security.txt`](.well-known/security.txt) and the
[SmartX Finance security policy](https://github.com/SmartX-Finance/.github/blob/main/SECURITY.md).

## Licence

This repository has no licence file. The page itself says "© 2026 SmartX Finance. All rights
reserved." Please ask at [hello@smartx.finance](mailto:hello@smartx.finance) before reusing the
text, images or code.
