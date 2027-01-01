# DEEV MCP

Connect your assistant to [DEEV](https://deevapp.com/mcp) to explore image, video and audio models, get a quote and generate media with your account. This repository contains connection examples for MCP clients.

## Remote connection

Add the following URL as a remote HTTP MCP server and sign in through the browser.

```text
https://mcp.deevapp.com/mcp
```

Choose one setup for each client. The hosted connection works without installing the DEEV CLI.

### Codex

```sh
codex mcp add deev --url https://mcp.deevapp.com/mcp
codex mcp login deev
```

For manual configuration see [codex.toml](codex.toml). Merge the server entry into your existing configuration.

### Claude Code

```sh
claude mcp add --transport http --scope user deev https://mcp.deevapp.com/mcp
```

Open `/mcp`, select DEEV and complete authentication. For other clients that accept an HTTP server under `mcpServers`, see [remote.json](remote.json).

### Local server

If your host only supports stdio, install the [DEEV CLI](https://github.com/vrtmis-ai/deev-cli), run `deev login` and use [local.json](local.json). The host must be able to find the `deev` executable.

## Check the connection

> List the available DEEV image models. Do not upload files or generate anything.

Then try a quote. Ask the assistant to show the selected model and the cost before you approve generation. File access and previews depend on your host. Share only the files you want to use. Keep authorization codes, tokens and private media out of issues.

For task-specific guidance see [DEEV Skills](https://github.com/vrtmis-ai/deev-skills). Available tools depend on the connected server. If a tool is missing, check the connection and available tool list before retrying.

## راهنمای فارسی

برای اتصال مستقیم، آدرس بالا را در بخش MCP برنامه وارد کنید و در مرورگر وارد حساب دیو شوید. برای تست اتصال بگویید «فقط مدل‌های تصویر دیو رو فهرست کن و چیزی نساز». برای ساخت، اول قیمت را بگیرید. اگر فایل لازم است فقط همان فایل را انتخاب کنید.
