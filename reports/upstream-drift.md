# Upstream drift report

Checked: 2026-12-21 08:30 UTC

This report identifies upstream commits newer than the reviewed pins in `sources.json`. It does **not** change pins, enable tools, or install code. Review upstream changes, licenses, compatibility, and security before updating the manifest.

| Source | Status | Reviewed pin | Current default-branch head |
|---|---|---|---|
| [Everything Claude Code](https://github.com/affaan-m/ECC) | workflow-pack | `90606c8315ee09cafc303515c5f33024db6b9882` | [`e705de70b1a7ce068f00f12385405d3ad90373fd`](https://github.com/affaan-m/ECC/commit/e705de70b1a7ce068f00f12385405d3ad90373fd) |
| [Superpowers](https://github.com/obra/superpowers) | workflow-pack | `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b` | [`522986dabe61efd8bee711a6ffe30df679cf6195`](https://github.com/obra/superpowers/commit/522986dabe61efd8bee711a6ffe30df679cf6195) |
| [Context7](https://github.com/upstash/context7) | mcp | `b5e81de845092694ba1bfc5af15400f319c89b6d` | [`c06841ef69327d3007203e249266ce7597d96f79`](https://github.com/upstash/context7/commit/c06841ef69327d3007203e249266ce7597d96f79) |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | research-tool | `beabda7486e9a666360b18cdb5c0e759c2c4d20f` | [`3bf3f00078d32d023b3ee150906e7cd006312e8a`](https://github.com/Panniantong/Agent-Reach/commit/3bf3f00078d32d023b3ee150906e7cd006312e8a) |
| [Graphify](https://github.com/Graphify-Labs/graphify) | codebase-tool | `92741d162b2094ffc2fed58cfbd8ee823e9da62c` | [`2229fd5871a460d383406b889fe3ba1f7108a418`](https://github.com/Graphify-Labs/graphify/commit/2229fd5871a460d383406b889fe3ba1f7108a418) |
| [Strix](https://github.com/usestrix/strix) | security-tool | `14cc948c36e90517a774cf32bdfe5d8cd3605b62` | [`352d8da049f565b261fb0d9c90e52542358e51be`](https://github.com/usestrix/strix/commit/352d8da049f565b261fb0d9c90e52542358e51be) |
| [ponytail](https://github.com/DietrichGebert/ponytail) | workflow-pack | `09c434ab73ca43761c5d8b0c5d341926c2fba710` | [`c01848810e995f356b91dfcf5d1d24fa8c5dda67`](https://github.com/DietrichGebert/ponytail/commit/c01848810e995f356b91dfcf5d1d24fa8c5dda67) |
| [gstack](https://github.com/garrytan/gstack) | workflow-pack | `6f7488a70f23bc71745bde704eda98033cc33bfa` | [`d26318f5bbba83c92a01176a7b9deb38d26c21d5`](https://github.com/garrytan/gstack/commit/d26318f5bbba83c92a01176a7b9deb38d26c21d5) |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | research-tool | `5228ce8ac720c321374a7ad4f6eebb9eba2d3072` | [`9d4422dcd4fd8894a565bffa9d9dfecc3dff73c0`](https://github.com/firecrawl/firecrawl/commit/9d4422dcd4fd8894a565bffa9d9dfecc3dff73c0) |
| [claude-mem](https://github.com/thedotmack/claude-mem) | memory-tool | `73d86abd2617d3f5057f79cacf2aed562f52cf2b` | [`72eed313d8d19e7e24400f41cd88c809cc83dd6d`](https://github.com/thedotmack/claude-mem/commit/72eed313d8d19e7e24400f41cd88c809cc83dd6d) |
| [awesome-opencode](https://github.com/awesome-opencode/awesome-opencode) | discovery-catalog | `bcc5c03cec19789b45ef9af4a969e3fe3fd7431b` | [`b24c7a98de0bd53833148c666cafb383877e9dfb`](https://github.com/awesome-opencode/awesome-opencode/commit/b24c7a98de0bd53833148c666cafb383877e9dfb) |

## Review checklist

- Read upstream release notes and the commit range.
- Confirm the current license and any compatibility changes.
- Decide explicitly whether to update the reviewed pin or enabled status.
- Update `last_reviewed` only after human review.
