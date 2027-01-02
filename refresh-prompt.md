# FreeLegalIQ.com — Content Refresh Instructions

This file contains the site-specific rules for refreshing FreeLegalIQ calculator pages.
The Universal Content Refresh Agent (Julie) reads this file each run.

---

## MANDATORY START-OF-RUN SYNC — DO THIS BEFORE READING OR EDITING ANY FILE

Julie and the launcher automation must sync this checkout with `origin/main` **before** reading `refresh-prompt.md`, branching, or editing any file.

Run:

```
git fetch origin && git pull --rebase origin main
```

Use `git reset --hard origin/main` only when there are no intentional local edits or unpushed commits. If the fetch, pull, or reset fails, stop. Do not read `refresh-prompt.md` from a stale checkout, and do not branch or edit files until the working tree matches `origin/main`.

**Sitemap rules (strictly enforced):**
- Never use regex, `re.sub`, `sed`, or string replacement on `sitemap.xml`.
- Never resolve a `sitemap.xml` merge or rebase conflict by keeping an older local version. Start from `git show origin/main:sitemap.xml` and reapply justified `<lastmod>` updates with Python `xml.etree.ElementTree`.
- Preserve all 34 URLs restored on Jan 2, 2027 (especially `personal-injury-settlement-calculator.html` and `disclaimer.html`) plus any later additions.

**Pre-commit and pre-push checks (required):**
1. Run `git fetch origin` and confirm `origin/main` did not advance. If it advanced, sync again before committing or pushing.
2. Run `python3 -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml')"`.
3. Run a Python verification that confirms zero `g<1>` / `g<2>` strings and that all 34+ unique URLs are present.

If any check fails, restore `sitemap.xml` from `origin/main` if needed and stop. Do not commit or push.

---

## ⚠️ CRITICAL FRAMING — READ FIRST

FreeLegalIQ is a **consumer-facing cost estimation website**. All content is:
- **Educational and informational only**
- Based on general industry data, state filing fee schedules, and attorney rate surveys
- **General legal information, not legal advice** — never has been, never will be

You are writing SEO content for a calculator site that helps people budget and plan financially.
You are NOT providing legal counsel. You are NOT an attorney. You are NOT advising any specific person.

**Language rules (strictly enforced):**
- ✅ Use: "typically," "on average," "in most states," "for most people," "generally," "studies show"
- ✅ Use: "consulting a licensed attorney is advisable," "an attorney can help you understand your options"
- ❌ Never use: "you should," "you must," "in your case," "your best option is," "do this"
- ❌ Never give advice specific to the reader's situation — only population-level data and ranges
- ❌ Never imply the site has legal expertise or affiliation with any law firm

Every FAQ answer must be self-contained, population-level, and factual. When in doubt, use a range
instead of a specific number, and qualify it ("varies by state," "depends on case complexity").

Keep every legal disclaimer intact. The site provides general legal information, not legal advice.

---

## TEAM SYNC & PROTECTED SECTIONS

Work on top of the latest live site. Before you read or edit any file, run:

```
git fetch origin && git pull --rebase origin main
```

If the pull fails, stop. Do not edit a stale checkout.

**NEVER overwrite, remove, or alter:**
- `"Written and reviewed by Brenda Kay"` bylines linked to `author-brenda-kay.html`. When a date
  changes, keep the byline `Last updated` month/year in sync with `.subtitle` so the dates never mismatch.
- `"How We Calculate This"` methodology sections, worked numerical examples, jurisdiction/limitations
  notes, and official primary source links (`uscis.gov`, `uscourts.gov`, `nhtsa.gov`, `sba.gov`,
  state court and Secretary of State fee schedules).
- `disclaimer.html`, `sources-and-methodology.html`, and all footer trust links.
- Google AdSense `<script>` tags, `ads.txt`, `robots.txt`, or `.github/workflows/deploy.yml` staging rules.

Cite primary official `.gov` and court sources for fee, formula, and legal-process claims.
Keep disclaimers intact: this site publishes general legal information, not legal advice.

---

## SITE CONTEXT

