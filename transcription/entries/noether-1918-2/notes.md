# Notes: noether-1918-2, Emmy Noether, "Invariante Variationsprobleme"

PDF 239–261 (printed 235–257). File: `source/entries/noether-1918-2.ptx`.

## What was done

- Pass 1: read every page image beside `./scan pagetext`; wrote `manifest.md`.
- Pass 2: wrote the whole article. The prose comes from the OCR, checked line by line against the page images. All mathematics was read from zooms (300 dpi, and 600 dpi for doubtful subscripts, bars and primes). Page comments `<!-- page N (PDF M) -->` mark where each printed page begins, and `Original` comments give equation numbers, theorem labels, § numbers and footnotes (with printed page).
- Pass 3: `./scan validate` is clean, and every reference has its target. HTML and PDF were not built (the job leaves that to the worker and the reviewer).
- No macros were added to `main.ptx`. No figures. No `left-out.yml` is needed: these pages hold no text from another entry.

## Display count, per PDF page (text displays, then numbered)

241: 3 (P-relation, (1), (2)) · 242: 5 (Div A, (3)–(6)) · 244: 1 · 245: 7 (infinitesimal transformation, (7)–(12)) · 246: 3 ((13) and two unnumbered) · 247: 4 (identity, (14)–(16)) · 248: 1 ((17)) · 249: 1 · 250: 2 · 251: 1 · 252: 3 ((18), (19), Δx_i) · 253: 2 · 254: 2 · 255: 3 · 256: 4 (incl. (20)) · 257: 1 · 259: 3 · 260: 7. That is 53 displays in the text, all `md`. Footnotes hold 4 more displays (PDF 250 fn 2; PDF 254, the continuation of the long footnote from p. 249: Klein's (30), the two-line formula, and the Δw^σ formula). PreTeXt allows no `md` in a `fn`, so these are inline `m`, each with a comment. **Reviewer:** these 4 differ from the page.

## Structural judgments (check these)

1. **Satz I and Satz II** (PDF 242–243) are printed as "I." and "II." in spaced type with no heading word. They are `theorem`s titled I and II. References to them ("Satz I", "Satz II") are `xref text="custom"`.
2. **Two unnumbered statements in spaced type in § 6** (PDF 258 "Die einer endlichen Gruppe 𝔊_σ entsprechenden Divergenzrelationen werden also dann und nur dann uneigentliche, …" and PDF 259 "Gestattet I die Verschiebungsgruppe, so werden …") are `theorem`s with no title: they are the results of § 6. In the original each runs on inside its paragraph, so the paragraph is split around it. Other spaced passages that sum up an argument ("Es werden also ϱ linear-unabhängige Verbindungen …", PDF 246; "Das sind die gesuchten Abhängigkeiten …", PDF 247; "so daß also tatsächlich die Transformationsformeln …", PDF 256; "Die ϱ ersten Integrale, die einer 𝔊_ϱ entsprechen, …", PDF 257; "𝔊 hängt also tatsächlich …", PDF 252; and similar) are `em`, not blocks.
3. **Front matter.** The dedication "(F. Klein zum fünfzigjährigen Doktorjubiläum.)" and "Vorgelegt von F. Klein in der Sitzung vom 26. Juli 1918¹)." are paragraphs at the head of the `introduction`. The byline is `<author>Emmy Noether</author>`. "in Göttingen" stays only in a comment, because the schema allows no `institution` in a chapter's `author`. **The worker may count "in Göttingen" as missing.**
4. **Footnotes attached to displays.** The mark 2) after "dy" at the end of (1) (PDF 241) and the mark 1) after "p′(x)" inside the display on PDF 260 cannot stand inside an `md`. Each footnote is placed straight after its display, with a comment.
5. **Footnotes of two paragraphs** (PDF 239 fn 2, the Kneser paragraph; PDF 255 fn 1, "Die Frage, ob …") are joined into one `fn`, with a comment at the join.
6. **Letterspaced personal names** (Klein, Hamel, Herglotz, Lorentz, Fokker, Weyl, Heun, Hilbert, Einstein, Engel, Kneser, Lie…) are set plain: the spacing is the house style for names. Other letterspaced words are `em` (or `term` where they are defined). On PDF 249 only "-problem" of "Variationsproblem" looks spaced. The whole word is `em`, as on PDF 243.
7. **Terms** (`term`): Transformationsgruppe, endliche kontinuierliche (𝔊_ϱ), unendlichen kontinuierlichen (𝔊_∞ϱ), gemischte Gruppe, Invariante, Lagrangeschen Ausdrücke, Divergenzen, Lagrangeschen Zentralgleichung, Erhaltungssätze (first use, PDF 243), Feldgleichungen (fn PDF 249), relative Invarianz (fn PDF 254), uneigentliche, eigentliche, Verschiebungsgruppe, Energierelationen, totalen Differentialform. Not terms (only `q`): „Energiesätzen", „Energiekomponenten" (things said to correspond, not defined); the later „Erhaltungssätze".
8. **References inside the entry.** § references are `xref text="custom"` to the sections. "§ 2, 2. Anmerkung" (PDF 243) points to the footnote on PDF 246 (the trivial case, the second footnote of § 2). "§ 3, erste Anmerkung" points to the footnote on PDF 249 (ψ_i = T_i). Equation references are `xref text="custom"` with the printed "(N)".
9. **References to other entries.** "die zweite Kleinsche Note" / "die zweite Note von Klein: Göttinger Nachrichten 19. Juli 1918" → `xref` to `klein-1918` (Klein, Über die Differentialgesetze für die Erhaltung von Impuls und Energie …, presented 19 July 1918, pp. 171–189). "((30) bei Klein)" (fn PDF 254) → `(30)<!-- XREF: klein-1918, (30) -->`. "erste Kleinsche Note, Göttinger Nachr. 1917" (PDF 258) is outside this book (XREF comment says so).

