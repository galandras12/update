# And Security - változásnapló

## 1.10.2 - 2026-12-15
Hibajavítás: riasztó e-mailek külső SMTP-bővítménnyel.
- **Javítva:** a tűzfal néhány riasztása (pl. "Tömeges támadás érzékelve") a legkorábbi betöltési pillanatban keletkezett, mielőtt egy külső SMTP-bővítmény bekötötte volna a saját feladó-címét - rossz feladóval ment ki, vagy meg sem érkezett.
- A túl korán keletkező riasztások most sorba kerülnek, és csak a WordPress teljes betöltése után mennek ki.

## 1.10.1 - 2026-12-10
Hibajavítás: a kötelező e-mail kétfaktoros hitelesítés tényleges kikényszerítése.
- **Javítva:** a szerepkörön "kötelezővé" tett e-mail 2FA eddig csak az új bejelentkezéseknél érvényesült. Egy már bejelentkezett, a beállítás előtt létrejött munkamenet soha nem kapta meg a kötelező kódot.
- A javítás a meglévő munkamenetet - jelszó nélkül - a rendes belépési 2FA-folyamatra irányítja, amíg az e-mail kódot nem igazolja.

## 1.10.0 - 2026-11-24
Új Jelentés menüpont, grafikonokkal.
- **Jelentés:** blokkolt kérés, naplózott esemény, egyedi támadó IP, aktív és inaktív tiltás, sikertelen próbálkozás, robot-, csapdamező-, captcha- és zárolt IP találat, sikeres belépés, tűzfal aktivitás és anomális pontszámú kérések - az utolsó 24 órára, 7, 30, 365 napra és összesítve.
- **Grafikonok és részletek:** idősor, megoszlások, napszak, leggyakoribb támadó címek, országok, szabályok, útvonalak, böngészők és a legutóbbi blokkolt támadások; napi adatok CSV-ben.
- **Takarékos:** a hosszú távú összesítés naponta egy apró sor (kb. 0,1 MB/év); optimalizált adatbázis módban nem foglal extra helyet, és kikapcsolható.

## 1.9.2 - 2026-11-23
Szezonális megjelenés: gyorsjavítás és csiszolás.
- **Látványos évszám:** szilveszterkor és újévkor csak az évszám jelenik meg, arany, fémes számjegyekkel és csillogással; január 1-jén látványosabb csillagszóró.
- **Szélesebb zászló** augusztus 20-án és október 23-án; a lyukas zászló közepe kivágott.
- **Szebb mécses** október 31-én és november 1-jén: a hagyományos temetői mécses formája, benne lobogó lánggal.
- **Ajándékdobozok** december 25-től a karácsonyfa alatt (a koszorú eltűnik); december 27-én az ajándékok is eltűnnek.

## 1.9.1 - 2026-11-23
Névjegy oldal, szimmetrikus hópelyhek, működő szezonális teszt.
- **Új Névjegy** (Beállítások › Névjegy): a teljes frissítési napló érthetően, főverziók szerint; a fontos biztonsági javítások listája; licencek és források; a készítő GitHub profilja és a Claude Code AI programozó segéd feltüntetése.
- **Szimmetrikus hó:** a pixel alakú hópelyhek mostantól csak minden oldalán szimmetrikus alakúak.
- **Működő teszt:** a szezonális megjelenés tesztje ki- és bekapcsolható, és a kiválasztott ünnepet az And Security fejlécében és a webhelyen is megmutatja (csak neked, legfeljebb 2 óráig).

## 1.9.0 - 2026-11-23
Megújult Hitelesítő+ felület, vezérlőpult-statisztika és szezonális megjelenés.
- **Hitelesítő+ modern felülettel:** a belépési kihívás és a beállító oldal az And Security stílusában, színes ikonokkal, világos és sötét módban; a működés és az adatok változatlanok.
- **Statisztika a WordPress vezérlőpulton:** blokkolt kérések, támadó IP-k és országok, leggyakoribb támadástípusok, 7 napos diagram, kétfaktoros lefedettség és biztonsági pontszám egy dobozban (kapcsolható).
- **Szezonális megjelenés** (alapból kikapcsolva): decemberi hóesés az admin felületen és - kérésre - a látogatói oldalon; ünnepi díszek a logó körül (advent, Mikulás, karácsonyfa, szilveszter, újév, húsvét, magyar ünnepek, mécses); főoldal / minden oldal hatókör.
- **Előnézet:** a Beállítások › Általános oldalon legördülő listából megnézhető bármelyik ünnep kinézete.

## 1.8.6 - 2026-11-23
Javítás: a változásnapló szövegének pontosítása.
- **Pontosabb leírás:** az 1.8.5-ös bejegyzés mostantól a helyes forráscímet nevezi meg (`galandras12/update` › `main` › `and-security/`).

## 1.8.5 - 2026-11-23
Az update tároló több bővítményt is kiszolgálhat: az And Security adatai külön almappában és kifejezett azonosítóval érkeznek.
- **Saját almappa:** az And Security adatai a `galandras12/update` tároló `main` ágán, az `and-security/` almappában találhatók.
- **Bővítmény-azonosító:** a `version.json` `"plugin": "and-security"` mezője kötelező; más bővítmény fájlját a verzió-ellenőrző elutasítja.

## 1.8.4 - 2026-11-23
A letöltés gomb csak akkor jelenik meg, ha az új verzióhoz van letöltési hivatkozás.
- **Letöltés csak hivatkozással:** a "Letöltés" gomb és a telepítési útmutató csak akkor látszik, ha a `version.json` tartalmaz `download_url` mezőt.

## 1.8.3 - 2026-11-23
Verzió-ellenőrző és újdonságok a fejlécben.
- **Új verzió jelzése:** a bővítmény naponta kétszer megnézi ezt a tárolót, és a fejlécben a verziószám mellett jelzi, ha újabb kiadás van.
- **Újdonságok:** a verziószámra kattintva lenyílik egy panel az új verzió változásnaplójával és a letöltési hivatkozással.
- **Biztonságos:** csak olvas, nem telepít és nem küld webhelyadatot; a letöltést te indítod.
- **E-mail értesítés** verziónként egyszer (kikapcsolható), és az "Ellenőrzés most" gomb.

## 1.8.2 - 2026-11-23
Modern, látványos kinézet minden kiküldött levélnek.
- **Egységes levélsablon:** súlyosság-jelvény és szín, adatkártya, gomb, sötét mód, mobilbarát elrendezés.
- **Kétfaktoros kód** nagy, külön dobozokban; levélminták a Beállítások › Értesítések oldalon.

## 1.8.1 - 2026-11-20
Biztonsági audit és javítás - **azonnali frissítés ajánlott**.
- **2FA-megkerülés javítva:** a jelszavas belépéskor kiadott munkamenet a második lépés előtt megsemmisül.
- **WAF-megkerülések javítva** (`?action=mesterjelszo_verify`, hamis `h2f_pending_token` süti); IP-hamisítás helyi proxy mögött.
- **TOTP-kulcsok titkosítása** az adatbázisban, TOTP-visszajátszás és párhuzamos találgatás elleni védelem.
- **Fájlfeltöltés és kártevő-keresés** megerősítve, 20+ új WAF-szabály.

## 1.8.0 - 2026-11-20
Beépült a Hitelesítő+ (kétfaktoros hitelesítés).
- **Automatikus átállás** a különálló Hitelesítő+ bővítményről: a kulcsok, mentési kódok és passkey-ek változatlanul működnek.
- **Passkey, hitelesítő alkalmazás, e-mail kód és mentési kódok**, szerepkör alapú kötelezővé tétellel.