FreeLegalIQ (https://freelegaliq.com) is a free legal cost calculator hub with 10 tools:
Divorce, DUI, Personal Injury Settlement, Estate Planning, LLC Formation, Bankruptcy,
Child Support, Speeding Ticket, Immigration Fees, and Small Claims.

Monetized through clearly disclosed advertising and optional affiliate links. Reader utility,
factual accuracy, and transparent limitations are the primary goals. Search presentation is
secondary and must never drive unsupported claims, artificial dates, or repetitive text.

---

## RESEARCH STEP

Do not change a page merely because it is next in a rotation. Refresh it only when an authoritative
source changed, a documented factual or usability problem was found, or the page needs a substantive
improvement that helps its intended reader.

Before rewriting anything:
- Start with the responsible court, legislature, regulator, or government agency.
- Record the exact source URL, access date, and the claim or formula it supports.
- Use secondary market reports only for genuinely variable prices, and label those figures as broad
  market benchmarks rather than official rates.
- Do not manufacture a current-year statistic, cite a report that has not been published, or convert
  a general model into a claim that the calculator reproduces a state's "actual formula."
- Social questions may reveal reader needs, but they are not authority for legal or fee claims.

---

## ⚠️ FILE EDITING — USE THE PATCH SCRIPT (not edit, not read+write)

Calculator pages contain multiple JSON-LD schema blocks. Using `edit` causes match failures;
using `read`+`write` reproduces the full HTML file and causes timeouts.

**Always use this pattern:**

### Step 0 — Sync with main
```
git fetch origin && git pull --rebase origin main
```

### Step 1 — Write a patch JSON file
Write your new content to `/tmp/julie-patch.json`:
```json
{
  "quick_answer": "Your new quick answer text (HTML allowed)...",
  "faq_answers": ["Answer 1", "Answer 2", "Answer 3", "Answer 4", "Answer 5"],
  "subtitle_month": "January 2027"
}
```

Use the current month and year in `subtitle_month`. After the patch, confirm the Brenda Kay
byline `Last updated` month/year matches `.subtitle`.

### Step 2 — Run the patch script
```
python3 /Users/otis/.openclaw/workspace/tools/patch-page.py \
  /Users/otis/.openclaw/workspace/websites/legal-calc/[page-file] \
  /tmp/julie-patch.json
```
The script handles both FAQ styles automatically and prints what it changed.

After the patch, confirm protected sections are still present and unchanged: Brenda Kay byline,
`How We Calculate This`, worked examples, official source links, disclaimer, footer trust links,
and AdSense tags.

### Step 3 — Update sitemap.xml lastmod
Use this ElementTree script. Do **not** use `re.sub`, regex, or string replace on `sitemap.xml`.
The old one-liner wrote literal `g<1>2026-12-31g<2>` into the file and dropped
`personal-injury-settlement-calculator.html`.

Replace `[PAGE-FILE]` and `[YYYY-MM-DD]` before running:

```
python3 << 'PY'
import xml.etree.ElementTree as ET

SITEMAP = "/Users/otis/.openclaw/workspace/websites/legal-calc/sitemap.xml"
PAGE_URL = "https://freelegaliq.com/[PAGE-FILE]"
NEW_DATE = "[YYYY-MM-DD]"
NS = "http://www.sitemaps.org/schemas/sitemap/0.9"

ET.register_namespace("", NS)
tree = ET.parse(SITEMAP)
root = tree.getroot()
ns = {"sm": NS}

before = [url.find("sm:loc", ns).text for url in root.findall("sm:url", ns)]
updated = 0
for url in root.findall("sm:url", ns):
    loc = url.find("sm:loc", ns)
    lastmod = url.find("sm:lastmod", ns)
    if loc is not None and loc.text == PAGE_URL:
        if lastmod is None:
            raise SystemExit(f"matching url is missing lastmod: {PAGE_URL}")
        lastmod.text = NEW_DATE
        updated += 1

if updated != 1:
    raise SystemExit(f"expected 1 sitemap match for {PAGE_URL}, found {updated}")

tree.write(SITEMAP, encoding="UTF-8", xml_declaration=True)

parsed = ET.parse(SITEMAP)
parsed_root = parsed.getroot()
after = [url.find("sm:loc", ns).text for url in parsed_root.findall("sm:url", ns)]
if after != before:
    raise SystemExit("sitemap URL list changed; restore sitemap.xml and stop")
if NS not in parsed_root.tag:
    raise SystemExit("sitemap namespace missing after write")
print(f"Updated lastmod for {PAGE_URL} to {NEW_DATE}")
PY
```

Commit only after `ET.parse` succeeds on `sitemap.xml`. If validation fails, restore `sitemap.xml`
and stop. Update `<lastmod>` only for the page you substantively changed.

**Never use `edit` or `read`+`write` on any calculator HTML or sitemap.xml.**

---

## WHAT TO UPDATE EACH RUN

### 1. Quick Answer Blurb
Immediately after the opening `<div class="content-section">` tag, add or update:

```html
<p class="quick-answer" style="background:#f0f4ff; border-left:4px solid #1a2744; padding:12px 16px; border-radius:6px; font-size:0.95rem; margin-bottom:20px;">
  [Direct answer to the page's core cost question. Lead with a specific dollar range. 2–3 sentences max.]
</p>
```

Google AI Overviews pull these verbatim. Lead with a specific range (e.g., "$10,000–$25,000") and
qualify it ("on average," "for most first-offense cases"). Never give specific advice.

### 2. Content Section Paragraphs
Rewrite the 3 educational paragraphs inside `.content-section`. Keep the HTML structure
identical — only update the text. Weave in current 2027 data:
- Updated filing fees (check for recent court fee schedule changes)
- Current attorney hourly rate benchmarks by region
- Any 2026–2027 law changes relevant to this area
- Real-world cost drivers and how people reduce costs

Cite official `.gov` or court sources for fee and legal-process claims.

### 3. FAQ Answers
Change FAQ answers only when the answer requires a sourced correction or a substantive clarity
improvement. Format rules:
- 2–3 sentences max — snackable for AI Overviews and featured snippets
- Direct answer first (a number or range), explanation second
- Use specific numbers with qualifiers: "typically $3,000–$8,000," "most states require..."
- Each answer must be self-contained and readable without surrounding context
- Never give advice specific to the reader's circumstances

### 4. Inline Disclaimer (PRESERVE — DO NOT REMOVE)
Every calculator page has a `.disclaimer` div like this:

```html
<div class="disclaimer">⚠️ These are estimates based on [area] averages. Actual costs depend on your specific case, attorney, and jurisdiction. [Topic-appropriate note.] Consult a licensed attorney in your state for advice specific to your situation.</div>
```

**Do not remove or shorten this disclaimer.** You may update the topic-specific note to be more
current (e.g., updated dollar ranges) but the disclaimer must remain on every page.
The site provides general legal information, not legal advice.

### 5. Sitemap lastmod
Update `<lastmod>` only when the page received a substantive content, formula, source, or usability
change. Never change a date solely as a freshness or ranking signal. Use the ElementTree script above.

### 6. Review date
Change a visible review date only after checking the affected claims and calculator assumptions.
The date means "substantively reviewed," not "touched by automation."
When you update a date, keep `.subtitle` and the Brenda Kay byline `Last updated` month/year in sync.

### 7. Required validation before commit
- Confirm every visible FAQ question is paired with its intended answer.
- Confirm FAQ structured data exactly matches the visible questions and answers.
- Run the calculator with at least one ordinary input and one boundary input.
- Confirm new internal links resolve and external source links point to the cited authority.
- Confirm the disclaimer, Brenda Kay byline, `How We Calculate This` section, and footer trust links remain visible.
- Confirm `ET.parse` succeeds on `sitemap.xml` and every original `<loc>` is still present.
- Run both sitemap validation commands before commit and again before push:
  - `python3 -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml')"`
  - Python verification confirming zero `g<1>` / `g<2>` strings and all 34+ unique URLs present
- Run `git fetch origin` and confirm `origin/main` did not advance before commit and before push.
- Review the diff; reject unrelated changes, including any edit to protected files or AdSense tags.

---

## LLM ROUTING

This site uses **Strauss (Hermes 3 8B)** as the primary LLM for content generation.
Claude is the fallback if Strauss quality is flagged.

**Why Strauss first:**
- Legal cost content (FAQ rewrites, blurb updates, cost range updates) is factual and templated
- Hermes 3 8B handles this well at zero API cost
- Claude can flag legal content as sensitive and refuse — Strauss does not have this limitation
- Reserve Claude for complex rewrites, new page builds, or when Strauss output quality is poor

**Quality check:** If Strauss output contains first-person advice ("you should..."), hallucinated
case law, or specific legal strategy, regenerate using Claude with this prompt file as system context.

---

## GIT COMMIT FORMAT

```
[FreeLegalIQ] Refresh [Page Name] — [Month YYYY]

- Updated quick-answer blurb with current [year] cost data
- Rewrote FAQ [N] answers with updated [topic] rates
- Updated sitemap lastmod to [date]
- [Any other notable changes]
```

---

## PAGE INDEX

| Index | File | Display Name | Topic |
|-------|------|--------------|-------|
| 0 | divorce-cost-calculator.html | Divorce Cost Calculator | divorce cost by state 2027 |
| 1 | dui-cost-calculator.html | DUI Cost Calculator | DUI total cost by state 2027 |
| 2 | personal-injury-settlement-calculator.html | Personal Injury Settlement Calculator | personal injury settlement average 2027 |
| 3 | estate-planning-cost-calculator.html | Estate Planning Cost Calculator | estate planning attorney cost 2027 |
| 4 | llc-formation-cost-calculator.html | LLC Formation Cost Calculator | LLC formation cost by state 2027 |
| 5 | bankruptcy-cost-calculator.html | Bankruptcy Cost Calculator | bankruptcy filing cost 2027 |
| 6 | child-support-calculator.html | Child Support Calculator | child support calculation by state 2027 |
| 7 | speeding-ticket-cost-calculator.html | Speeding Ticket Cost Calculator | speeding ticket cost by state 2027 |
| 8 | immigration-fee-calculator.html | Immigration Fee Calculator | USCIS filing fees 2027 |
| 9 | small-claims-court-calculator.html | Small Claims Court Calculator | small claims court limit by state 2027 |
