---
{"dg-publish":true,"permalink":"/registry/registry-analysis/","tags":["registry","analysis"],"dg-note-properties":{"type":"analysis","date":"2026-12-19","tags":["registry","analysis"]}}
---

# Registry analysis (visure camerali)

Historical extracts obtained 19/12/2026 from the Milan business register. PDFs in `Sources/Visure`.

| Company | File | Owners (registry) | Director |
|---|---|---|---|
| [[Companies/Ciccio Gamer Food S.r.l.\|Ciccio Gamer Food S.r.l.]] | <iframe src="/img/user/Sources/Visure/cicciogamerfood.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | [[Companies/Star Kitchen S.r.l.\|Star Kitchen S.r.l.]] 67% · [[Companies/Cicciogamer89 S.r.l.s.\|Cicciogamer89 S.r.l.s.]] 33% | [[People/Paolo Colapietro\|Paolo Colapietro]] |
| [[Companies/Star Kitchen S.r.l.\|Star Kitchen S.r.l.]] | <iframe src="/img/user/Sources/Visure/star_kitchen.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | [[Companies/In-Sane S.r.l.\|In-Sane S.r.l.]] 60% · [[Companies/Kuiri S.r.l.\|Kuiri S.r.l.]] 40% | [[People/Paolo Colapietro\|Paolo Colapietro]] |
| [[Companies/DND S.r.l.\|DND S.r.l.]] | <iframe src="/img/user/Sources/Visure/dnd_srl.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | [[Companies/Dose S.r.l.\|Dose S.r.l.]] 34% · [[People/Dadda\|Dadda]] 33% · [[People/Nicolas Zappella\|Nicolas Zappella]] 33% | [[People/Riccardo Dose\|Riccardo Dose]] |
| [[Companies/V.G. Food Image S.r.l.\|V.G. Food Image S.r.l.]] | <iframe src="/img/user/Sources/Visure/vg_food_image_1355088836.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | Vito Plescia ([[People/Vittorio Gucci\|Vittorio Gucci]]) 90% · F. L. Plescia 10% | F. L. Plescia |

## Ownership map
```mermaid
graph TD
  IDNTT[IDNTT SA - Chiasso, listed] -. claimed control .-> INS[In-Sane S.r.l.]
  INS -- 60% --> SK[Star Kitchen S.r.l.]
  KU[Kuiri S.r.l.] -- 40% --> SK
  SK -- 67% --> CGF[Ciccio Gamer Food S.r.l.]
  CS[Cicciogamer89 S.r.l.s.] -- 33% --> CGF
  CGF --> R1[I Burger di CiccioGamer89 - Rome]
  DS[Dose S.r.l.] -- 34% --> DND[DND S.r.l.]
  DA[Daniel D'Addetta] -- 33% --> DND
  NZ[Nicolas Zappella] -- 33% --> DND
  NZ -- 8% claimed --> DIECI[10 S.r.l.]
  NZ -- founder --> A21[21 Agency - Dubai]
  DND --> SP[Space Patty - Milan, Turin]
  DIECI --> TUBO[Il Tubo]
  VP[Vito Plescia / Vittorio Gucci] -- 90% --> VG[V.G. Food Image S.r.l.]
  VG --> PP[Il Panino Perfetto]
  A21 -. client .-> VP
```

## Findings that confirm the transcripts
- DND 34/33/33 with Zappella since founding (13 May 2025) — matches [[People/Charlotte Matteini\|Charlotte Matteini]] (video 18).
- Ciccio holds a minority (33%) of the restaurant company — matches video 34's core thesis.

## Findings that contradict the transcripts
- **Video 34**: Ciccio Gamer Food was *not* born in Rome as an srls and moved to Milan — founded directly in Milan, 8 Oct 2024.
- **Video 34**: Star Kitchen not "founded 8 Oct 2024" — it's ex **K Service S.r.l.** (2021), renamed that day.
- **Video 34**: 66% → **67%**; "Insane 51% / qui srl 49%" → **In-Sane 60% / Kuiri 40%** (as of Apr 2026).

## New facts not in any video
- [[Companies/Star Kitchen S.r.l.\|Star Kitchen S.r.l.]]'s 2022 restaurant (Via Plinio 64, Milan) was **stopped by the Milan SUAP two days after opening** (1 Apr 2022).
- Martinelli left both Ciccio companies' boards on 1 Dec 2025.
- Ciccio Gamer Food bought a business from Impasta S.r.l. (Dec 2026) and is opening a new unit.
- DND opened a take-away (Porta Volta) and **Space Patty Turin** (20 Oct 2026); bought a business from TacosMex 2.0 S.R.L.
- [[Companies/V.G. Food Image S.r.l.\|V.G. Food Image S.r.l.]] is registered mainly as a **marketing** company; Viale Bligny is an "administrative unit". 2025 revenue €506k, profit €14k.

See [[Registry/Registry requests\|Registry requests]] for what to order next.
