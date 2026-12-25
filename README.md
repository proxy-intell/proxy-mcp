[![Proxy: ad library MCP for Meta, Google, LinkedIn and TikTok](assets/banner.png)](https://useproxy.dev/?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp)

# Proxy: Ad Library MCP Server for Meta, Google, LinkedIn and TikTok
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-proxy-intell-proxy-mcp-daee52b8/badge.svg)](https://www.tensorblock.co/mcp/servers/github-proxy-intell-proxy-mcp-daee52b8)


[![smithery badge](https://smithery.ai/badge/useproxy/proxy)](https://smithery.ai/servers/useproxy/proxy)

**Proxy (useproxy.dev) is a free, hosted ad library MCP server.** One connection gives Claude, ChatGPT, Cursor or any MCP client live ads from the **Meta Ad Library** (Facebook, Instagram), **Google Ads Transparency Center** (Search, Display, YouTube), **LinkedIn Ad Library** and **TikTok Ad Library** (EU). See what any brand or competitor is running right now, search ads by keyword, analyze image and video creatives, pull trending organic TikTok and Instagram videos, and turn it all into scripts, teardowns and briefs. No API keys and no scraping setup: sign in once with OAuth.

**[Get started free at useproxy.dev →](https://useproxy.dev/welcome?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp)**

## Connect

Endpoint: `https://mcp.useproxy.dev/mcp?ref=proxy-mcp` (streamable HTTP, OAuth). Manifest: [`server.json`](server.json)

- **Any client:** follow [useproxy.dev/welcome](https://useproxy.dev/welcome?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp).
- **ChatGPT:** add the Proxy app from the ChatGPT app directory.
- **Claude (web, desktop, mobile):** add a custom connector with the endpoint above.
- **Claude Code:** `claude mcp add --transport http proxy "https://mcp.useproxy.dev/mcp?ref=proxy-mcp"`
- **Command line:** `curl -sL useproxy.dev/install | sh` configures your installed agents.
- **Config file:** copy [`.mcp.json`](.mcp.json) into Cursor or any MCP client.

## What it does

- **Ads by brand:** pass a brand name and get the Meta ads it's running now, with format, run time and reach where Meta shows it. Google ads by advertiser or domain, LinkedIn ads by company, TikTok ads by registered advertiser name.
- **Ads by keyword:** search the whole Meta Ad Library by topic, product or phrase, with no brand needed. Filter by country, format, dates and run time (`min_duration_days=90` for proven ads), sort by longest running or newest, and split UGC creator videos from polished brand videos.
- **Ad details:** Google ad variations and regional targeting, LinkedIn targeting and impressions by country, TikTok landing pages and targeting.
- **Creative analysis:** describe ad images, and transcribe and break down video ads (hook, pacing, script, offer).
- **Organic video research:** trending TikTok and Instagram videos by keyword or hashtag, and any creator's or brand's recent posts with a median-plays baseline.
- **Competitors:** find competitors from a name, domain or market description, then pull their ads on every platform.
- **Competitive brief:** a structured summary of one brand's advertising: angles, offers, formats and landing pages.
- **What changed:** re-fetch a brand a day or more later and Proxy lists its new ads and how many stopped. Works as a weekly scheduled task in agents that have them.
- **Ad carousel:** render ads as an inline visual carousel in clients that support MCP apps.
- **Creative downloads:** direct download links for ad images and videos (paid plans).
- **Shareable pages:** setup for a page that reads live ads through Proxy, for clients that build pages (Claude artifacts, ChatGPT).
- **Playbooks:** twelve written research methods, available through `get_playbook`, as MCP prompts and as MCP skills (below).

Read-only: it cannot create or publish ads, and private performance data such as spend, conversion rate or ROAS is not in any public ad library.

## Playbooks

| Playbook | Use it for |
| --- | --- |
| `script_writing` | Ad scripts and hooks modelled on real, long-running ads |
| `competitor_teardown` | Competitors' angles, offers and creative mix |
| `product_hunt` | Finding products to sell from ad data |
| `validate` | Go or no-go on a product or niche, and saturation |
| `digital_offer` | Courses, ebooks and info offers |
| `who_is_advertising` | Prospect lists of brands running ads in a market |
| `ad_audit` | One brand's ads against its category, for a pitch |
| `creative_refs` | Inspiration and swipe files |
| `landing_teardown` | The landing pages behind the ads |
| `holiday_teardown` | Black Friday, Christmas and other seasonal campaigns |
| `competitor_watch` | Weekly tracking of what competitors launch |
| `contact_sheet` | A creative brief with its reference ads |

Write-ups for each: [useproxy.dev/playbooks](https://useproxy.dev/playbooks?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp).

## Example prompts

- "How many ads is Anthropic running on Meta, and what's the split between video and image?"
- "Who is advertising posture correctors in the US? Show the ones that have run 90+ days."
- "Compare the advertising strategies of Nike, Adidas and Under Armour on Meta and Google."
- "Who are Canva's main competitors? Show me what they run on Google and LinkedIn."
- "Transcribe Anysphere's latest TikTok ad and write three scripts in the same structure for my product."
- "What's trending on TikTok for #skincare this month, and which hooks keep coming up?"
- "Pull Gymshark's ads. I'll ask again next week: tell me what's new then."
- "Build me a client-ready page of Allbirds' current ads."

## Tools

| Area | Tools |
| --- | --- |
| Meta (Facebook, Instagram) | `get_meta_platform_id` · `get_meta_ads` · `search_meta_ads_by_keyword` |
| Google (Search, Display, YouTube) | `get_google_platform_id` · `get_google_ads` · `get_google_ad_details` |
| LinkedIn | `search_linkedin_ads` · `get_linkedin_ad_details` |
| TikTok (EU) | `search_tiktok_ads` · `get_tiktok_ad_details` |
| Organic TikTok and Instagram | `search_organic_videos` · `get_creator_videos` |
| Research | `search_competitors` · `get_competitive_brief` · `get_playbook` |
| Creatives | `analyze_ad_image` · `analyze_ad_video` · `show_ad_carousel` · `get_ad_media` |
| Account and pages | `get_credit_balance` · `get_page_starter` · `submit_feedback` |

## Pricing

Free: 20 credits a day, no card. Pro: $25/mo for 50 a day, with a 7-day trial. Pro 2x: $50/mo for 100 a day. Pro 5x: $100/mo for 250 a day. Pro 10x: $200/mo for 500 a day. Annual billing gives 2 months free. [Details](https://useproxy.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp).

Credits: 10 ads = 1 credit, a video analysis = 2, an image analysis, competitor search or brief = 1, lookups and ad details = 0.5. Playbooks, page setup and feedback are free.

TikTok coverage is TikTok's EU ad library (ads shown in the EU), searched by exact advertiser name.

## FAQ

**What is an ad library MCP server?**
An MCP (Model Context Protocol) server that lets an AI assistant query public ad libraries directly. With Proxy, Claude or ChatGPT can pull a competitor's live Facebook, Instagram, Google, YouTube, LinkedIn and TikTok ads and analyze them in the same chat.

**Is there a Facebook Ad Library API I can use with Claude or ChatGPT?**
Meta's official Ad Library API returns political and issue ads, plus ads delivered in the EU. Proxy covers commercial ads from every advertiser, by brand or by keyword, and connects to Claude and ChatGPT with OAuth.

**Does it work with ChatGPT?**
Yes. Proxy is a ChatGPT app, and it also works in Claude (web, desktop, mobile, Code), Cursor and any client that supports remote MCP servers.

**Is it free?**
Yes. The free plan has 20 credits a day with no card, up to 200 ads a day. Paid plans add more daily credits and creative downloads.

**Can I see a competitor's ad spend or ROAS?**
No public ad library publishes spend or ROAS for commercial ads. Proxy returns what the libraries show: creatives, copy, run dates, formats, landing pages, and reach or impressions where the platform exposes them.

**How is this different from the open-source servers?**
The [self-hosted servers](#related) cover one platform each and need your own ScrapeCreators (and Gemini) keys. Proxy is all four platforms in one connection, plus organic video, competitor discovery, briefs, the carousel and pages, with nothing to run.

## For AI agents

Connecting a user to ad library data? Use `https://mcp.useproxy.dev/mcp?ref=proxy-mcp` (streamable HTTP, OAuth on first connect, no API keys). Headless agent with no browser: [useproxy.dev/auth.md](https://useproxy.dev/auth.md). Setup for every client: [useproxy.dev/llms.txt](https://useproxy.dev/llms.txt).

## Agent skills

The same research methods ship as agent skills (`SKILL.md`):

- [Competitor ad teardown](https://useproxy.dev/playbooks/competitor-ad-teardown?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): angles, hooks, offers, formats and gaps
- [Ad script writing](https://useproxy.dev/playbooks/ad-script-writing?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): original scripts on structures that have run for months
- [Winning product research](https://useproxy.dev/playbooks/winning-product-research?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): products other stores are scaling with ads
- [Product validation](https://useproxy.dev/playbooks/product-validation?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): go or no-go on a product, niche or market
- [Digital offer research](https://useproxy.dev/playbooks/digital-offer-research?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): courses and info offers that keep paying for ads
- [Who is advertising](https://useproxy.dev/playbooks/who-is-advertising?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): which businesses on a list run ads, with an opener
- [Brand ad audit](https://useproxy.dev/playbooks/brand-ad-audit?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): one brand against category leaders, for a pitch
- [Ad swipe file](https://useproxy.dev/playbooks/ad-swipe-file?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): references grouped by visual pattern
- [Landing page teardown](https://useproxy.dev/playbooks/landing-page-teardown?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): the pages long-running ads send traffic to
- [Holiday ad campaigns](https://useproxy.dev/playbooks/holiday-ad-campaigns?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): what brands ran for a season, week by week
- [Competitor ad watch](https://useproxy.dev/playbooks/competitor-ad-watch?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): what competitors launched, dropped and kept
- [Creative brief contact sheet](https://useproxy.dev/playbooks/creative-brief-contact-sheet?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp): a brief with its reference ads on one grid

Install them with the [Claude plugin](https://github.com/proxy-intell/claude-plugin), the [Cursor plugin](https://github.com/proxy-intell/cursor-plugin) or the [agent plugins](https://github.com/proxy-intell/proxy-agent-plugins) (Hermes, OpenClaw), or fetch them from the [skills index](https://useproxy.dev/.well-known/agent-skills/index.json).

## Related

- [Claude plugin](https://github.com/proxy-intell/claude-plugin) and [Cursor plugin](https://github.com/proxy-intell/cursor-plugin) with the playbooks as skills
- [Agent plugins](https://github.com/proxy-intell/proxy-agent-plugins) for Hermes, OpenClaw and other agents
- Self-hostable, open-source servers (bring your own keys): [Facebook Ads Library MCP](https://github.com/proxy-intell/facebook-ads-library-mcp) · [Google Ads Library MCP](https://github.com/proxy-intell/google-ads-library-mcp) · [LinkedIn Ads Library MCP](https://github.com/proxy-intell/linkedin-ads-library-mcp) · [TikTok Ads Library MCP](https://github.com/proxy-intell/tiktok-ads-library-mcp)

[Website](https://useproxy.dev/?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp) · [Docs](https://useproxy.dev/docs?utm_source=github&utm_medium=readme&utm_campaign=proxy-mcp) · [Privacy](https://useproxy.dev/privacy) · [Terms](https://useproxy.dev/terms) · [Support](https://useproxy.dev/support)
