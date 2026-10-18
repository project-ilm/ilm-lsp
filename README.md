# ilm-lsp — language server for ILM/Hindawi

**Status: skeleton.** An LSP server that understands ILM localized keywords by reading the keyword registries,
offering completion, hover (native <-> canonical <-> C/C++ equivalent), and go-to for `.uhin` files. Pairs
with `vscode-ilm` and any LSP-capable editor.

## Design
- Load `registry/` + per-language keyword CSVs at startup; build bidirectional maps.
- Completion: native keyword + canonical + target-language hint.
- Hover: show `native -> canonical -> C/C++ token` (cf. HindiC++ token equivalence).
- Diagnostics: flag tokens with no registry entry.

## Roadmap
- [ ] Minimal server (Node `vscode-languageserver` or Python `pygls`).
- [ ] Registry loader. - [ ] Completion + hover. - [ ] Tests against samples in hindawiai/chintamani.

Code GPL-3.0-or-later; docs/posters CC BY 4.0. (C) 1993-2026 Abhishek Choudhary.

<!-- trademarks:begin -->
---
AyeAI®, AyeCNSe® and AyeAM® are registered trademarks of Abhishek Choudhary in India, used and claimed worldwide since
2019. The names of his products and projects are his trademarks; see [legal/TRADEMARKS.md](legal/TRADEMARKS.md). Code
licences in this repository grant copyright permissions only and no right in any mark.
© 1993–2026 Abhishek Choudhary. All rights reserved. AyeAI.
<!-- trademarks:end -->
