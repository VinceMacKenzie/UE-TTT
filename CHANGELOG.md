# Változások

Mi változott a TTT egyes változataiban. A kiadott változatok a [Releases](https://github.com/VinceMacKenzie/UE-TTT/releases) oldalon tölthetők le.

## [0.7.1](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.7.1) – 2027-01-01

### Lobbyk
- Ha a hostot kiszavazzák, a küldetések száma nem változik
- Ha a régi host játéka a váltáskor leáll, a játékosok maguktól visszakapcsolódnak
- A kiszavazás ablaka új feliratot kapott

### Adminoknak
- /fly közben a nézés iránya nem változtat a magasságon, csak a fel és le gombok

## [0.7](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.7) – 2027-01-01

### Város
- A kutyák és a macskák simogathatók, de 15% eséllyel harapnak vagy karmolnak. Van, amelyik inkább elmegy előled

### Küldetések
- Rövid és hosszú küldetések, a számukat a host állítja be
- A Banditáknak is vannak rövid és hosszú szabotázsaik
- Az Official szobákban 2 rövid és 1 hosszú küldetés jár

### Lobbyk
- /votekick: szavazás egy játékos kirúgására. Ha a célponton kívül mindenki igennel szavaz, 5 percig nem jöhet vissza
- A host is kiszavazható, a lobbyt ilyenkor a szavazás indítója kapja meg a kör végén
- A kirúgás és a kitiltás azt is kiteszi, akinek a játéka nem lép ki magától

### Adminoknak
- Három sorozatlövő fegyver: Thompson, MP 18 és Lewis, a /fegyver paranccsal
- /fly: repülés a 2-es admin szinttől

### Javítások
- A lövések hangja a távolsággal halkul, kb. 200 méternél elnémul
- Pontosabb célzás a lasszóval és a dobható tárgyakkal
- A füstbomba nem gurul el messzire

## [0.6](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.6) – 2026-12-30

### Küldetések
- 14 kis küldetés a városban: csirkefogás, bálaszállítás, itatás, körözési plakát, harangozás, elszabadult ló, postazsák, lámpagyújtás, tűzoltás, patkolás, tojásgyűjtés, aranymosás, kóbor kutya és whiskeykör
- Nem kötelezőek, a teljesítésükért pénzt kapsz a lobbiban és a fiókodba is
- A feladataid listája a bal oldalon van, a jelölők mutatják az irányt és a távolságot
- A Banditák szabotázst kapnak küldetésnek, a listájukat csak ők látják

### Város
- A szénabálák meggyújthatók, a tüzet el lehet oltani
- Bálát lóháton is vihetsz
- A lovak megijednek a lövésektől
- A tyúkok lelőhetők

### Hangok
- Új hangok a küldetésekhez
- Új patahang a földúton

## [0.5.1](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.5.1) – 2026-12-29

### Vásárlás a /skin menüben
- A fiókodban lévő pénzből megveheted a 32 különleges karaktert, a ruhákat, hajakat, hajszíneket, szakállakat és kalapokat
- 10 ölés effekt, mindegyiket videón nézheted meg vásárlás előtt
- 15 győzelmi animáció, a kör végén játszódik le, ha nyertél
- Az effektet és a győzelmi animációt vásárlás után a Szóközzel veszed fel

### Mozdulatok
- 20 mozdulat egy keréken: tartsd nyomva az egérgörgőt, válassz, és engedd el
- A kerék helyeit az F billentyűvel szerkesztheted
- 47 új mozdulat, amikor egy helyben állsz, külön minden fegyverhez

### Hangok
- 20 új hang az effektekhez, a győzelmi animációkhoz és a mozdulatokhoz
- A különleges karaktereknek saját hangja van, és a ruhájuk is másképp szól

## [0.5](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.5) – 2026-12-28

### Hangok
- Lépések, lövések, ruhák, állatok, szél és a város hangjai
- A hangerő a beállításokban állítható, alapból 50%

### Fegyverek
- Winchester ismétlőpuska, töltőkeret a forgózáras puskához
- Lőporfüst minden lövésnél
- Újrahangolt sebzések mind a tíz fegyvernél

### Játékmenet
- A karma a fiókodban marad, a lobbikhoz minimum karma állítható
- A kör és a felkészülés hossza lobbinként állítható
- Kész gomb a kör végén: ha mindenki kész, hamarabb kezdődik a következő kör
- /startround parancs a hosztnak, a moderátoroknak és az adminoknak
- A bolt pénze lobbinként nulláról indul, a körökért járó pénz a fiókodba is bekerül
- Olcsóbb tárgyak a boltban

### Kinézet
- 32 új, különleges karakter a /skin menüben. Egyelőre csak nézni lehet őket, megvenni később

### Képernyők
- Célkereszt-készítő, a kész célkereszt kóddal megosztható
- A chatben a Tab kiegészíti a játékosok nevét
- Az Official szobák elrejthetők a lobbik listájában

### Látvány
- Tócsák a főkereszteződés mind a négy ágán
- Szebb lámpafény, szálló por

## [0.4](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.4) – 2026-12-28

### Játékmenet
- Körök titkos szerepekkel: Bandita, Civil és Seriff
- A halál addig titok, amíg valaki meg nem vizsgálja a holttestet
- A kiesett játékosok a kör végéig a többieket nézhetik
- Karma és körnapló

### Bolt
- A Bandita és a Seriff a kör közben a B gombbal vásárolhat
- Banditáknak például dinamit, kés és füstbomba, Seriffeknek nagyító, lasszó és gyógyító whisky
- A körökért járó pénz a fiókodba kerül, vendégként csak a játék végéig marad meg

### Képernyők
- Eredménytábla a Tab gombon
- Összesítő a kör végén: ki volt kicsoda, mi történt, és mennyi pénzt kaptál
- Játék közben az Esc is megnyitja a menüt

### Látvány
- Átalakított város: részletesebb anyagok, kopás és por, tócsák, poros levegő, lámpafény, fű a járda szélén
- Az új effektek a Grafikai beállítások második oldalán külön állíthatók
- Körönként váltó napszak, mindenkinél ugyanaz

### Egyéb
- A /bolt parancs új neve /fegyver, és csak adminok használhatják

## [0.3](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.3) – 2026-12-26
- Új Grafikai beállítások oldal a menüben
- Alacsony, Közepes, Magas és Ultra szint, gyengébb gépre is
- Élsimítás, felbontás, FPS-korlát, látómező, FPS-kijelző
- Első indításkor a játék felméri a gépet, és szintet választ
- Javítva: ranggal a weboldalról sem kell jelszó a lobbyhoz

## [0.2.2](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.2.2) – 2026-12-26
- Három állandó szoba: Official #1, #2 és #3
- 8 férőhely, jelszó nélkül, bármikor beléphetsz
- Az első belépőnél indul a játék, a többiek hozzá lépnek be
- Ha ő kilép, egy másik játékos veszi át a szobát
- Javítva: összeomlás, ha valaki csatlakozás közben lépett ki

## [0.2.1](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.2.1) – 2026-12-26
- Belépés a lobbyba a weboldalról, egyetlen kattintással
- Ha már fut a játék, a futó játék lép be a lobbyba
- Jelszavas lobbynál csak a jelszót kell beírni

## [0.2](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.2) – 2026-12-26
- 24 új karakter: a /skin menüben már 35 közül választhatsz
- Választható haj, szakáll, hajszín, ruhaszín, levehető kalap
- Gyorsabb letöltés: az indító már a GitHubról tölt
- Fiókok: regisztrálhatsz, de vendégként is játszhatsz
- A kinézeted a fiókoddal együtt megmarad
- Ölésszámláló
- Rangok és parancsok az adminoknak

## [0.1.1](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.1.1) – 2026-12-26
- Lovaglás: 18 ló vár a városban, mindig máshol
- Oldd el a lovat, ülj fel, ügess vagy vágtázz
- Nyeregből is lehet célozni és lőni
- Rejtekhelyek: 60 szénakazal és bála, 26 hordó
- A hordókat szét lehet lőni, és kiderül, ki van bennük
- Lobby létrehozása után a házigazda rögtön játékban van
- Érthetőbb üzenet a lobbyknál
- Új ikonok
- Új indító: hírek és képbeállítások egy ablakban
- Az indító megjegyzi, hová telepítetted a játékot

## [0.1](https://github.com/VinceMacKenzie/UE-TTT/releases/tag/v0.1) – 2026-12-25
- Az első változat: vadnyugati város és lobbyk
- 10 vadnyugati fegyver, mindegyikhez többféle kinézet
- Választható városlakók: bandita, farmer, orvos és mások
