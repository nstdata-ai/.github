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

When your client opens Nstdata in the browser, sign in, confirm the billing workspace, and authorize the connection. [Client setup guide](https://github.com/nstdata-ai/nstdata-mcp-server#2-choose-your-client)

For hosted Crawl, follow the setup guide for [Google Antigravity](https://github.com/nstdata-ai/nstdata-mcp-server/blob/main/docs/antigravity.md), [OpenClaw](https://github.com/nstdata-ai/nstdata-mcp-server/blob/main/docs/openclaw.md), or [Hermes Agent](https://github.com/nstdata-ai/nstdata-mcp-server#hermes-agent). For Gemini CLI, install the [local Crawl extension](https://github.com/nstdata-ai/nstdata-mcp-server/blob/main/docs/mcp.md#gemini-cli-extension).

**Try it in your assistant**

> Use Nstdata to read https://example.com/ and return the page title, source URL, and main text as Markdown.

For a page that loads content with JavaScript, ask the agent to enable rendering on the first scrape and wait for the content you need.

**For HTTP/HTTPS proxy tools**, run the local MCP server to check a configured proxy or fetch a page through it. [Local setup](https://github.com/nstdata-ai/nstdata-mcp-server#run-locally) · [MCP repository](https://github.com/nstdata-ai/nstdata-mcp-server)

## Build with your stack

- **Crawl SDKs** · Fetch web content from [Python](https://github.com/nstdata-ai/crawl-py), [Node.js](https://github.com/nstdata-ai/crawl-node), or [Go](https://github.com/nstdata-ai/crawl-go).
- **n8n Cloud and self-hosted n8n** · Search the node picker for **Nstdata Crawl**. The verified node reads one URL per input item and passes Markdown, HTML, or links to the next step. [n8n directory](https://n8n.io/integrations/nstdata-crawl/) · [Daily coffee digest example](https://github.com/nstdata-ai/n8n-nodes-nstdata#example-workflow--daily-coffee-digest)
- **Dify** · Add Nstdata Crawl to a workflow to turn a page into a source-linked knowledge document or extract a product quote with its supporting text. [Dify Marketplace](https://marketplace.dify.ai/plugins/nstdata-dev/nstdata-crawl) · [Plugin and workflow templates](https://github.com/nstdata-ai/dify-plugin-nstdata-crawl)
- **Agent skills** · Choose from 17 individually installable workflows. Export a documentation section with its source URLs, compare regional prices, or audit a site's titles and links. [Browse the skill catalog](https://github.com/nstdata-ai/nstdata-skills#workflow-catalog)

## Example workflows

**Build a searchable documentation index.** Try one article in the Crawl Playground and inspect the Markdown. Then start a site-wide crawl from the documentation root, set a page limit, and send the results to your search index. [Crawl guide](https://docs.nstdata.io/docs/crawl)

**Check a localized storefront.** Start a Cloud Browser session in a supported proxy region. Use Playwright to select a product variant and read its displayed price and currency. Repeat in a second region to compare what shoppers see. [Browser automation examples](https://docs.nstdata.io/docs/cloud-browser/browser-automation)

**Check a proxy before adding it to a pool.** Generate an endpoint with the Proxy SDK and test it with the [HTTP/HTTPS proxy checker](https://github.com/nstdata-ai/nstdata-proxy-checker). When operating several pools, use Proxy Manager to assign routing rules and inspect traffic.

## Crawl benchmarks

Compare Markdown token counts on the same pages, inspect raw outputs, or reproduce the nested documentation crawl against the FastAPI sitemap. The repository includes the scripts, test cases, and results. [Explore the benchmarks](https://github.com/nstdata-ai/nstdata-crawl-benchmarks)

---

For SDK or integration issues, open an issue in the relevant [Nstdata repository](https://github.com/orgs/nstdata-ai/repositories).