## Glyph readings to check

- **ν vs v** (conventions: unsettled): the exponents p^ν, ν_1 … ν_ϱ (PDF 250–251) and the index of g_{μν}, g^{μν} (PDF 243, 254 fn, 256 fn) are read as ν by the pointed foot and the context (Greek indices). Flagged as the conventions ask.
- **a vs α** (conventions: unsettled): Div B^{(λ)} = Div(Σ α · χ^{(ϰ)}) (PDF 258) is read as α: a rounded loop with no stem, unlike the a of a_i^{(λ)} on the same line. a^σ in fn 3 of PDF 244, a_1 … on PDF 248, and a(x, u, …) on PDF 250 are italic a.
- **χ vs x**: χ_i (PDF 255, the relation and its footnote) and χ^{(λ)} (PDF 258) are read as χ by the long straight stroke below the baseline.
- **ϰ**: Noether's curly kappa ("ϰ Ableitungen", (6), x_ϰ, u_ϰ, χ^{(ϰ)}) → `\varkappa`.
- **τ** in the identity on PDF 247 (∂^τ p/∂x^τ) is read as τ at 600 dpi (not σ).
- **δ̄ vs δ**: the bar is a hairline. Each δ in §§ 2–6 was zoomed where it could be. δ̄ is written wherever a bar shows. Plain δ is written in § 5's general variation δ (δI, δf, δu, δv), in (3)–(6), and where no bar shows (see (14) below). The footnote of PDF 249 (Div B^{(λ)} = ΣT_i δ̄u_i^{(λ)}) shows a faint mark taken as the bar.
- PDF 241 fn 1: the first subscript of ∂x_β∂x_γ is faint. Read as β (has a descender; differs from the γ beside it).

