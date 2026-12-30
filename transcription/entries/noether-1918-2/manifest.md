# Manifest: noether-1918-2, Emmy Noether, "Invariante Variationsprobleme"

Printed pages 235–257, PDF pages 239–261. The article begins at the head of PDF 239 and ends on PDF 261, which holds nothing else; the next entry (tammann-1918-4) begins on PDF 262. Nothing on these pages belongs to another entry, so there is no `left-out.yml`. Running heads, page numbers and the signature lines at the foot of PDF 239 and 255 ("Kgl. Ges. d. Wiss. Nachrichten. Math.-phys. Klasse. 1918. Heft 2." with 17 and 18) are left out.

## 1. Front matter

- Title: "Invariante Variationsprobleme." (PDF 239); stored without the final period.
- Under the title: "(F. Klein zum fünfzigjährigen Doktorjubiläum.)", kept as the first paragraph of the introduction.
- Byline: "Von Emmy Noether in Göttingen." → `<author>Emmy Noether</author>`; "in Göttingen" kept in a comment (a chapter's `author` holds text only).
- "Vorgelegt von F. Klein in der Sitzung vom 26. Juli 1918¹)." kept as a paragraph, with its footnote.
- No abstract, keywords or date beyond that.

## 2. Divisions

| printed | element | xml:id |
|---|---|---|
| (text before § 1) | `introduction` | — |
| § 1. Vorbemerkungen und Formulierung der Sätze | `section` | noether-1918-2-section-vorbemerkungen |
| § 2. Divergenzrelationen und Abhängigkeiten | `section` | noether-1918-2-section-divergenzrelationen |
| § 3. Umkehrung im Fall der endlichen Gruppe | `section` | noether-1918-2-section-umkehrung-endlich |
| § 4. Umkehrung im Fall der unendlichen Gruppe | `section` | noether-1918-2-section-umkehrung-unendlich |
| § 5. Invarianz der einzelnen Bestandteile der Relationen | `section` | noether-1918-2-section-invarianz-bestandteile |
| § 6. Eine Hilbertsche Behauptung | `section` | noether-1918-2-section-hilbert |

## 3. Numbered items

Equations (1)–(20), one run through the article, numbered at the left. Each is `number="yes"`, id `noether-1918-2-eq-N`.

| label | PDF | lines |
|---|---|---|
| (1) | 241 | 2 (number on first) |
| (2) | 241 | 1 |
| (3)–(5) | 242 | 1 each |
| (6) | 242 | 5 (number on first) |
| (7), (8) | 245 | 2 each |
| (9)–(12) | 245 | 1 each |
| (13) | 246 | 1 |
| (14) | 247 | 2 |
| (15), (16) | 247 | 1 each |
| (17) | 248 | 1 |
| (18), (19) | 252 | 1 each |
| (20) | 256 | 2 (number set between the lines; put on the first) |

Theorem-like blocks:

| printed | PDF | element | xml:id |
|---|---|---|---|
| "I. Ist das Integral I invariant …" (spaced type) | 242–243 | `theorem`, title I | noether-1918-2-theorem-I |
| "II. Ist das Integral I invariant …" (spaced type) | 243 | `theorem`, title II | noether-1918-2-theorem-II |
| "Die einer endlichen Gruppe 𝔊_σ entsprechenden Divergenzrelationen …" (spaced, unnumbered) | 258 | `theorem` | noether-1918-2-theorem-uneigentlich |
| "Gestattet I die Verschiebungsgruppe, …" (spaced, unnumbered) | 259 | `theorem` | noether-1918-2-theorem-energierelationen |

Footnotes: numbered 1), 2), … afresh on each page (28 in all). Two have ids because the text refers to them: noether-1918-2-fn-trivial (PDF 246, "§ 2, 2. Anmerkung") and noether-1918-2-fn-feldgleichungen (PDF 249, "§ 3, erste Anmerkung").

Unnumbered displays: 33 in the text (53 displays in all with the 20 numbered ones) (counted per page in notes.md), plus 4 in footnotes (PDF 250, 254), which are set inline.

## 4. Numbering scheme

Journal mode (`porism.numbering="article"`): equations auto-numbered (1)–(20) in the order printed. Sections print 1–6 for § 1–§ 6. Footnote numbers run through the article in the build (the original restarts them on each page).

## 5. Macros and notation

No macros added. Forms used throughout:

- 𝔊 → `\mathfrak{G}` (`\mathfrak{G}_{\varrho}`, `\mathfrak{G}_{\infty\varrho}`, `\mathfrak{G}_{\sigma}`); 𝔗 → `\mathfrak{T}`; Klein's 𝔎 → `\mathfrak{K}`.
- Div → `\operatorname{Div}` (conventions).
- δ → `\delta`; δ̄ → `\bar{\delta}`; ∂ → `\partial`; Δ → `\Delta` (conventions).
- ϱ → `\varrho`; ε → `\varepsilon`; ϰ (the curly kappa, "ϰ Ableitungen", x_ϰ) → `\varkappa`; φ (loop form) → `\varphi`; ψ, χ, λ, μ, ν, σ, τ, ξ, η, ω, Γ, Φ as such.
- lg → `\lg`; const → `\text{const}`.
- Product dot printed low ("f . Δx", "ψ . x") → `\cdot`.

## 6. Bibliography

None: citations are in footnotes, with journal titles in `pubtitle` (Math. Ann., Zeitschrift f. Math. u. Phys., Ann. d. Phys., Verslag d. Amsterdamer Akad., Göttinger Nachrichten, Math. Zeitschrift, Ber. d. K. Sächs. Ges. der Wissensch., Gött. Nachr., Göttinger Nachr., Jhrber. d. d. Math. Vereinig., phys. Zeitschrift) and the two article titles printed in full (Lie's Grundlagen; Klein's Über die geometrischen Grundlagen der Lorentzgruppe) in `articletitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\varkappa` (AMS; MathJax has it), `\mathfrak`, `\binom`, `\lg`, the `matrix` inside `\left( … \right)` in (17) and on PDF 251.

## 9. Unreadable

- PDF 249: the exponent of u in f* = ½{u′² − d/dx(u²/x)} is a blot; 2 supplied (UNREADABLE comment).

## 10. Looks wrong in the original (kept as printed)

See notes.md, "What looks wrong in the original".

## 11. Judgments

See notes.md.
