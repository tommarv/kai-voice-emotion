<p align="right"><a href="README.en.md">English</a></p>

<p align="center"><a href="https://hlas.marv.sk/"><img src="img/uvod.svg" width="100%" alt="Tento hlas nie je človek. KAI Voice Emotion 1.2.0. Špirála je odtlačok skutočnej vety, ktorú povedal model."></a></p>

<h3 align="center"><a href="https://hlas.marv.sk/">▶ Klikni do odtlačku a vypočuj si ho</a></h3>

<p align="center">Slovenský hlas od nuly: vlastný kód, vlastné váhy, jeden MacBook a šestnásť hodín.<br><i>A Slovak text-to-speech voice built from scratch on one laptop.</i></p>

<br>

<a href="https://youtube.com/shorts/nbOGpn3OtKk"><img src="img/film.gif" align="right" width="270" alt="Ukážka z filmu Tento hlas nie je človek"></a>

## Bručal. Šumel. Iskril.

Potreboval som nahovoriť komerčné videá. Dabovať to sám je zdĺhavé a pracné, a nič vhodné som nenašiel.

Tak vznikol vlastný hlas. Najprv v ňom bolo bručanie, potom šum. Preskakoval z tónu na tón a nakoniec znel ako iskry pri zváraní.

Dnes hovorí normálne, od verzie **1.1.0** aj zrozumiteľnejšie a od **1.2.0** zvláda aj väčšinu slov, na ktorých sa vo filmoch potkýnal. Celý príbeh má 33 sekúnd a rozpráva ho **sám model**, ešte vo verzii 1.0.0.

**[Pozrieť film na YouTube](https://youtube.com/shorts/nbOGpn3OtKk)**

### Čo si môžeš vyskúšať

- **Napísať vlastnú vetu** a vidieť, ako ju model číta
- **Kliknúť na hlásku** a počúvať od nej
- **Namiešať si hlas** z tónu a dychu
- **Pustiť päť verzií** tej istej vety po sebe
- **Hádať so strojom**, čo hlas hovoril predtým a čo hovorí teraz

Všetko je na [jednej stránke](https://hlas.marv.sk/), nič sa neinštaluje.

<br clear="all">

## Napíšeš jedno, povieš druhé

<img src="img/hlasky.svg" width="100%" alt="Napíšeš deti a povieš ďeťi. Z hlások vznikne tón hlasiviek a dych.">

Oranžové hlásky majú tón hlasiviek, modré sú čistý dych. Model určí, ako dlho a ako vysoko má každá znieť, a až potom z nich vyrobí zvuk.

## Rovnaká veta, päť pokusov

<img src="img/vyvoj.svg" width="100%" alt="Odtlačky rovnakej vety vo verziách V4, V7, 1.0.0, 1.1.0 a 1.2.0.">

Každá špirála je skutočný zvuk danej verzie. Čím dlhšia čiarka, tým silnejší hlas v tej chvíli.

## Slová, ktoré mu nešli

Diera, písmená, OpenAI. Vo vetách, z ktorých sa učil, väčšina takých slov nebola ani raz, a vo filmoch to bolo počuť. Pre verziu 1.2.0 preto pribudlo 30 krátkych viet: z dvadsiatich sa učil, na desiatich sa skúšal. Prepisovač reči v nich spoznal dôležité slovo **8-krát z 10**, predtým 3-krát. „Uplietol“ stále nevie.

## Kde je teraz

| | |
|---|---|
| **Slovenčina** | verzia 1.2.0, naučená z vyčistených nahrávok |
| **Angličtina** | verzia 0.3, samostatný model, naučený zo 101 viet, [vypočuť](https://hlas.marv.sk/en/) |
| **Hlas** | jeden mužský hlas |
| **Zvuk** | 24 kHz |
| **Veľkosť** | asi 13 miliónov parametrov |
| **Vie** | bežné vety, otázky, tempo, melódiu a bežné cudzie slová (notebook, video, YouTube) |
| **Ešte nevie** | emócie, číslice |

**Emócie pripravujeme.** Najprv sa musel naučiť hovoriť normálne, a to dá zabrať aj ľuďom.

## Chceš tento hlas?

Model ani zdrojový kód učenia tu nie sú, toto je ukážka. Ak hľadáš slovenský hlas do videa alebo výrobku, ozvi sa cez **[www.marv.sk](https://www.marv.sk)**.

---

<sub>© 2026 Marv Technologies s. r. o., všetky práva vyhradené, [licencia](LICENSE.md). Ukážky vyrobila umelá inteligencia, [jedna je aj ako MP3](samples/ukazka.mp3). Nesmú sa použiť na učenie iného hlasu ani na vydávanie sa za skutočnú osobu. Základ slovenčiny: voľná sada [Lili](https://github.com/OHF-Voice/voice-datasets) (CC0, Open Home Foundation / Nabu Casa).</sub>
