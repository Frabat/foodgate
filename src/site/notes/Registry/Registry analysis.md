---
{"dg-publish":true,"permalink":"/registry/registry-analysis/","tags":["registry","analysis"],"noteIcon":"","dg-note-properties":{"type":"analysis","date":"2026-12-19","tags":["registry","analysis"]}}
---

# Analisi del registro (visure camerali)

Visure storiche ottenute il 19/12/2026 dal registro delle imprese di Milano. PDF in `Sources/Visure`.

| Società | File | Proprietari (registro) | Amministratore |
|---|---|---|---|
| [[Companies/Ciccio Gamer Food S.r.l.\|Ciccio Gamer Food S.r.l.]] | <iframe src="/img/user/Sources/Visure/cicciogamerfood.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | [[Companies/Star Kitchen S.r.l.\|Star Kitchen S.r.l.]] 67% · [[Companies/Cicciogamer89 S.r.l.s.\|Cicciogamer89 S.r.l.s.]] 33% | [[People/Paolo Colapietro\|Paolo Colapietro]] |
| [[Companies/Star Kitchen S.r.l.\|Star Kitchen S.r.l.]] | <iframe src="/img/user/Sources/Visure/star_kitchen.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | [[Companies/In-Sane S.r.l.\|In-Sane S.r.l.]] 60% · [[Companies/Kuiri S.r.l.\|Kuiri S.r.l.]] 40% | [[People/Paolo Colapietro\|Paolo Colapietro]] |
| [[Companies/DND S.r.l.\|DND S.r.l.]] | <iframe src="/img/user/Sources/Visure/dnd_srl.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | [[Companies/Dose S.r.l.\|Dose S.r.l.]] 34% · [[People/Dadda\|Dadda]] 33% · [[People/Nicolas Zappella\|Nicolas Zappella]] 33% | [[People/Riccardo Dose\|Riccardo Dose]] |
| [[Companies/V.G. Food Image S.r.l.\|V.G. Food Image S.r.l.]] | <iframe src="/img/user/Sources/Visure/vg_food_image_1355088836.pdf" width="100%" height="900px" title="pdf" style="border:1px solid #ccc;"></iframe> | Vito Plescia ([[People/Vittorio Gucci\|Vittorio Gucci]]) 90% · F. L. Plescia 10% | F. L. Plescia |

## Mappa delle proprietà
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

## Riscontri che confermano le trascrizioni
- DND 34/33/33 con Zappella fin dalla fondazione (13 maggio 2025) — corrisponde a quanto detto da [[People/Charlotte Matteini\|Charlotte Matteini]] (video 18).
- Ciccio detiene una quota di minoranza (33%) della società del ristorante — coerente con la tesi centrale del video 34.

## Riscontri che contraddicono le trascrizioni
- **Video 34**: Ciccio Gamer Food *non* è nata a Roma come srls per poi trasferirsi a Milano — è stata fondata direttamente a Milano, l'8 ottobre 2024.
- **Video 34**: Star Kitchen non è stata "fondata l'8 ottobre 2024" — è l'ex **K Service S.r.l.** (2021), ribattezzata in quella data.
- **Video 34**: 66% → **67%**; "Insane 51% / qui srl 49%" → **In-Sane 60% / Kuiri 40%** (ad aprile 2026).

## Fatti nuovi non presenti in nessun video
- Il ristorante del 2022 di [[Companies/Star Kitchen S.r.l.\|Star Kitchen S.r.l.]] (Via Plinio 64, Milano) è stato **fermato dal SUAP di Milano due giorni dopo l'apertura** (1 aprile 2022).
- Martinelli ha lasciato i consigli di amministrazione di entrambe le società di Ciccio il 1° dicembre 2025.
- Ciccio Gamer Food ha acquistato un ramo d'azienda da Impasta S.r.l. (dic. 2026) e sta aprendo una nuova unità.
- DND ha aperto un take-away (Porta Volta) e **Space Patty Torino** (20 ott. 2026); ha acquistato un ramo d'azienda da TacosMex 2.0 S.R.L.
- [[Companies/V.G. Food Image S.r.l.\|V.G. Food Image S.r.l.]] è registrata principalmente come società di **marketing**; Viale Bligny è una "unità amministrativa". Ricavi 2025 €506k, utile €14k.

Vedi [[Registry/Registry requests\|Richieste al registro]] per cosa richiedere in seguito.
