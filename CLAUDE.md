# Pozvánky na akce (HTML šablona)

Jednosouborová HTML pozvánka na firemní/soukromé akce. Aktuální akce: vánoční večírek 21. 12. 2026, U dvou kohoutů, 19:00, dress code casual.

## Pravidla
- Výstupní soubor se VŽDY jmenuje po akci, bez diakritiky, malými písmeny, spojovníky: `vanocni-vecirek.html`, `letni-grilovacka.html` atd.
- Každá akce = jeden samostatný soubor (žádné externí CSS/JS/fonty/obrázky, musí fungovat otevřený z disku i poslaný e-mailem).
- Všechny údaje o akci jsou jen v bloku `EVENT` na začátku `<script>`. Při nové akci se mění POUZE tento blok (a případně barvy v `:root`), ne struktura stránky.
- Prázdná pole v `EVENT` se na stránce nezobrazují; nic nevymýšlej (adresu, kontakt, konec akce), co zadavatel neuvedl.
- Texty pro hosty česky, kód a komentáře anglicky.
- Dostupnost: respektovat `prefers-reduced-motion`, čitelný kontrast, tisk bez animací.

## Vizuální styl
- Pozvánka pro firmu Škoda MUSÍ splňovat `assets.md` (primární barva, font). Jinak nesplněná = chyba.
- Pro jakoukoli jinou firmu/zadavatele se `assets.md` neuplatňuje; barvy, písma a styl jsou libovolné.

## Postup pro novou akci
1. Zkopíruj `vanocni-vecirek.html` pod název nové akce.
2. Uprav blok `EVENT` (název, datum `RRRR-MM-DD`, čas, místo, adresa, dress code, poznámka, RSVP).
3. Pro jinou tématiku uprav `emoji`, `eyebrow` a barvy `--bg1`, `--bg2`, `--accent`; sníh odstraň, pokud k akci nesedí.
4. Otevři v prohlížeči a ověř datum/den v týdnu, odkaz na mapu a stažení .ics.

## Otevřené věci (vánoční večírek)
- Chybí adresa podniku U dvou kohoutů (mapa hledá jen podle názvu).
- Chybí RSVP kontakt (tlačítko skryté).
- Chybí konec akce (v kalendáři se používá +4 h).
