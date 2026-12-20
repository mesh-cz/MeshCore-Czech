# Změny — MeshCore Czech

[EN — English version below](#english)

Přehled komunitních úprav vůči původnímu
[MeshCore](https://github.com/meshcore-dev/MeshCore).
Soubory vydání: [Releases](https://github.com/mesh-cz/MeshCore-Czech/releases).
Použití: [README](README.md) a [CLI manuál](CLI-manual.md).

## `v1.19.0.04` — stabilní vydání

Vydání pro repeatery, navazuje na v1.19.0.03.

### Aktualizace firmwaru rádiem (LDFU, jen nRF52)

- **Vlastní token:** `start ldfu ota [MHz] [token]` přijme token, který si
  správce zvolí předem: 16 hex znaků, ne samé nuly; frekvence i token jsou
  nepovinné a v libovolném pořadí. Když se odpověď repeateru cestou ztratí,
  token už správce má. Bez tokenu repeater vytvoří vlastní jako dosud.
  - Chybný token: `ERR: bad token (16 hex digits, not all zero)`, repeater
    se nerestartuje.
  - Celý příkaz s náhodným tokenem připraví stránka
    [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu) i stránka LDFU
    updateru 1.1.0; token pak samy vyplní u repeateru.
  - Pro každou aktualizaci použijte nový token.
- **LDFU 1.1.0** (bootloader a updater, vydané zvlášť): token se nevysílá,
  obraz se kontroluje SHA-256. **Nejdřív aktualizujte updater na 1.1.0, potom
  bootloadery** – starší updater repeatery s bootloaderem 1.1.0 nevidí.
  Viz [LDFU](https://github.com/mesh-cz/LDFU).

### CzHealth

- **Zdroj napětí (pokročilé):** `cz.health voltage auto|adc|ina` pro zvláštní
  zapojení. `auto` (výchozí) jako dosud: BMS, INA, ADC desky. `adc`: vždy ADC
  desky, i s připojenou INA (např. INA na solárním panelu); proud z INA se
  posílá dál. `ina`: napětí z INA, ADC desky jen jako záloha. `adc` a `ina`
  platí i při typu baterie s BMS. Změna vymaže nasbírané vzorky, ostatní
  nastavení CzHealth zůstanou.

## `v1.19.0.03` — stabilní vydání

Vydání pro repeatery, navazuje na v1.19.0.02.

### Opravy

- **Přihlášení na repeater projde vždy.** Se zapnutým CzGuard se majitelé
  nemohli přihlásit na vlastní repeater.
  - Ostatní repeatery přihlašovací požadavky už nikdy neomezují, flood ani
    direct. Limit přeposílání flood přihlášení (víc než 30 za hodinu na
    jeden repeater → 12 h nepřeposílat) je zrušený i s příkazem
    `cz.guard login flood`; uložené limity starších verzí se při startu
    zahodí.
  - Ochrana přihlášení (`cz.guard login`) jen hlídá: správné heslo přihlásí
    vždy, i po mnoha špatných. Špatná hesla se počítají jen u klíčů, které
    nejsou v ACL; prázdné heslo (kontrola ACL) se nepočítá nikdy. Označené
    klíče jsou dál vidět v `cz.guard login list` a v reportu CzGuard.

### Výchozí nastavení repeaterů

- **RXPS vypnutý.** Každý repeater ho jednou, při prvním startu této verze,
  vypne, ať byl zapnutý, nebo ne. Uložená úroveň zůstává, `set radio.rxps on`
  vrátí Conservative. Pozdější volba správce už zůstane. Nová instalace
  začíná s RXPS vypnutým.

### Aktualizace firmwaru

- **Rádiem – LDFU (jen nRF52):** `start ldfu ota [MHz]` restartuje repeater
  do bootloaderu LDFU; firmware pak pošle LDFU updater (Heltec V4, Heltec V3
  nebo XIAO ESP32-S3 + Wio-SX1262).
  - Jen s bootloaderem LDFU (`get bootloader.ver` začíná `ldfu-`), jinak
    `ERR: bootloader is not LDFU`. Na ESP32 a ostatních platformách
    `ERR: LDFU is for nRF52 only`.
  - Frekvence 430–440, 863–870 a 902–928 MHz (nejvýš 3 desetinná místa),
    výchozí 869,525 MHz. Odpověď `OK: LDFU id … f 869.525 token …`; token
    potřebuje updater. Restart přijde po odeslání odpovědi, za 2–10 s.
  - Z konzole USB i vzdáleně přes admin CLI.
  - S bootloaderem LDFU 1.0.1 a novějším se požadavek zapíše i do flash,
    takže přežije restart, který se změní v Cold Boot.
  - Návod, bootloader a updater: [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu),
    dokumentace: [LDFU](https://github.com/mesh-cz/LDFU).
- **Bluetooth (`start ota`, nRF52):**
  - nRF52840 nabízí DFU s výkonem +8 dBm místo +4 dBm;
  - podle bootloaderu: LDFU → `ERR: LDFU bootloader, use: start ldfu ota`;
    GDFU → restart rovnou do bootloaderu (`OK: 0x<target id>`, z oficiálního
    MeshCore PR #3938); ostatní (OTAFIX, Adafruit) jako dřív;
  - odmítnutí obsahuje důvod místo holého `Error`.
- `start ota` i `start ldfu ota` vypnou RXPS do konce běhu; uložené
  `radio.rxps` se nemění.

### CzGuard

- Reporty jsou úplné: STATUS počítá omezené zdroje podle stavu (ban, limit,
  test, po trestu) a report jich vypíše až 72 v nejvýš 8 částech (dřív 27
  ve 3). Repeater s méně než 27 omezenými zdroji posílá totéž co dřív.

### Desky a čidla

- **Waveshare RP2040-LoRa:** čidla prostředí na I2C0 (SDA GP4, SCL GP5,
  sdílené s RTC): INA219, INA226, INA260, INA3221, AHT20, BME280, BMP280,
  SHT4x.
- **INA226** se pozná podle ID čipu na 0x40 i 0x44 a na 0x40 se hledá před
  INA219. Dřív se INA226 na 0x40 (např. modul LaskaKit) brala jako INA219
  se špatným napětím a SHT40 na 0x44 mohl být považován za INA226.

### Známá omezení

- **YomaMesh:** podle článku a verze desky nice!nano se restart někdy změní
  v Cold Boot a repeater se do bootloaderu LDFU nedostane. Aktualizace
  rádiem je na vlastní zvážení; před ní `reboot` a `powerlog`, pokračovat
  jen při **Soft Reset**.

### Stav ověření

- Testeři ověřili stejný kód jako testovací sestavení před vydáním, včetně
  aktualizace rádiem; výjimky viz Známá omezení.

## `v1.19.0.02` — stabilní vydání

Opravné vydání pro repeatery, navazuje na v1.19.0.01.

### Opravy

- **RXPS:** repeater se zapnutým úsporným příjmem mohl na hodinu i déle
  přestat vysílat, někdy i přijímat, a vzpamatoval se sám nebo až po
  restartu. Firmware se na dobu vysílání ptal rádia; když rádio spalo,
  chybná odpověď se brala jako vysílání delší než hodina. Doba vysílání se
  teď počítá z nastavení LoRa. Týká se rádií SX1262 a LR1110 a je i ve
  v1.18.0.03. Chybu popsal jhuebert v
  [IoTThinks/EasySkyMesh#141](https://github.com/IoTThinks/EasySkyMesh/issues/141).
  Podrobnosti opravy: [fixes/RXPS-time-on-air.md](fixes/RXPS-time-on-air.md).

### Výchozí nastavení repeaterů

- **CzWatchdog** zapnutý s limitem 30 minut (dřív vypnutý, 60 minut).
- **RXPS** v profilu Conservative, úroveň 3 (dřív Balanced, úroveň 6).
- Nová instalace dostane obojí. Repeater v provozu jednou, při prvním startu
  této verze, i když měl nastaveno něco jiného; vypnuté RXPS zůstane
  vypnuté. Pozdější volba správce už zůstane.

### CzHealth

- `cz.health send` do hodiny po zprávě CONFIG odpoví, kolik zbývá čekat,
  např. `Err - wait 0h42m after config message` (dřív
  `Err - wait after regions message`).

### Stav ověření

- Správce ověřil vydání na svých repeaterech: Heltec V4, XIAO nRF52,
  SenseCAP Solar P1 a AlbaMesh.

## `v1.19.0.01` — stabilní vydání

Stabilní komunitní vydání pro repeatery. Navazuje na v1.18.0.03 a přináší
oficiální MeshCore **v1.19.0**.

### Z oficiálního MeshCore v1.19.0

- RadioLib 7.8.1.
- Bezpečnostní opravy: kontrola textu (UTF-8), ochrana proti přehrání i pro
  dotazy na repeater, opravy odpovědí CLI.
- **Heslo jen pro čtení** `ro.password`: přihlášení s ním vidí telemetrii,
  ale nic nezmění. Ochrana proti hádání hesel (`cz.guard login`) platí i pro něj.
- **GPS:** příkazy `gps period`, `gps firstfix`, `gps once`, `gps fix`
  a `gps fix_stats`; volba polohy v advertu `advert.loc`.
- Nové desky: Heltec MeshPocket V2, Heltec RC52 (s displejem i bez),
  Wio Tracker L1 E-Ink a Raspberry Pi Pico 2 W.

### CzHealth

- **STATS:** počítadla vytížených repeaterů se už nezastaví na 65 535.
- **CONFIG:** po aktualizaci firmwaru nebo výměně desky odejde do 1–2 hodin,
  ne až po týdnu. První CONFIG po startu, změněný a vyžádaný se jednou
  zopakuje. Nový příkaz `cz.health config send` ho pošle hned;
  `cz.health config off` dál nepošle nic.
- **Teplota:**
  - ESP32-S3 měří teplotu čipu správně i pod nulou; dřív záporná hodnota
    přetekla na 83,5 °C.
  - Klasický ESP32 má nekalibrované čidlo, CzHealth u něj používá jen
    venkovní čidlo (`cz.health temperature mcu` odmítne).
  - Chybné čtení čidla mimo −43 až +83 °C se neposílá. V režimu `auto` se
    místo něj použije další čidlo nebo teplota čipu.

### Desky a měření

- **YomaMesh:** výchozí násobič ADC baterie je 1.745 (dvojice rezistorů
  1 MΩ, hodnota od autora desky); dřív 1.518 ukazoval baterii příliš nízko.
  Hodnota uložená přes `set adc.multiplier` platí dál, `set adc.multiplier 0`
  vrátí novou výchozí.
- **`set adc.multiplier`:** přijme jen 0 (výchozí hodnota desky) nebo
  0,5–10 a bere i desetinnou čárku. Dřív se `1,745` uložilo jako 1.000
  a text jako 0, obojí s odpovědí OK.
- **`get bootloader.board`** (nRF52): Board-ID bootloaderu, např.
  `nRF52840-SeeedXiaoSense-v1`. Rozliší XIAO a XIAO Sense, které mají
  stejný firmware, ale jiný soubor bootloaderu OTAFIX.
- **PowerSaving a GPS:** se zapnutým `powersaving` a bez `gps period` se GPS
  jednou denně zapne, získá polohu, seřídí hodiny a zase spí. `gps` ukáže
  `powersaving (86400s)` a čas posledního seřízení hodin.
- AlbaMesh, YomaMesh, MKE S3, Wio Tracker L2 a Xiao S3 WIO používají nový
  ovladač GPS a vzhled displeje z MeshCore.
- Vlastíkova BMS (INA260 na adrese 0x41) se nesplete s nově podporovaným
  INA219 na stejné adrese.

### Správa repeateru

- Repeater, na kterém se nic nenastavilo, po aktualizaci vypne místní advert
  každé 2 minuty (výchozí z MeshCore pro novou instalaci). Advert 16 s po
  startu zůstává.
- Ochrana proti přehrání přes restart platí i pro nový čítač dotazů z MeshCore.

### Stav ověření

- Správce ověřil vydání na svých repeaterech: Heltec V4, XIAO nRF52,
  SenseCAP Solar P1 a AlbaMesh.

## `v1.18.0.03` — stabilní vydání

Stabilní komunitní vydání pro repeatery. Navazuje na RC.10; testovací
verze RC.11 a RC.12 se veřejně nevydávaly a jejich obsah je součástí tohoto
vydání.

### CzHealth v5

- DAY chodí každých **10–12 hodin** a nese vždy posledních 24 hodin, takže
  jeden ztracený paket nevadí. Platí pro bateriové i externě napájené uzly;
  týdenní SUMMARY se už neposílá.
- Nová zpráva **STATS** jednou denně: šum, vysílací a přijímací čas, počty
  paketů, zahozené pakety CzGuardem, duplicity, chybná přihlášení
  a odmítnutá přehrání.
- Vzorky se při důvěryhodném čase (admin nebo GPS) zarovnají na :00/:30.
- Alarm (dřívější hlášení) i při **ztrátě externího napájení**.
- `cz.health check` ukazuje verzi `v5` a výsledek posledního odeslání.

### CzGuard

- **Centrální blokace zrušena:** testovací verze RC obsahovaly funkci
  Central Ban. Na základě přání komunity byla kompletně odebrána: centrální
  bany a výjimky ani příkazy `cz.guard central`, `inject`, `key` a `send` už
  nejsou. Uložené soubory
  centrály repeater při startu smaže. Rozhodují jen místní automatická pravidla.
- **Méně reportů:** report jen při novém banu nebo konci banu (nejvýš jednou
  za 6 hodin) a jednou denně. Omezení, zkušební den ani vyšší stupeň banu
  report nevyvolají.
- **Ochrana proti hádání hesel:** po 10 špatných heslech z jednoho klíče
  za 15 minut (30 ze všech klíčů dohromady) se přihlášení dočasně zablokuje;
  opakovaná blokace se prodlužuje až na 12 hodin. Administrátoři v ACL se
  neblokují. Nová blokace se nahlásí v reportu CzGuard během několika minut.
  Nastavení přes `cz.guard login`, viz [CLI manuál](CLI-manual.md).
- **Flood přihlášení:** víc než 30 žádostí o přihlášení k jednomu repeateru
  za 60 minut se 12 hodin nepřeposílá; limity jdou změnit
  (`cz.guard login flood`).
- **Varování na výchozí heslo** administrátora v `cz.guard`, `cz.guard login`
  a při startu.

### Správa repeateru

- **Ochrana proti přehrání** nahraných příkazů administrátora platí i po
  restartu repeateru. Po posunutí času v companionu dozadu se přihlaste
  z jiného companionu, viz [CLI manuál](CLI-manual.md).
- **`region load`:** po 60 s bez řádku se zruší a regiony zůstanou beze změny;
  každý řádek repeater potvrdí; řádek bez odsazení načítání zruší, takže už
  nespolkne další příkazy.

### Opravy z oficiálního MeshCore

- Pád při dlouhé odpovědi CLI.
- Pakety bez CRC.
- Zámek CC310 na nRF52.
- Scope 0.
- Záporný TX výkon.
- Zesílení po resetu AGC.

### Stav ověření

- Správce ověřil vydání na svých repeaterech.

## RC.10 — `v1.18.0.02rc.10` — testovací vydání

Komunitní vydání pro repeatery. Plánovaná stabilní verze je `v1.18.0.03`.

### Ruční odesílání a diagnostika

- `cz.health send` nejvýše **jednou za 4 hodiny**, s rezervací uloženou
  před odesláním. Restart během blokace znamená nové čtyři hodiny od startu.
  Změnou hodin se čekání nezkrátí. Automatické zprávy mají vlastní pravidla.
- Odmítnuté požadavky běžně nezapisují do flash; chyby uložení blokují send.
- Nové `cz.health check [config|sensors|time]`: důvody čekání, ruční limit,
  dostupnost čidel, skutečný zdroj napětí, stáří vzorku a původ času.

### Měření a čas

- Kontrola čidel ve společné vrstvě pro běžnou telemetrii i CzHealth: chyby
  čtení, NaN a hodnoty mimo měřicí rozsah se neposílají jako platné údaje.
- Teplotní změna nad **20 °C** vyvolá až dvě další čerstvé konverze;
  alespoň dvě platné hodnoty musí souhlasit do **5 °C**. Skutečná potvrzená
  změna se přijme; bez shody zůstává údaj nedostupný.
- Opakované chyby vedou k omezené obnově postiženého čidla. Ověřování je
  plánované tak, aby dlouhé čekání na měření neblokovalo rádiovou smyčku.
- INA/BMS čtení kontroluje dokončení I2C přenosů. Neztrácí se znaménko proudu;
  chybějící proud zvolené BMS se neoznačuje jako nula.
- Přechod na jiný zdroj napětí/teploty sám nevyvolává falešný alarm porovnáním
  nesrovnatelných zdrojů.
- Rozlišuje se administrátorská/GPS synchronizace a neověřený čas. Bez
  důvěryhodné synchronizace se nepřenáší důvěryhodně vypadající absolutní
  datum; příjemce použije čas příjmu a stáří vzorků. Ruční limit využívá uptime.

### Konfigurace a desky

- Konfigurační hlášení může kromě regionů obsahovat také verzi
  firmwaru a typ desky.
- README a manuál obsahují nastavení Android nRF52 DFU: **PRN ON/8,
  high MTU OFF, Disable resume ON, Force scanning ON, delay 0 ms**.
  Toto nastavení vyřešilo hlášený neúspěšný start na ProMicro/XIAO bez změny FW.

### Stav ověření

- **221/221 nativních testů** prošlo.
- Správce potvrdil funkční testy RC.10 podle místního postupu na XIAO nRF52,
  SenseCAP Solar P1, ProMicro a Heltec V4.

### Denní přehled o repeateru

- Bateriové uzly posílají denní DAY každých **23–25 hodin** i při stabilním
  napětí LiFePO4/LTO. Týdenní SUMMARY vyžaduje externí napájení, stabilitu
  a nepřítomnost vzorků proudu.
- Úspornější hlášení o stavu repeateru omezují zbytečný provoz v síti.
- Regionový blok přenáší každý název jednou se všemi rolemi. Změny nastavení
  spouštějí porovnání; před odesláním se čte aktuální RAM stav.
  Změnový limit 24 hodin a potvrzení po 7 dnech zůstávají.
- Napětí nad **65,535 V** je výslovně označeno jako nepodporované/nedostupné.

### Komunitní funkce a podpora desek

- **PowerSaving 18** od [IoTThinks / EasySkyMesh](https://github.com/IoTThinks/EasySkyMesh/wiki/PowerSaving): úsporné funkce pro podporovaná zařízení.
- Místní CzGuard a jeho automatické reporty, CzWatchdog.
- Jednotné příkazy `cz.guard`, `cz.health` a `cz.watchdog…` bez starých aliasů.
- CzHealth: nastavitelný typ baterie, články v sérii, skutečné zdroje
  napětí a podpora Vlastíkovy BMS přes emulaci INA260.
- Rozšiřitelný CONFIG s domácím, výchozím a flood regiony; samostatné
  ovládání `cz.health config on|off`.
- ProMicro podporuje BME280 a čidla INA včetně INA260.
- YomaMesh obsahuje úpravy **RadekCX** ([cncnet-info](https://github.com/cncnet-info)) pro E22P: kalibraci rádia, AGC fallback 16 s při uložené nule, výchozí výkon čipu 5 dBm a vypnutou startovní napěťovou blokaci.
- Volitelné skrytí baterie/teploty hostům přes `cz.telemetry.guest.hide`,
  výchozí OFF. Aktualizace zachovává uložené předvolby.

### Základ firmwaru

- Základ MeshCore 1.18.0; PowerSaving 18 podle práce
  [IoTThinks / EasySkyMesh](https://github.com/IoTThinks/EasySkyMesh).
- CzHealth: historie po 30 minutách, denní/týdenní reporty, uptime a příčina restartu.
- Ochrana sítě omezuje četnost přeposílání senzorových hlášení od jednoho zdroje.
- Výchozí pravidla mesh-cz pro hash cesty a doplnění regionu `cz`.
- Obnova rádia a volitelný Radio Silence Watchdog.

---

## English

Community changes relative to upstream
[MeshCore](https://github.com/meshcore-dev/MeshCore).
Downloads: [Releases](https://github.com/mesh-cz/MeshCore-Czech/releases).
Usage: [README](README.md#english), [CLI manual](CLI-manual.md#english).

### `v1.19.0.04` — stable release

Repeater release that follows v1.19.0.03.

#### Firmware updates over the radio (LDFU, nRF52 only)

- **Own token:** `start ldfu ota [MHz] [token]` takes a token the admin picks
  beforehand: 16 hex digits, not all zero; frequency and token are optional
  and in any order. When the repeater's reply gets lost on the way, the admin
  already has the token. Without a token the repeater makes one as before.
  - A bad token: `ERR: bad token (16 hex digits, not all zero)`, the repeater
    does not restart.
  - The page [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu) and the
    page of LDFU updater 1.1.0 prepare the whole command with a random token
    and then fill it in at the repeater.
  - Use a new token for every update.
- **LDFU 1.1.0** (bootloader and updater, released separately): the token
  never goes on the air, the image is checked with SHA-256. **Update the
  updater to 1.1.0 first, then the bootloaders** – an older updater does not
  see repeaters with bootloader 1.1.0. See [LDFU](https://github.com/mesh-cz/LDFU).

#### CzHealth

- **Voltage source (advanced):** `cz.health voltage auto|adc|ina` for special
  wiring. `auto` (default) as before: BMS, INA, board ADC. `adc`: always the
  board ADC, even with an INA connected (e.g. an INA on the solar panel); the
  INA current is still sent. `ina`: the voltage from the INA, the board ADC
  only as a fallback. `adc` and `ina` also apply with a BMS battery type.
  Changing it clears the collected samples; other CzHealth settings stay.

### `v1.19.0.03` — stable release

Repeater release that follows v1.19.0.02.

#### Fixes

- **Repeater login always gets through.** With CzGuard on, owners could not
  log in to their own repeater.
  - Other repeaters never limit login requests any more, flood or direct.
    The forwarding limit for flood logins (more than 30 an hour for one
    repeater → 12 h not forwarded) is gone, together with
    `cz.guard login flood`; saved limits of older versions are dropped at
    boot.
  - The login guard (`cz.guard login`) only watches: a correct password
    always logs in, also after many wrong ones. Wrong passwords count only
    for keys that are not in the ACL; a blank password (the ACL check) never
    counts. Marked keys still show in `cz.guard login list` and in the
    CzGuard report.

#### Repeater defaults

- **RXPS off.** Every repeater switches it off once, at the first boot of
  this version, whether it was on or not. The saved level stays,
  `set radio.rxps on` brings back Conservative. A later administrator choice
  is kept. New installs start with RXPS off.

#### Firmware updates

- **Over the radio – LDFU (nRF52 only):** `start ldfu ota [MHz]` restarts the
  repeater into the LDFU bootloader; an LDFU updater (Heltec V4, Heltec V3 or
  XIAO ESP32-S3 + Wio-SX1262) then sends the firmware.
  - Only with the LDFU bootloader (`get bootloader.ver` starts with `ldfu-`),
    otherwise `ERR: bootloader is not LDFU`. On ESP32 and the other platforms
    `ERR: LDFU is for nRF52 only`.
  - Frequencies 430–440, 863–870 and 902–928 MHz (at most 3 decimals),
    default 869.525 MHz. The answer is `OK: LDFU id … f 869.525 token …`;
    the updater needs the token. The restart follows once the answer is sent,
    after 2–10 s.
  - From the USB console and remotely through the admin CLI.
  - With LDFU bootloader 1.0.1 and newer the request is also written to
    flash, so it survives a restart that turns into a Cold Boot.
  - Guide, bootloader and updater: [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu),
    documentation: [LDFU](https://github.com/mesh-cz/LDFU).
- **Bluetooth (`start ota`, nRF52):**
  - the nRF52840 advertises the DFU at +8 dBm instead of +4 dBm;
  - by bootloader: LDFU → `ERR: LDFU bootloader, use: start ldfu ota`;
    GDFU → restarts straight into the bootloader (`OK: 0x<target id>`, from
    upstream MeshCore PR #3938); others (OTAFIX, Adafruit) as before;
  - a refusal gives the reason instead of a bare `Error`.
- `start ota` and `start ldfu ota` switch RXPS off for the rest of the run;
  the saved `radio.rxps` does not change.

#### CzGuard

- Complete reports: the STATUS counts limited sources by state (ban, limit,
  test, after a penalty) and a report lists up to 72 of them in at most 8
  parts (27 in 3 before). A repeater with fewer than 27 limited sources sends
  what it sent before.

#### Boards and sensors

- **Waveshare RP2040-LoRa:** environment sensors on I2C0 (SDA GP4, SCL GP5,
  shared with the RTC): INA219, INA226, INA260, INA3221, AHT20, BME280,
  BMP280, SHT4x.
- **INA226** is recognised by its chip ID at 0x40 and 0x44 and looked for at
  0x40 before the INA219. Before, an INA226 at 0x40 (e.g. the LaskaKit module)
  was taken for an INA219 with a wrong voltage, and an SHT40 at 0x44 could be
  taken for an INA226.

#### Known limitations

- **YomaMesh:** depending on the cell and the nice!nano version, the restart
  sometimes turns into a Cold Boot and the repeater does not get into the
  LDFU bootloader. The radio update is at your own discretion; run `reboot`
  and `powerlog` first and go on only with **Soft Reset**.

#### Verification

- Testers checked the same code as the test build before the release,
  including radio updates; for the exceptions see Known limitations.

### `v1.19.0.02` — stable release

Bug-fix repeater release that follows v1.19.0.01.

#### Fixes

- **RXPS:** a repeater with RX power saving on could stop transmitting,
  sometimes also receiving, for an hour or more, and recovered on its own or
  only after a restart. The firmware asked the radio for the time on air;
  when the radio was asleep, the failed answer was taken as more than an hour
  of transmitting. The time on air is now calculated from the LoRa settings.
  It affects SX1262 and LR1110 radios and is in v1.18.0.03 too. Reported by
  jhuebert in
  [IoTThinks/EasySkyMesh#141](https://github.com/IoTThinks/EasySkyMesh/issues/141).
  Fix details: [fixes/RXPS-time-on-air.md](fixes/RXPS-time-on-air.md#english).

#### Repeater defaults

- **CzWatchdog** on with a 30-minute limit (before: off, 60 minutes).
- **RXPS** in the Conservative profile, level 3 (before: Balanced, level 6).
- A fresh install gets both. A repeater in service gets them once, at the
  first boot of this version, even if it had other settings; RXPS that is off
  stays off. A later administrator choice is kept.

#### CzHealth

- Within an hour after a CONFIG message `cz.health send` says how long is
  left, e.g. `Err - wait 0h42m after config message` (before:
  `Err - wait after regions message`).

#### Validation status

- The maintainer verified the release on their own repeaters: Heltec V4,
  XIAO nRF52, SenseCAP Solar P1 and AlbaMesh.

### `v1.19.0.01` — stable release

Stable community repeater release. It follows v1.18.0.03 and brings upstream
MeshCore **v1.19.0**.

#### From upstream MeshCore v1.19.0

- RadioLib 7.8.1.
- Security fixes: text validation (UTF-8), replay protection also for
  requests to the repeater, CLI reply fixes.
- **Read-only password** `ro.password`: a login with it sees the telemetry
  but cannot change anything. The protection against password guessing
  (`cz.guard login`) covers it too.
- **GPS:** commands `gps period`, `gps firstfix`, `gps once`, `gps fix` and
  `gps fix_stats`; the advert location policy `advert.loc`.
- New boards: Heltec MeshPocket V2, Heltec RC52 (with and without a display),
  Wio Tracker L1 E-Ink and Raspberry Pi Pico 2 W.

#### CzHealth

- **STATS:** the counters of busy repeaters no longer stop at 65,535.
- **CONFIG:** after a firmware update or a board change it goes out within
  1–2 hours, not after up to a week. The first CONFIG after a boot, a changed
  one and a requested one are repeated once. The new command
  `cz.health config send` sends it now; `cz.health config off` still sends
  nothing.
- **Temperature:**
  - The ESP32-S3 reads its chip temperature correctly, also below zero; a
    negative value used to wrap around to 83.5 °C.
  - The classic ESP32 sensor is uncalibrated: CzHealth uses only an external
    sensor there (`cz.health temperature mcu` is refused).
  - A broken sensor reading outside −43 to +83 °C is not sent. In `auto` the
    next sensor or the chip temperature is used instead.

#### Boards and measurements

- **YomaMesh:** the default battery ADC multiplier is 1.745 (two 1 MΩ
  resistors, the value from the board's author); the old 1.518 read the
  battery too low. A value saved with `set adc.multiplier` still applies,
  `set adc.multiplier 0` returns to the new default.
- **`set adc.multiplier`:** takes only 0 (the board default) or 0.5–10 and
  also a decimal comma. Before, `1,745` was saved as 1.000 and text as 0,
  both answered with OK.
- **`get bootloader.board`** (nRF52): the bootloader's Board-ID, e.g.
  `nRF52840-SeeedXiaoSense-v1`. It tells XIAO from XIAO Sense, which share
  the firmware but need different OTAFIX bootloader files.
- **PowerSaving and GPS:** with `powersaving` on and no `gps period`, the GPS
  wakes once a day, gets a fix, sets the clock and sleeps again. `gps` shows
  `powersaving (86400s)` and when the clock was last set.
- AlbaMesh, YomaMesh, MKE S3, Wio Tracker L2 and Xiao S3 WIO use the new
  upstream GPS driver and display layout.
- The Vlastik BMS (INA260 at 0x41) is not taken for the newly supported
  INA219 at the same address.

#### Repeater administration

- A repeater that was never configured turns off the local advert every
  2 minutes (the upstream new-install default) after the update. The advert
  16 s after boot stays.
- Replay protection across restarts also covers the new upstream request
  counter.

#### Validation status

- The maintainer verified the release on their own repeaters: Heltec V4,
  XIAO nRF52, SenseCAP Solar P1 and AlbaMesh.

### `v1.18.0.03` — stable release

Stable community repeater release. It follows RC.10; the RC.11 and RC.12
test versions were not released publicly and their content is part of this
release.

#### CzHealth v5

- DAY is sent every **10–12 hours** and always carries the last 24 hours, so
  one lost packet does not matter. This applies to battery and externally
  powered nodes alike; the weekly SUMMARY is no longer sent.
- New **STATS** message once a day: noise floor, TX and RX airtime, packet
  counts, packets dropped by CzGuard, duplicates, wrong-password logins and
  refused replays.
- With a trusted clock (admin or GPS) samples are aligned to :00/:30.
- Alarm (early report) also on **loss of external power**.
- `cz.health check` shows `v5` and the result of the last send.

#### CzGuard

- **Central blocking removed:** the RC test versions had a Central Ban
  feature. Following the wishes of the community it has been removed
  completely: central bans and exceptions and the commands
  `cz.guard central`, `inject`, `key` and `send` are gone. The repeater
  deletes the stored central files at boot. Only the local automatic rules decide.
- **Fewer reports:** a report only when a ban starts or ends (at most every
  6 hours) and once a day. A limit, a test day or a higher ban stage does not
  trigger a report.
- **Protection against password guessing:** after 10 wrong passwords from one
  key within 15 minutes (30 from all keys together) logins are locked for a
  while; a repeated lock grows up to 12 hours. Admins in the ACL are never
  locked. A new lock is reported in a CzGuard report within a few minutes.
  Settings via `cz.guard login`, see the [CLI manual](CLI-manual.md#english).
- **Flood logins:** more than 30 login requests to one repeater within
  60 minutes are not forwarded for 12 hours; the limits can be changed
  (`cz.guard login flood`).
- **Default password warning** for the admin password in `cz.guard`,
  `cz.guard login` and at boot.

#### Repeater administration

- **Replay protection** of recorded administrator commands also holds across
  restarts. If the companion clock was set back, log in from another
  companion; see the [CLI manual](CLI-manual.md#english).
- **`region load`:** cancelled after 60 s without a line, leaving the regions
  unchanged; the repeater acknowledges every line; a line without indent
  cancels the load, so it no longer swallows later commands.

#### Fixes from upstream MeshCore

- Crash on a long CLI reply.
- Packets without CRC.
- CC310 lock on nRF52.
- Scope 0.
- Negative TX power.
- Gain after an AGC reset.

#### Validation status

- The maintainer verified the release on their own repeaters.

### RC.10 — `v1.18.0.02rc.10` — test release

Community repeater release. The planned stable version is `v1.18.0.03`.

#### Manual reports and diagnostics

- `cz.health send` at most **once per four hours**, with a reservation saved
  before queueing. Rebooting during a reservation starts another four-hour
  uptime wait. Clock changes cannot shorten it. Automatic reports have their own rules.
- Rejected requests normally do not write flash; storage failures block sending.
- New `cz.health check [config|sensors|time]`: delays, manual eligibility,
  sensor availability, voltage source, sample age and clock provenance.

#### Measurements and time

- Shared validation for ordinary telemetry and CzHealth rejects read errors,
  NaN and readings outside each sensor's supported range.
- Temperature steps over **20 °C** trigger up to two fresh conversions;
  at least two valid values must agree within **5 °C**. Confirmed real
  changes are accepted; otherwise the reading stays unavailable.
- Repeated errors trigger bounded recovery of the affected device.
  Scheduled retries avoid long measurement waits blocking radio work.
- INA/BMS reads check completed I2C transactions. Current remains signed;
  missing selected-BMS current is not reported as zero.
- Voltage/temperature source switches alone do not trigger false alarms
  by comparing unlike sources.
- Admin/GPS synchronization is distinguished from unverified clocks.
  Without trusted synchronization, absolute report dates are omitted;
  receivers use reception time/sample age. Manual limits use uptime.

#### Configuration and boards

- Configuration reports may include firmware version and board type
  alongside regions.
- README/manual document Android nRF52 DFU settings: **PRN ON/8,
  high MTU OFF, Disable resume ON, Force scanning ON, delay 0 ms**.
  These settings resolved the reported ProMicro/XIAO boot failure without changing firmware.

#### Validation status

- **221/221 native tests** passed.
- The maintainer reported successful RC.10 checklist tests on XIAO nRF52,
  SenseCAP Solar P1, ProMicro and Heltec V4.

#### Daily repeater health overview

- Battery nodes send DAY every **23–25 hours**, including stable LiFePO4/LTO
  voltages. Weekly SUMMARY requires external power, stability and no current samples.
- More compact device-health reports reduce unnecessary network traffic.
- Compact regions send each name once with all roles. Edits trigger comparison;
  current RAM state is read before sending. Daily change limits and weekly
  unchanged confirmation remain.
- Readings above **65.535 V** are explicitly marked unsupported/unavailable.

#### Community features and board support

- **PowerSaving 18** by [IoTThinks / EasySkyMesh](https://github.com/IoTThinks/EasySkyMesh/wiki/PowerSaving): power-saving features for supported devices.
- Local CzGuard and automatic reports, CzWatchdog.
- Canonical `cz.guard`, `cz.health`, `cz.watchdog…` commands without old aliases.
- CzHealth: configurable battery chemistry, series cells, actual voltage
  provenance and Vlastik BMS support through INA260 emulation.
- Extensible CONFIG with home/default/flood regions and independent
  `cz.health config on|off` control.
- ProMicro supports BME280 and INA sensors including INA260.
- YomaMesh includes E22P improvements by **RadekCX** ([cncnet-info](https://github.com/cncnet-info)): radio calibration, 16-second AGC fallback for saved zero, 5 dBm default chip power and disabled boot-voltage lock.
- Optional guest battery/temperature hiding with `cz.telemetry.guest.hide`,
  default OFF. Updates retain saved preferences.

#### Firmware foundation

- MeshCore 1.18.0 base; PowerSaving 18 from
  [IoTThinks / EasySkyMesh](https://github.com/IoTThinks/EasySkyMesh).
- CzHealth half-hour sampling, daily/weekly reports, uptime and restart reason.
- Rate-limited relaying of sensor reports from a single source.
- mesh-cz defaults for path hashes and the `cz` region.
- Radio recovery and optional Radio Silence Watchdog.
