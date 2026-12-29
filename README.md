<!-- ryze-readme-header-v7 -->

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-local-seo-cursor-plugin&amp;utm_content=readme_logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/ryze-wordmark-dark.png">
      <img alt="Ryze AI" src="assets/ryze-wordmark-light.png" width="270">
    </picture>
  </a>
</p>

<h1 align="center">Local SEO by Ryze AI - Cursor Plugin</h1>

<p align="center">Use Cursor to manage your Google Business Profile and read its performance next to Google Analytics and Google Ads. Connect an account to get started.</p>

<p align="center"><a href="#what-changes-with-ryze">What changes with Ryze</a> · <a href="#install">Install</a> · <a href="#related-ryze-repositories">Related repositories</a> · <a href="#license">License</a></p>

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-local-seo-cursor-plugin&amp;utm_content=readme_badge"><img alt="Ryze AI" src="https://img.shields.io/badge/Ryze_AI-FF6B35"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-16a34a"></a>
</p>

## What changes with Ryze

| Capability | Without [Ryze](https://www.get-ryze.ai/) | With [Ryze](https://www.get-ryze.ai/) |
| --- | :---: | :---: |
| Review your own listing details | ✅ | ✅ |
| Review public customer reviews | ✅ | ✅ |
| Reply to reviews and publish posts on a connected Google Business Profile from Cursor | ❌ | ✅ |
| Pull performance data for a connected Google Business Profile from Cursor | ❌ | ✅ |
| Read authorized GA4 or Google Ads reports alongside listing data in the same chat | ❌ | ✅ |

You can review listings and public reviews directly, or [connect Ryze in Cursor](https://www.get-ryze.ai/developers) to bring your profile data into chat.

## Install

**In Cursor:**

Open **Cursor › Settings › MCP › Add new MCP server**. Select `http` and enter this URL:

```
https://localseo.get-ryze.ai/mcp
```

Or add the following entry to your project's `.cursor/mcp.json`. The same entry is in [mcp.json](mcp.json):

```json
{ "mcpServers": { "local-seo-by-ryze-ai": { "url": "https://localseo.get-ryze.ai/mcp" } } }
```

When Cursor opens a browser tab, sign in to [Ryze](https://www.get-ryze.ai/) and allow access. You don’t need an API key. To add the server to Claude Code, run `claude mcp add local-seo --transport http https://localseo.get-ryze.ai/mcp`.

## Requirements

You can connect accounts before you choose a [Ryze AI](https://www.get-ryze.ai/) plan. To use the tools, you need an active [Ryze](https://www.get-ryze.ai/) plan or a 7-day trial. The assistant shows you the link the first time a tool requires a plan.

## What you can do

- **Google Business Profile**: read the listing, reviews and replies, posts, photos, attributes, daily Search and Maps performance and the search terms that showed it; reply to reviews, publish or delete posts, add photos, update hours, categories, description and attributes.
- **Google Analytics** (read-only): GA4 reports, traffic by channel, landing pages and key events.
- **Google Ads** (read-only): account summaries, GAQL reports, keyword ideas and recommendations.

To see a platform’s account tools, connect the platform in [Ryze](https://www.get-ryze.ai/).

## Safety

Tools are labeled by what they do: read data, make changes, or delete content. Your connected accounts determine which actions are allowed.

## Links

- [Website](https://www.get-ryze.ai?utm_source=github&utm_content=local-seo-cursor-plugin)
- [Privacy policy](https://www.get-ryze.ai/privacy?utm_source=github&utm_content=local-seo-cursor-plugin)
- Support: hello@get-ryze.ai

Local SEO by [Ryze AI](https://www.get-ryze.ai/) is an independent product. It is not affiliated with or endorsed by Google.

[First run](FIRST-RUN.md)

## Related [Ryze](https://www.get-ryze.ai/) repositories

- [Ryze AI - SEO Claude Skills for Google Search Console](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-seo-skills): Claude skills for Google Search Console audits, traffic drops, indexing, and keyword research, with optional [Ryze AI](https://www.get-ryze.ai/) access.
- [Ryze AI - Google Search Console MCP and Claude Skills](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-google-search-console-mcp): Claude skills to review Search Console traffic, queries and indexing, with an offline CSV path.
- [Ryze AI - Technical SEO Claude skills](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-technical-seo-claude-skills): Claude skills to audit crawl findings, indexing, internal links and Product schema with local examples.

## License

[MIT](LICENSE)

---

<p align="center"><a href="https://www.get-ryze.ai/">Ryze AI</a> · <a href="https://help.get-ryze.ai/">Help Center</a></p>
