# Matches – Zápalkové hlavolamy

Záverečné zadanie z predmetu WEBTE1, ZS 2026/2027

- Člen tímu A – []
- Člen tímu B – []
- Odkaz na školský server – []

V hre je 15 úloh. Päť rovníc je zapísaných arabskými číslicami, päť rímskymi a v ďalších piatich úlohách sa skladajú obrazce. Zápalku presunieš potiahnutím a otočíš kliknutím alebo ťuknutím. Keď je úloha vyriešená, zápalky na ploche postupne sprava doľava zhoria a ostanú z nich zuhoľnatené zvyšky. Už vyriešená úloha sa po návrate ukáže rovno so zhorenými zápalkami. Kategóriu úloh vyberieš pod hracou plochou. Hra je ladená ako nočný tábor: zápalky ležia na tmavej doske, v pozadí je osvetlený stan pri jazere pod hviezdnou oblohou a vo vzduchu poletujú žeravé iskry. Položenie zápalky a jej zapálenie sprevádza zvuk, ktorý sa dá vypnúť tlačidlom vľavo hore. Napríklad v rovnici 8 − 3 = 3 môžeš presunúť strednú zápalku z osmičky na mínus a otočiť ju zvislo. Dostaneš 0 + 3 = 3. Hra uzná aj ďalšie dve riešenia tejto úlohy.

## Rozdelenie práce

| Člen tímu | Časť projektu | Body podľa zadania |
| --- | --- | ---: |
| A | Responzívna hracia plocha, presúvanie, otáčanie a prekríženie zápaliek | 10 |
| A | Nahrávanie, prehrávanie a stiahnutie videa | 10 |
| A | Grafické spracovanie, názov, favicon a kontrola funkčnosti celej hry vrátane počtu úloh | 10 |
| B | Návrh JSON, úlohy, nápovedy a riešenia | 6 |
| B | PWA, manifest a ukladanie súborov na použitie bez siete | 8 |
| B | Výber a poradie úloh, pokračovanie v hre, vyhodnotenie, obnovenie zadania, návod a tlač | 10 |
| B | Naklonenie telefónu a dvojité zatrasenie | 6 |

Každá úloha v `tasks.json` má jedinečné `id`, kategóriu `category`, počiatočné rozloženie `start`, pole možných riešení `solutions` a nápovedu `hint`. Pri obrazcoch je uvedený aj názov úlohy a každá zápalka má súradnice stredu a uhol v stupňoch. Vzdialenosti sa merajú v dĺžkach jednej zápalky. Hra načítava `tasks.json` pri každom spustení. Novú úlohu stačí dopísať do súboru na serveri, netreba nič zostavovať. Zaradí sa na koniec rozohraného kola a už odohrané úlohy sa preto neopakujú skôr. Rovnakú zmenu urob aj v `source/public/tasks.json`, aby ju ďalšia zostava neprepísala.

## Obrázky

Fotografia zápalky `match.png` – zdroj a licencia: [DOPLNIŤ]. Fotografia je orezaná a otočená hlavičkou doprava. Zhorenú zápalku hra kreslí z tej istej fotografie tak, že ju stmaví.

Nočná fotografia stanu pri jazere `camp.jpg` v pozadí stránky – zdroj a licencia: [DOPLNIŤ]. Je zmenšená, hra ju ešte stmaví.

Fotografia tmavej dosky `board.jpg` pod zápalkami – Pexels, autor ResourceBoy (https://www.pexels.com/photo/18541767/), licencia Pexels. Je zmenšená. Rovnaká doska je aj vo videu.

Fotografia starej drevenej dosky `table.jpg` na tlačidlách – CC0, autor season321, WordPress Photo Directory (https://wordpress.org/photos/photo/43967fbad8/). Je orezaná a stmavená. Hra ju používa na tlačidlách.

Animácie sa vypnú, ak má zariadenie zapnuté obmedzenie pohybu (prefers-reduced-motion).

## Telefón a video

Na Androide snímače zvyčajne fungujú hneď po otvorení hry. Na iPhone sa hra pri prvom ťuknutí opýta na prístup k pohybu. Ak snímače nereagujú, treba v časti **Návod** zvoliť **Zapnúť snímače** a povoliť prístup. Na telefóne používaj HTTPS. Naklonenie doľava a krátke podržanie zobrazí riešenie a dve krátke zatrasenia obnovia zadanie. Počas trasenia sa riešenie neotvorí, hoci sa telefón pritom nakláňa. Ak zariadenie nepodporuje snímače alebo prístup nepovolíš, zostanú dostupné tlačidlá **Riešenie** a **Odznova**.

Video zachytáva iba hraciu plochu bez zvuku. Po zastavení nahrávania sa dá prehrať a stiahnuť. Formát závisí od prehliadača. Video je dostupné, kým nezavrieš okno s nahrávkou.
