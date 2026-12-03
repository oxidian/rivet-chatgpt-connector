# Rivet by Oxidian ChatGPT connector

[Rivet](https://rivet.oxidian.com) is AI bid writing software for European public sector tenders, including ESA, EUMETSAT, and ECMWF.

Rivet's ChatGPT connector lets ChatGPT read your bids and suggest edits and comments in them, acting as you.

## How do I connect ChatGPT to Rivet?

You need a Rivet account. Add `https://rivet-api.oxidian.com/mcp` in ChatGPT as a custom MCP server. The [setup guide](https://rivet.oxidian.com/chatgpt) has the steps and everything ChatGPT can do in Rivet.

## How is the plugin packaged?

`plugin.json` describes the plugin and `mcp.json` declares Rivet's MCP server. The ZIP that OpenAI's plugin directory takes is this repository as an archive:

```
git archive --format=zip -o rivet.zip HEAD
```

## Licence

Apache 2.0. See [LICENSE](LICENSE).
