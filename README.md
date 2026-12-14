# SEO Fact Check by Incrementors

SEO audits that check the evidence instead of running a generic checklist. Built from the methods an
SEO agency uses with real clients, packaged as four skills:

- **Fact-checks your content.** The claims that matter most in each article are classified (supported,
  overstated, contradicted, unsafe) against authoritative sources, and anything not checked is listed, alongside E-E-A-T, intent, cannibalization and
  on-page checks.
- **Internal links from text that already exists.** Every suggested anchor and paragraph is copied
  word for word from the live page, organized by silo and prioritized by Search Console traffic.
- **Local SEO depth.** The keyword audit covers the local pack, Google Business Profiles, name,
  address and phone (NAP) consistency and directory listings, not just organic results.
- **Researched FAQs.** Questions come from real search data, and answers are fact-checked for the
  customer's country.

Every skill works from live pages and real data, and says plainly what it could not check. There is no
server, no extra software to install, and no account to create.

## Skills

| Skill | What it does | What you get |
|---|---|---|
| `content-audit` | Fact-checks the key claims in your articles and reviews sources, E-E-A-T, search intent, Search Console performance, cannibalization, topical gaps, on-page SEO, structured data and indexing | A report with article scorecards, site-level scores and a P0-P3 fix plan with acceptance criteria |
| `internal-linking` | Builds internal link suggestions by silo, using anchor text and paragraphs copied from the live pages and checked against them, prioritized by Search Console traffic | A link plan (table or sheet): source page, exact anchor, its paragraph, destination and priority |
| `keyword-serp-audit` | Audits one keyword and one page in Google. Quick mode: page-1 results, position, same-type competitors and findability. Full mode, or a local pack question, adds Google Business Profiles, NAP, People Also Ask, directories, forums, images and news | Quick mode: where the page stands, SERP and competitor tables, top 5 fixes. Full mode adds a URL register, trackers and a 30-day plan |
| `faq-writer` | Researches the questions customers actually search for and writes clear, fact-checked FAQ answers for a business's pages | An FAQ document plus matching FAQPage JSON-LD schema, built from one content file |

## Install

Once the plugin is listed, add it from the Claude directory: open **Directory** in Claude, search for
**SEO Fact Check**, and select **Add**. It works in Claude chat, Cowork and Claude Code.

## Example prompts

1. "Fact-check and audit these 8 blog posts on example.com, and tell me what to fix first."
2. "Build an internal linking plan for example.com using my Search Console pages export."
3. "Why isn't https://example.com/emergency-plumbing in the local pack for 'emergency plumber austin'? Run a keyword audit."
4. "Write 10 FAQs with FAQPage schema for our commercial cleaning services in Toronto, Canada."
5. "Which of our articles are competing for the same queries, and should we merge any of them?"

## What the plugin reads, sends and stores

- **Reads public web pages** (the site, competitors, directories, forums, news) using the tools in
  your Claude session: web search, web fetch, a browser tool, or a crawling connector you have
  connected.
- **Sends your inputs to those tools only.** URLs, keywords and search queries go to the search and
  crawling tools in your session so they can read public pages. Nothing is sent to Incrementors.
- **Does not scrape Google result pages.** Rankings come from a rank or SERP connector you have
  connected (which may offer a stored copy of the results page that the skill can read) or a browser
  session you control; otherwise the report says "Google position: not
  checked". It never signs in, signs up, creates accounts, or bypasses or asks you to solve a CAPTCHA.
- **Uses connectors only if you have connected them,** for example a Search Console export or
  analytics connector, a rank connector (Semrush, Ahrefs or Mangools) or a crawling connector
  (Firecrawl). None is required. Before the first lookup that uses paid credits or a daily quota, it
  tells you which tool and roughly how many calls, and asks first.
- **Never posts or sends anything.** Forum comments and outreach are drafts for you to use yourself.
  It writes to a spreadsheet only if you ask, in a new sheet or tab.
- **Reads your own data only when relevant:** Search Console figures for the site being audited, and
  any project notes or sheets you point it to. FAQ research may also read cached pages on
  alsoasked.com.
- **Stores only what you ask for.** Reports, link plans and FAQ files are created where you choose.
  The plugin has no server and keeps no data of its own.

## Limitations

- Search results vary by location and change often. Reports are dated and name their sources.
- Without a rank connector or a browser session, exact Google positions cannot be checked; the audit
  then benchmarks the page against competitors and says so.
- Google stopped showing FAQ rich results in May 2026. FAQPage schema is still valid, but it does not
  produce a Google FAQ rich result.
- The skills give recommendations. Publishing changes is up to you.

## Support

Questions, bugs or suggestions: open an issue in this repository, or contact Incrementors through
https://www.incrementors.com.

## License

MIT. See `LICENSE`.
