# TeamStation AI MCP server

Nearshore engineering answers for CTOs and CIOs, straight from the source. TeamStation AI is a Distributed Engineering OS that US companies use to build, run and govern software engineering teams in Latin America.

This is a hosted, read-only MCP server. No sign-in and nothing to install.

```
https://mcp.teamstation.dev/mcp
```

[Documentation](https://mcp.teamstation.dev/docs) · [Privacy](https://mcp.teamstation.dev/privacy) · [teamstation.dev](https://teamstation.dev) · [Glama listing](https://glama.ai/mcp/connectors/dev.teamstation.mcp/teamstation-ai)

## Connect

Claude Code:

```bash
claude mcp add --transport http teamstation https://mcp.teamstation.dev/mcp
```

Gemini CLI:

```bash
gemini extensions install https://github.com/TeamStationAIAxiomVertex/teamstation-mcp
```

Cursor and other clients:

```json
{ "mcpServers": { "teamstation": { "url": "https://mcp.teamstation.dev/mcp" } } }
```

## What you can ask

- What does a cost effective nearshore engineering team look like for my company?
- How is this different from IT staffing or a development vendor?
- Can engineering bought through AWS Marketplace count toward our AWS PPA or EDP commitment?
- How does TeamStation measure how an engineer reasons, and what does it not claim?
- Plan a team for a fintech product in Mexico over 12 months.

## Tools

| Tool | What it answers |
|---|---|
| search_teamstation | Search of published answer cards and website pages |
| get_answer_card | The full text of one answer card |
| get_site_page | The text of one teamstation.dev page |
| get_company_brief | Who we are, the method, the science, countries, how to start |
| get_axiom_cortex_science | The Axiom Cortex evidence file and its limits |
| get_aws_marketplace_guide | Buying through AWS Marketplace, commitments and lock-in |
| get_pricing_model | The Managed Engineering Seat pricing and operating cost model |
| get_capacity_plan | A team plan with cost range and delivery risk |
| get_vendor_comparison | TeamStation's published comparison with other vendors |
| get_knowledge_graph | The public knowledge graphs |
| get_brand_system | How to name and describe TeamStation AI |
| get_llms_txt | The starting file for AI agents |

## Limits

- Capacity plans and prices are planning estimates, not quotes.
- A purchase through AWS Marketplace may count toward a PPA or EDP commitment, as the buyer's AWS account team confirms.
- Axiom Cortex is an evidence layer. It is not an automated hiring decision.
- Vendor comparisons are authored by TeamStation AI.

## License

The files in this project are under the MIT license. The license covers these files, not the hosted service or its content.
