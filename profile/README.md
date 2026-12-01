<a href="https://www.nstdata.io/?utm_source=github&amp;utm_medium=social&amp;utm_campaign=organization_profile"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/banner-compact.png"><img src="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/banner.png" alt="Nstdata — Web data infrastructure. Use one balance for Proxy, Crawl, and Cloud Browser. No additional subscription required."></picture></a>

[Website](https://www.nstdata.io/?utm_source=github&utm_medium=social&utm_campaign=organization_profile) · [Documentation](https://docs.nstdata.io/docs/introduction) · [Dashboard](https://app.nstdata.io/)

## Products

<p align="center">
<a href="https://docs.nstdata.io/docs/crawl#quick-start"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/crawl-compact.png"><img src="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/crawl.png" width="49%" alt="Crawl — Turn pages and entire sites into clean Markdown. Scrape a page."></picture></a>
<a href="https://docs.nstdata.io/docs/cloud-browser/browser-automation#2-quick-start"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/cloud-browser-compact.png"><img src="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/cloud-browser.png" width="49%" alt="Cloud Browser — Click, type, and inspect pages in a cloud browser. Connect a browser."></picture></a>
</p>

<p align="center">
<a href="https://github.com/nstdata-ai/nstdata-proxy-sdk-node"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/proxy-compact.png"><img src="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/proxy.png" width="49%" alt="Proxy — Send requests through a region of your choice. Get a proxy."></picture></a>
<a href="https://github.com/nstdata-ai/proxy-manager"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/proxy-manager-compact.png"><img src="https://raw.githubusercontent.com/nstdata-ai/.github/main/profile/assets/proxy-manager.png" width="49%" alt="Proxy Manager — Route traffic across proxy pools and inspect requests. Deploy with Compose."></picture></a>
</p>

## Nstdata MCP

Connect your AI assistant to Nstdata Crawl to read pages as Markdown or collect content from a website.

**Paste this prompt into your agent** (Codex, Cursor, or Claude Code).

```text
Connect Nstdata Crawl MCP in this client using the instructions at https://raw.githubusercontent.com/nstdata-ai/nstdata-skills/main/nstdata-mcp-onboarding/SKILL.md
```

When your client opens Nstdata in the browser, sign in and authorize the connection. [Client setup guide](https://github.com/nstdata-ai/nstdata-mcp-server#2-choose-your-client)

**Try it in your assistant**

> Use Nstdata to read https://example.com/ and return the page title, source URL, and main text as Markdown.

**For HTTP/HTTPS proxy tools**, run the local MCP server to check a configured proxy or fetch a page through it. [Local setup](https://github.com/nstdata-ai/nstdata-mcp-server#run-locally) · [MCP repository](https://github.com/nstdata-ai/nstdata-mcp-server) · [Agent skills](https://github.com/nstdata-ai/nstdata-skills)

## Build with your stack

- **Crawl SDKs** · Fetch web content from [Python](https://github.com/nstdata-ai/crawl-py), [Node.js](https://github.com/nstdata-ai/crawl-node), or [Go](https://github.com/nstdata-ai/crawl-go).
- **Self-hosted n8n** · Use the [Crawl community node](https://github.com/nstdata-ai/n8n-nodes-nstdata) to pass Markdown, HTML, or links to the next step in a workflow.

## Example workflows

**Build a searchable documentation index.** Try one article in the Crawl Playground and inspect the Markdown. Then start a site-wide crawl from the documentation root, set a page limit, and send the results to your search index. [Crawl guide](https://docs.nstdata.io/docs/crawl)

**Check a localized storefront.** Start a Cloud Browser session in a supported proxy region. Use Playwright to select a product variant and read its displayed price and currency. Repeat in a second region to compare what shoppers see. [Browser automation examples](https://docs.nstdata.io/docs/cloud-browser/browser-automation)

**Check a proxy before adding it to a pool.** Generate an endpoint with the Proxy SDK and test it with the [HTTP/HTTPS proxy checker](https://github.com/nstdata-ai/nstdata-proxy-checker). When operating several pools, use Proxy Manager to assign routing rules and inspect traffic.

---

For SDK or integration issues, open an issue in the relevant [Nstdata repository](https://github.com/orgs/nstdata-ai/repositories).
