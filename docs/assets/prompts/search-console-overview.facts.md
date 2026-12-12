# Search Console MCP overview: public fact inventory

Source baseline: public `main` at [`d0d039fbe3fbbd21177cdcd338e26e00dabd7bd3`](https://github.com/FlorianBruniaux/google-search-console-mcp/tree/d0d039fbe3fbbd21177cdcd338e26e00dabd7bd3). This describes inspected source and documentation, not a new provider runtime validation or a claim about a newer PyPI artifact.

| Visible claim | Public source at the baseline | Scope and limit |
| --- | --- | --- |
| Caller selects scope through MCP or `gsc-cli` | [Server](../../../src/gsc_mcp/server.py), [CLI](../../../src/gsc_mcp/cli.py), [registry](../../../src/gsc_mcp/registry.py) | Alternative entry points. Configured MCP families may expose a subset. |
| Server retrieves and analyzes GSC, Bing, GA4, CrUX and public pages | [Registry](../../../src/gsc_mcp/registry.py), [setup](../../google-setup.md), [Bing setup](../../bing-setup.md) | Provider access is independent. CrUX needs its own API key. Public-page audits such as `page_technical_audit` do not need Google authentication. |
| Supplied crawl data is an input | [Crawl preview](../../../src/gsc_mcp/tools/crawl_import.py) | Bounded caller-supplied data, not an unrestricted autonomous crawler or authenticated proof of origin. |
| Structured JSON, diagnostics and evidence | [Metadata](../../../src/gsc_mcp/meta.py), [field evidence](../../../src/gsc_mcp/evidence.py), [analytics](../../../src/gsc_mcp/tools/analytics.py) | Check coverage and unavailable markers. Evidence annotations concern declared fields, not every nested metric. No universal completeness claim. |
| Assistant explains observations and proposes priorities | [README introduction and examples](../../../README.md#what-you-get) | Interpretation belongs to the external client. Possible causes remain hypotheses. The normal server does not edit the site. |
| User reviews edits, caller confirms remote writes | [README safety protocol](../../../README.md#submission-workflow-and-confirmation), [caller instructions](../../../CLAUDE.md#architecture), [Bing write guards](../../../src/gsc_mcp/tools/bing_webmaster.py) | Confirmation is a caller obligation, not a universal enforced server gate. Bing batch submission currently refuses unknown quota semantics. No remote write was made for this artwork. |
| Few clicks example: inspect title and description, propose an edit | [Search analytics](../../../src/gsc_mcp/tools/analytics.py), `page_technical_audit` in [content tools](../../../src/gsc_mcp/tools/content.py), [README example](../../../README.md#what-you-get) | Illustrative workflow, no invented result or measured gain. |
| Recurring checks require a scheduler | [README](../../../README.md#what-you-get) | No autonomous schedule is implied. |
| Comparisons do not establish causes; engine positions stay separate | [Cross-engine comparison](../../../src/gsc_mcp/tools/search_compare.py), [change comparison](../../../src/gsc_mcp/tools/search_breakdown.py) | Cross-engine click/impression deltas require exact equal observed windows. |
| Submission acceptance does not prove indexation or ranking gains | [README protocol](../../../README.md#submission-workflow-and-confirmation), [Bing submissions](../../../src/gsc_mcp/tools/bing_webmaster.py) | Report returned API status only. |

## Existing artwork reviewed

- `gsc-mcp-workflow.png` and `gsc-mcp-workflow-96.png`: English five-stage neon diagrams. Retain as historical assets. Their tool counters are release snapshots. The broad “guarded writes” label obscures caller responsibilities, so the new diagram names the caller protocol explicitly.
- `gemini/native/search-evidence-map.jpg` and `gemini/native/guarded-action-loop.jpg`: existing conceptual illustrations without labels. Retain unchanged. They do not replace the explanatory main diagram.
- No French main README or French counterpart of the workflow image exists in this baseline. The bilingual documentation and existing site screenshots are unchanged.
- Existing tracked SVG assets are retained. No technical vector source is replaced or removed.

The new overview deliberately omits tool counts, experimental native report workflows, causal promises and unmeasured ranking gains. Only the main English infographic is generated.
