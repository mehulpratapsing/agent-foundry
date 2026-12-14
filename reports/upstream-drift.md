# Upstream drift report

Checked: 2026-12-14 08:35 UTC

This report identifies upstream commits newer than the reviewed pins in `sources.json`. It does **not** change pins, enable tools, or install code. Review upstream changes, licenses, compatibility, and security before updating the manifest.

| Source | Status | Reviewed pin | Current default-branch head |
|---|---|---|---|
| [Everything Claude Code](https://github.com/affaan-m/ECC) | workflow-pack | `90606c8315ee09cafc303515c5f33024db6b9882` | [`4adeee6732a12d1540f49a4d50a38ce8c97f9a53`](https://github.com/affaan-m/ECC/commit/4adeee6732a12d1540f49a4d50a38ce8c97f9a53) |
| [Superpowers](https://github.com/obra/superpowers) | workflow-pack | `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b` | [`522986dabe61efd8bee711a6ffe30df679cf6195`](https://github.com/obra/superpowers/commit/522986dabe61efd8bee711a6ffe30df679cf6195) |
| [Context7](https://github.com/upstash/context7) | mcp | `b5e81de845092694ba1bfc5af15400f319c89b6d` | [`a8fcc1ba72463e10e6576ee01093664dad0aad7f`](https://github.com/upstash/context7/commit/a8fcc1ba72463e10e6576ee01093664dad0aad7f) |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | research-tool | `beabda7486e9a666360b18cdb5c0e759c2c4d20f` | [`3bf3f00078d32d023b3ee150906e7cd006312e8a`](https://github.com/Panniantong/Agent-Reach/commit/3bf3f00078d32d023b3ee150906e7cd006312e8a) |
| [Graphify](https://github.com/Graphify-Labs/graphify) | codebase-tool | `92741d162b2094ffc2fed58cfbd8ee823e9da62c` | [`27692ddcecec0e183315329e8f418a7c1ff62244`](https://github.com/Graphify-Labs/graphify/commit/27692ddcecec0e183315329e8f418a7c1ff62244) |
| [Strix](https://github.com/usestrix/strix) | security-tool | `14cc948c36e90517a774cf32bdfe5d8cd3605b62` | [`6fd105fb8ed968a7c9f1a9e850c720f64f6e8053`](https://github.com/usestrix/strix/commit/6fd105fb8ed968a7c9f1a9e850c720f64f6e8053) |
| [ponytail](https://github.com/DietrichGebert/ponytail) | workflow-pack | `09c434ab73ca43761c5d8b0c5d341926c2fba710` | [`5cc61361772831d090f2f4c37129580d3be692ff`](https://github.com/DietrichGebert/ponytail/commit/5cc61361772831d090f2f4c37129580d3be692ff) |
| [gstack](https://github.com/garrytan/gstack) | workflow-pack | `6f7488a70f23bc71745bde704eda98033cc33bfa` | [`8ddc8e75fac015f0402a39b4c09425ddcaf6bb39`](https://github.com/garrytan/gstack/commit/8ddc8e75fac015f0402a39b4c09425ddcaf6bb39) |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | research-tool | `5228ce8ac720c321374a7ad4f6eebb9eba2d3072` | [`e60c2bec873eb567acf6e2c9b52af5d41ef7699a`](https://github.com/firecrawl/firecrawl/commit/e60c2bec873eb567acf6e2c9b52af5d41ef7699a) |
| [claude-mem](https://github.com/thedotmack/claude-mem) | memory-tool | `73d86abd2617d3f5057f79cacf2aed562f52cf2b` | [`7eae59a8a809f784ed357fa38174223b9557fb91`](https://github.com/thedotmack/claude-mem/commit/7eae59a8a809f784ed357fa38174223b9557fb91) |
| [awesome-opencode](https://github.com/awesome-opencode/awesome-opencode) | discovery-catalog | `bcc5c03cec19789b45ef9af4a969e3fe3fd7431b` | [`c125252fe11f2021c58545e705d4f69d5c6092f0`](https://github.com/awesome-opencode/awesome-opencode/commit/c125252fe11f2021c58545e705d4f69d5c6092f0) |

## Review checklist

- Read upstream release notes and the commit range.
- Confirm the current license and any compatibility changes.
- Decide explicitly whether to update the reviewed pin or enabled status.
- Update `last_reviewed` only after human review.
