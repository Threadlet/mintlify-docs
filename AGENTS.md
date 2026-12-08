# Documentation project instructions

These rules apply to anyone editing docs.termina.com, human or AI.

## About this project

- This is a [Mintlify](https://mintlify.com) site. Pages are MDX files with YAML frontmatter.
- `docs.json` holds settings and navigation. Every page it lists must exist at that path, without `.mdx`.
- `openapi.yaml` is the bill extraction API spec. `openapi-rates.yaml` is the business electricity rates API spec.
- Preview with `mint dev`. Check links with `mint broken-links` before opening a pull request.
- Keep existing page paths. Search engines and AI assistants have indexed them. Give new pages new paths.

## What Termina is

> **Termina is your persistent, validated source of truth for energy.**
> Every site, every bill and every price, structured by Termina.

Each page supports one of three ideas:

1. **Persistent:** a site's history stays in one place when it changes retailer.
2. **Validated:** bills are read by AI, then checked by deterministic QC.
3. **Yours to use:** an API delivers that data into your own data warehouse or carbon accounting software.

## Terminology

| Use | Not | Why |
| --- | --- | --- |
| validated | checked, verified, audited | Only for data that has passed Termina QC |
| unvalidated | raw, free-tier data | Same shape, no QC applied |
| automated checks | bill validation (for the extraction API) | The extraction API's output is unvalidated |
| prices | rates (for a site) | Prices are what a site pays |
| rates | prices (for market plans) | Rates are market plans anyone can compare |
| billing period | bill, invoice (as a resource name) | Matches the API |
| site | location, premises | Matches the API |
| data warehouse | warehouse | Says what kind of warehouse |
| Energy Data API | Termina API, platform API | One product name |
| energy bill data extraction | AI-powered OCR, OCR tool | OCR is a search term, not what Termina does |

"Bill validation" is the name of the capability and a search keyword, so a page can say Termina offers bill validation. It must still say that bill extraction API output is unvalidated.

## OCR wording

- Keep "OCR" where it matches a search: page titles, meta descriptions, H1s and FAQ questions on the bill extraction pages.
- Don't use "OCR" to describe the product in body copy. Use "energy bill data extraction" or "structuring".
- Don't claim or deny that OCR is a step in Termina's pipeline.
- Don't claim Termina is more accurate than a named OCR service. Describe what each layer catches instead.

## Facts to keep consistent

- **Bill extraction endpoint:** `POST https://api.termina.com/api/v2/public/bills/upload/`. No other host or path. Don't use `termina.io` for any API, although it still works for existing integrations.
- **Rates API and Energy Data API:** `https://api.termina.com/v1`.
- **Authentication:** an `X-API-Key` header. Keys are generated at [app.termina.io](https://app.termina.io).
- **Bill extraction coverage:** electricity, gas and LPG bills from retailers in Australia, New Zealand, the United Kingdom, the United States and Canada.
- **Free tier:** 50 bill extraction credits, no credit card. One credit processes one bill page.

## Style

- Use active voice and second person ("you").
- One idea per sentence. Keep sentences short.
- Sentence case for headings.
- Open each page, and each FAQ answer, with a direct one-sentence answer. AI assistants quote that sentence.
- Bold for UI elements: click **Settings**.
- Code formatting for file names, commands, paths, fields and code references.
- No em dashes. Use a colon, a comma or a new sentence.
- Write `\$` for a dollar sign in prose. Two `$` on one line render as LaTeX.
- Don't write `{placeholder}` outside code. MDX evaluates braces as JavaScript and shows nothing. Use `[placeholder]`.

## Content boundaries

- Use synthetic examples only. No real customer NMIs, ICPs, MIRNs, addresses, account numbers or invoices.
- Never name the retailers behind Termina buying group rates.
- Don't document internal admin features or internal endpoints.
- Don't publish a number (accuracy, rate limit, price) unless it has a stated source. Leave a placeholder and say so in the pull request.
