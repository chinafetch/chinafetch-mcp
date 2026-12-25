<img src="https://mcp.chinafetch.com/icon-256.png" alt="ChinaFetch" width="64" height="64">

# ChinaFetch MCP server

ChinaFetch gives an AI agent product data from China's marketplaces: 1688, Taobao, Tmall,
Alibaba.com and AliExpress. The agent can search products, open one with its prices, variants and
stock, and look at the seller. It reads only: it places no order and contacts no seller. A call
costs $0.002 to $0.006, and a failed call is free.

This is a hosted server: there is nothing to install. This repository holds its description, not its
code, which is private.

- **Address:** `https://mcp.chinafetch.com/mcp`
- **Transport:** Streamable HTTP
- **Docs:** https://docs.chinafetch.com/mcp

## What an agent can do

|                               | 1688 | Taobao and Tmall | Alibaba.com | AliExpress |
| ----------------------------- | ---- | ---------------- | ----------- | ---------- |
| Search products by keyword    | yes  | yes              | yes         | yes        |
| Search products by picture    | yes  | no               | yes         | yes        |
| Open a product                | yes  | yes              | yes         | yes        |
| Read the reviews of a product | yes  | no               | no          | yes        |
| Look at a shop or supplier    | yes  | yes              | yes         | yes        |
| List the products of a shop   | yes  | yes              | yes         | yes        |
| Search suppliers by product   | yes  | no               | no          | no         |

Every tool and its price: https://docs.chinafetch.com/mcp/tools

## Connect

You need a [ChinaFetch account](https://app.chinafetch.com/sign-up). A new account gets $1.00 of
free credits, with no card.

**Claude and ChatGPT:** add the server by its address, then sign in with your ChinaFetch account.
The [docs](https://docs.chinafetch.com/mcp) show each step.

**Claude Code:** use your API key.

```bash
claude mcp add --transport http chinafetch https://mcp.chinafetch.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

**Other clients:** a client that speaks Streamable HTTP and lets you set a header can connect with
your API key. We have not tested VS Code, Cursor, Codex and Gemini CLI ourselves.

Keep your key in the header. Never put it in the address of the server or in a chat.

## Try it

```text
Find ceramic vases on 1688 and show me the five that sell the most.
```

## Costs

Calls are paid from the credits of your account. A failed call is free, and so is a search that
finds nothing. Every answer says what it cost and what is left. See
[costs and limits](https://docs.chinafetch.com/mcp/costs).

## Help

support@chinafetch.com · [Privacy](https://chinafetch.com/privacy) ·
[Terms](https://chinafetch.com/terms)

ChinaFetch is independent. It is not affiliated with or endorsed by 1688, Taobao, Tmall, Alibaba.com
or AliExpress.

The text of this repository is under [CC BY 4.0](LICENSE). The ChinaFetch name and logo are not.
