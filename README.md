# The Hidden MCP Schema Token Tax & Prompt Cache Invalidation Dataset (2027)

> **Canonical Research Report**: [The Hidden MCP Schema Token Tax Benchmark 2027 (tryouraitools.com)](https://tryouraitools.com/research/mcp-schema-token-tax-benchmark-2027/)
> **Interactive 32-Server MCP Token Calculator (Free, Zero Upload)**: [https://tryouraitools.com/tools/mcp-token-calculator/](https://tryouraitools.com/tools/mcp-token-calculator/)
> **Full Compliance & Developer Research Hub**: [https://tryouraitools.com/research/](https://tryouraitools.com/research/)
> **Free Open VSX IDE Linter**: [MCP Token Cost & Schema Linter](https://open-vsx.org/extension/flyinghippo/mcp-token-cost-schema-linter)
> **Companion Open VSX Security Guard**: [AI SlopSquat & MCP Config Guard](https://open-vsx.org/extension/flyinghippo/ai-slopsquat-mcp-guard)
> **Developer Toolkit Hub**: [https://tryouraitools.com/kit/](https://tryouraitools.com/kit/)

![Top 12 Heaviest Open-Source MCP Servers by Schema Token Tax](./charts/reportB-mcp-schema-token-tax-top12-2027.svg)

![MCP Prompt Cache Invalidation Patterns](./charts/reportB-mcp-cache-invalidation-patterns-2027.svg)

## Key Empirical Findings (`n = 32` Live Open-Source npm MCP Servers, Dec 26, 2026)
- **37.5% (12/32)** exceed the **4,000-token** per-server schema warning budget; mean overhead is **4,720 tokens/server** (median **2,380 tokens/server**; combined across all 32 servers: **151,048 tokens**).
- **Heaviest Audited Servers**: `@apify/actors-mcp-server` (**34,814 tok**), `firecrawl-mcp` (**25,984 tok**), `mcp-server-kubernetes` (**12,785 tok**), `@notionhq/notion-mcp-server` (**11,251 tok**), `@shopify/dev-mcp` (**7,162 tok**).
- **Prompt Cache Invalidation Anti-Patterns**:
  - **31.3% (10/32)** interpolate runtime template variables (`${...}`) inside tool descriptions.
  - **25.0% (8/32)** invoke dynamic `notifications/tools/list_changed` mutations mid-session.
  - **50.0% (16/32)** ship oversized descriptions (>300 chars) and **12.5% (4/32)** embed wide enum arrays.

## Included Open Dataset Files (MIT Licensed, Zero PII)
- `data/reportB_mcp_schema_token_tax_sanitized.csv` (32 audited npm MCP servers)
- `data/reportB_mcp_schema_token_tax_raw.json` (Full structured JSON output with tarball versions and timestamps)
- `schema-dataset-jsonld.json` (Schema.org `Dataset` JSON-LD metadata)

## Citation (Markdown / Articles / Newsletters)
```markdown
Source: [TryOurAITools.com Hidden MCP Schema Token Tax Benchmark 2027](https://tryouraitools.com/research/mcp-schema-token-tax-benchmark-2027/) (Open CSV Dataset: [GitHub](https://github.com/xiaomo945/mcp-schema-token-tax-dataset-2027)).
```

- **Study #20 (Top 120 npm MCP Supply-Chain Empirical Audit · 1.3B Monthly DLs)**: [Open Audit Findings Gist](https://gist.github.com/xiaomo945/3a26930b3197b8c845a1c3d294c1f703) · [Zero-Upload MCP Token & Security Calculator](https://tryouraitools.com/tools/mcp-token-calculator/)
- **Live Study #20 Canonical Report (Top 120 npm MCP Supply-Chain Provenance Audit)**: [Read Full Canonical Report](https://tryouraitools.com/research/mcp-npm-supply-chain-provenance-audit-2027/)
- **Study #22 (2027 Python PyPI MCP PEP 740 Attestation & Supply-Chain Audit)**: [View Open Findings Gist](https://gist.github.com/xiaomo945/1e2347fa789818e5efc6ee95f3f5761c) · [Companion npm MCP Study #20](https://tryouraitools.com/research/mcp-npm-supply-chain-provenance-audit-2027/)
- **Live Study #22 Canonical Report (2027 Python PyPI MCP Supply-Chain & PEP 740 Audit)**: [Read Full Canonical Report](https://tryouraitools.com/research/python-pypi-mcp-supply-chain-pep740-audit-2027/)
