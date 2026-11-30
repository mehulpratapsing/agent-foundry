# Upstream drift report

Checked: 2026-11-30 08:32 UTC

This report identifies upstream commits newer than the reviewed pins in `sources.json`. It does **not** change pins, enable tools, or install code. Review upstream changes, licenses, compatibility, and security before updating the manifest.

| Source | Status | Reviewed pin | Current default-branch head |
|---|---|---|---|
| [Everything Claude Code](https://github.com/affaan-m/ECC) | workflow-pack | `90606c8315ee09cafc303515c5f33024db6b9882` | [`4adeee6732a12d1540f49a4d50a38ce8c97f9a53`](https://github.com/affaan-m/ECC/commit/4adeee6732a12d1540f49a4d50a38ce8c97f9a53) |
| [Superpowers](https://github.com/obra/superpowers) | workflow-pack | `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b` | [`22f0b463e7a5e579904dd6211a520321035526f7`](https://github.com/obra/superpowers/commit/22f0b463e7a5e579904dd6211a520321035526f7) |
| [Context7](https://github.com/upstash/context7) | mcp | `b5e81de845092694ba1bfc5af15400f319c89b6d` | [`dd443f807fb8d4d54ed05ffde176b21c159530ae`](https://github.com/upstash/context7/commit/dd443f807fb8d4d54ed05ffde176b21c159530ae) |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | research-tool | `beabda7486e9a666360b18cdb5c0e759c2c4d20f` | [`8d9ecc1f5521fe7d223cde782aaa4005695e2671`](https://github.com/Panniantong/Agent-Reach/commit/8d9ecc1f5521fe7d223cde782aaa4005695e2671) |
| [Graphify](https://github.com/Graphify-Labs/graphify) | codebase-tool | `92741d162b2094ffc2fed58cfbd8ee823e9da62c` | [`5d962d2da8a9d8f50d632aaa8686d63dcf2450ff`](https://github.com/Graphify-Labs/graphify/commit/5d962d2da8a9d8f50d632aaa8686d63dcf2450ff) |
| [Strix](https://github.com/usestrix/strix) | security-tool | `14cc948c36e90517a774cf32bdfe5d8cd3605b62` | [`aa66dc203809235d11a3d117a9f8d524a1d741ee`](https://github.com/usestrix/strix/commit/aa66dc203809235d11a3d117a9f8d524a1d741ee) |
| [ponytail](https://github.com/DietrichGebert/ponytail) | workflow-pack | `09c434ab73ca43761c5d8b0c5d341926c2fba710` | [`ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10`](https://github.com/DietrichGebert/ponytail/commit/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10) |
| [gstack](https://github.com/garrytan/gstack) | workflow-pack | `6f7488a70f23bc71745bde704eda98033cc33bfa` | [`4f96df4d7574a47e4f62ef0d94f3c50530aa44ae`](https://github.com/garrytan/gstack/commit/4f96df4d7574a47e4f62ef0d94f3c50530aa44ae) |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | research-tool | `5228ce8ac720c321374a7ad4f6eebb9eba2d3072` | [`73aea360cd271c5b55a24634995c277a61e6a2b9`](https://github.com/firecrawl/firecrawl/commit/73aea360cd271c5b55a24634995c277a61e6a2b9) |
| [claude-mem](https://github.com/thedotmack/claude-mem) | memory-tool | `73d86abd2617d3f5057f79cacf2aed562f52cf2b` | [`a9db4e011bed14673170531e3ab6da488016e58e`](https://github.com/thedotmack/claude-mem/commit/a9db4e011bed14673170531e3ab6da488016e58e) |
| [awesome-opencode](https://github.com/awesome-opencode/awesome-opencode) | discovery-catalog | `bcc5c03cec19789b45ef9af4a969e3fe3fd7431b` | [`c125252fe11f2021c58545e705d4f69d5c6092f0`](https://github.com/awesome-opencode/awesome-opencode/commit/c125252fe11f2021c58545e705d4f69d5c6092f0) |

## Review checklist

- Read upstream release notes and the commit range.
- Confirm the current license and any compatibility changes.
- Decide explicitly whether to update the reviewed pin or enabled status.
- Update `last_reviewed` only after human review.