## What looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 240: "differen-tieerbar" (the same paragraph later prints "differen-tiierbar").
- PDF 243: no punctuation after "beider Sätze" before "es treten also …" (end of line).
- PDF 247 (14): left side "Σ ψ_i δu_i" without the bar of (12) and of the display on PDF 246; and "(−1^σ)" for (−1)^σ (as in (15), (16)).
- PDF 248 (17): "dx/dt" without subscript i and "x_i = y" without subscript on y. The same system on PDF 251 has dx_i/dt and x_i = y_i.
- PDF 248: "a_1 … a_∂": the last subscript has the shape of ∂ (a damaged or turned ϱ?); a_ϱ is meant. **Reviewer: confirm on the image.**
- PDF 249: "Relationeu" (for Relationen), "Ausdrück" (for Ausdrücke).
- PDF 251: in the simultaneous system, "u_i = v" without subscript (PDF 248 has u_i = v_i).
- PDF 252: "x = y + y(y)", where y + g(y) is meant. At 600 dpi both letters have the shape of y, unlike the looped g of g(y) on the same page.
- PDF 254: in the second line of the display "∫…∫δf(y, v, ∂v/∂x, ⋯)dy", ∂v/∂x where ∂v/∂y is meant.
- PDF 254 fn: "Tansformationen". In Klein's (30), "∂g^{μν}𝔎_{μτ}/∂w^σ", where the next formula (and Klein) have g^{μσ}. In the Δw^σ formula, two brackets open after the dot and only one closes.
- PDF 255: "𝔗 = 𝔗_q𝔗_p𝔗_q^{-1}" without the subscript r that PDF 256 gives (𝔗_r).
- PDF 257 fn: "∫…∫(Σψ_i du_i)dx" with d where the footnote's first line has δu_i.
- PDF 258: "𝔊 wird Untergruppe von 𝔊_∞ϱ" without the subscript σ.
- PDF 260: "∂f/∂u_i″" in the coefficient of p″(x), though f is assumed to hold only first derivatives (∂f/∂u_i′ is probably meant); "(n_1′ − u_2′)" for (u_1′ − u_2′); "Ableitungeu"; "charakterisches" (for charakteristisches).

## Faint or broken marks, kept at their sensible reading (those that touch the mathematics, or a word the OCR misread, have a comment in the file)

PDF 240 fn: "Dadurch" with a broken D (OCR "Badurch"). PDF 239: "Verbindung" with a damaged u. PDF 243: "gegenüber" with a broken n. PDF 244: "über" with a broken e. PDF 247 (16): the superscript of c_i is broken; read as (λ). PDF 254: the comma after ∂v/∂x is broken. PDF 257: the opening bracket of B^{(λ)} is unclear; a speck over the a of "lineare". PDF 258: a speck after "Divergenzrelationen" (no footnote on that page). PDF 259: a speck over "nur". PDF 260: the final t of "besitzt" is broken.

## Unreadable

- PDF 249: the exponent of u in f* = ½{u′² − d/dx(u²/x)} is a black blot. 2 is supplied, because the mathematics requires it (f* = ½(u′ − u/x)², invariant under Δu = xε), and the `UNREADABLE` comment is kept.

## Typographic differences

- The low product dot ("f . Δx" in (10), (11), (12), footnote PDF 246, (17)-page text, PDF 252, 260; "ψ . x", "x . ε" on PDF 249; "u″ . u′" on PDF 250) is written `\cdot`.
- On PDF 253 the dots between ∂g/∂y and ∂^σg/∂y^σ are set unevenly, rising like a diagonal. They are written `\cdots`.
- In (6), the row of vertical dots is a row of `\vdots` separated by `\qquad`.
- Low dots and centred dots are kept as printed (`\ldots` / `\cdots`) where they could be told apart.

## Conventions to add

- Letterspaced personal names are set plain (see judgment 6).
- Noether's curly kappa ϰ → `\varkappa`; loop phi → `\varphi`.
- Noether's 𝔗 (similarity transformations, PDF 255–256) → `\mathfrak{T}`; Klein's 𝔎 as quoted in her footnote (PDF 254) → `\mathfrak{K}`.
- The low dot used as a product sign → `\cdot`.
- A display inside a footnote → inline `m` with a comment (the schema allows no `md` in `fn`).

## Renumbered divisions

None renumbered beyond the usual: § 1–§ 6 print as sections 1–6.
