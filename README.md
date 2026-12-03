# 🔔 Zvonček

Jednoduchá mobilná webová aplikácia: vyber si tón a oktávu, zatras telefónom — zaznie zvonček vo zvolenom tóne.

- 12 tónov (c, cis, d … ais, h) a 5 oktáv (3–7); frekvencia sa počíta podľa vzorca `440 · 2^((midi − 69) / 12)`.
- Zvuk sa syntetizuje cez Web Audio API (súbor doznievajúcich alikvótnych tónov zvona), bez zvukových súborov.
- Trasenie sa rozpoznáva cez udalosť `devicemotion` (akcelerometer); na iPhone sa vyžiada povolenie.
- Nastavenie citlivosti a hlasitosti; zazvoniť sa dá aj ťuknutím na zvonček.

Snímač pohybu funguje len cez HTTPS, preto je stránka zverejnená cez GitHub Pages: https://ybilka.github.io/bell/

Kód bol napísaný pomocou umelej inteligencie Claude (Anthropic).
