# MeshCore Czech

[![Ko-fi: Podpořte vývoj · Support](https://img.shields.io/badge/Ko--fi-Podpo%C5%99te%20v%C3%BDvoj%20%C2%B7%20Support-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/wamidev)

[EN — English version below](#english)

**[📦 Stáhnout firmware](https://github.com/mesh-cz/MeshCore-Czech/releases)** ·
**[🚀 Rychlý start](#rychly-start)** ·
**[📖 CLI manuál](CLI-manual.md)** ·
**[📊 CoreScope](#corescope-cz)** ·
**[🧰 Nástroje](https://tools.meshcore.cz/)** ·
**[📝 Changelog](CHANGELOG.md)**

Komunitní firmware pro repeatery sítě mesh-cz. Jde o fork původního projektu
[MeshCore](https://github.com/meshcore-dev/MeshCore), rozšířený o funkce pro
českou komunitu v České republice.

## 💡 Proč tento fork?

**Cílem forku je usnadnit spolehlivý a úsporný provoz především venkovních
repeaterů v české komunitní síti.** Správcům repeaterů nabízí přehled o stavu
zařízení, aby mohli včas odhalit například problémy s baterií, nabíjením nebo
provozem v zimních podmínkách. Součástí jsou také nástroje pro ochranu před
nadměrným provozem a možnosti nastavení podle potřeb správce.

Projekt se rozvíjí společně s komunitou a navazuje na práci autorů MeshCore
a dalších přispěvatelů.

> **⚠️ Upozornění**
>
> **Při OTA aktualizaci může dojít k problémům se spuštěním repeateru.**
> I po hlášení **100 % / Completed** nemusí repeater naběhnout a může být nutné nahrát firmware znovu přes USB.
>
> - Nahrávejte jej především na repeatery, ke kterým máte **fyzický přístup a možnost obnovy kabelem**. Vzdáleně nedostupná zařízení aktualizujte až s připravenou možností zásahu.
> - Před aktualizací si **exportujte a bezpečně uložte zálohu nastavení a identity repeateru**, pokud to používaná aplikace umožňuje. Stáhněte si také dosavadní funkční firmware pro svou desku pro případ obnovy.
> - Pro minimalizaci problémů při Bluetooth OTA na nRF52 **použijte doporučené nastavení nRF Device Firmware Update uvedené níže**: [nastavení DFU](#bluetooth-dfu-na-androidu-nrf52). Samotné dokončení přenosu nenahrazuje kontrolu funkčnosti přes LoRa a příkazem `ver`.

**Aktuální vydání:** [v1.19.0.04](https://github.com/mesh-cz/MeshCore-Czech/releases/tag/v1.19.0.04).

<a id="rychly-start"></a>

## 🚀 Rychle po nahrání firmwaru

1. Z [vydání v1.19.0.04](https://github.com/mesh-cz/MeshCore-Czech/releases/tag/v1.19.0.04)
   vyberte a nahrajte soubor pro svou desku, nebo firmware nahrajte přímo
   z prohlížeče komunitním [Flasherem](https://tools.meshcore.cz/flasher).
   Pro nRF52 si před OTA přečtěte
   [nastavení Bluetooth DFU](#bluetooth-dfu-na-androidu-nrf52).
2. Přihlaste se jako **administrátor** a příkazem `ver` ověřte verzi.
3. Nastavte skutečný typ baterie a počet článků v sérii. Příklad pro 1S Li-ion:

   ```text
   powersaving on
   cz.health battery liion
   cz.health battery.cells 1
   cz.health on
   cz.health sensors on
   cz.health config on
   ```

   Výchozí typ je `auto` a počet článků 1. Další typy a nastavení najdete v
   [CLI manuálu](CLI-manual.md).
4. **Počkejte přibližně minutu na první vzorek**, potom můžete odeslání zkusit
   příkazem `cz.health send`. Při zamítnutí zkontrolujte `cz.health check`.
   Ruční odeslání má čtyřhodinový limit; restart během blokace spustí čekání
   znovu. Data se na [tools.meshcore.cz](https://tools.meshcore.cz/czhealth)
   a v CoreScope zobrazí po přijetí hlášení.

## 💚 CzHealth a provozní údaje

**CzHealth** poskytuje přehled o stavu repeateru. Pomáhá správci včas poznat
slábnoucí baterii, neobvyklou teplotu nebo restart repeateru. Sdílí technické údaje o zařízení: naměřené
hodnoty, typ baterie a počet článků, dobu běhu, důvod restartu a jednou denně
krátkou statistiku provozu (šum, vysílací čas, počty paketů). Samostatně
lze sdílet nastavené regiony, verzi firmwaru a typ desky.

Stav repeaterů z hlášení CzHealth je veřejně na
[tools.meshcore.cz](https://tools.meshcore.cz/czhealth) v záložce **CzHealth**
(baterie, teplota, napájení, restarty a provoz rádia za posledních 30 dní,
u každého repeateru s grafy), v [CoreScope](https://analyzer.meshcore.website/)
a na komunitní [mapě](https://mapa.meshcore.cz/).
Sdílení je ve výchozím stavu zapnuté a provozovatel jej může ovládat:
`cz.health off` vypne sběr a senzorová hlášení, `cz.health config off`
vypne sdílení konfigurace. Pro vypnutí obou částí použijte oba příkazy.

## 🛡️ CzGuard – ochrana před nadměrným provozem

**CzGuard** pomáhá chránit repeater před nadměrným provozem. Rozhoduje vždy
jen samotný repeater podle místních pravidel; centrální blokace od verze
v1.18.0.03 není. Jeho stav a činnost lze zkontrolovat příkazy `cz.guard`,
`cz.guard stats` a `cz.guard list`. Stav CzGuard v síti je na
[tools.meshcore.cz](https://tools.meshcore.cz/czguard) v záložce **CzGuard**:
kdo je právě omezený, proč a jak to napravit. Podrobnosti o nastavení
jsou v [CLI manuálu](CLI-manual.md) a v popisu
[Co je CzHealth a CzGuard](CO-JE-CZGUARD-A-CZHEALTH.md).

## ⚡ Co firmware nabízí

- **PowerSaving a RX power saving:** úsporné režimy podle možností desky a rádia;
  RXPS je u repeaterů od v1.19.0.03 ve výchozím stavu vypnutý.
- **CzGuard:** místní automatická ochrana před nadměrným provozem; stav a činnost
  zjistíte přes `cz.guard`, `cz.guard stats` a `cz.guard list`.
- **CzHealth:** historie napětí, teploty a dostupného proudu/vlhkosti, typ baterie,
  články v sérii, zdroje měření, uptime a důvod restartu.
- **Konfigurace repeateru:** domácí, výchozí a flood regiony v rozšiřitelné zprávě;
  podle volného místa doplňuje také název desky.
- **CzWatchdog:** hlídání rádiového ticha; u repeaterů je od v1.19.0.02
  zapnuté s limitem 30 minut.
- **Aktualizace rádiem (LDFU, nRF52):** `start ldfu ota` pošle repeater
  s bootloaderem LDFU do aktualizace a firmware mu pošle LDFU updater
  z dosahu rádia. Viz [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu)
  a [LDFU](https://github.com/mesh-cz/LDFU).

### Novinky v1.19.0.04

- **LDFU – vlastní token:** `start ldfu ota [MHz] [token]` přijme token, který
  si správce zvolí předem (16 hex znaků). Když se odpověď repeateru cestou
  ztratí, token už máte. Celý příkaz s náhodným tokenem připraví stránka
  [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu) i stránka updateru.
- **LDFU 1.1.0:** bootloader a updater s bezpečnějším protokolem (token se
  nevysílá, obraz se kontroluje SHA-256). **Nejdřív aktualizujte updater na
  1.1.0, potom bootloadery** – starší updater repeatery s bootloaderem 1.1.0
  nevidí. Updater 1.1.0 má i vlastní stránku přes Wi-Fi.
- **CzHealth – zdroj napětí (pokročilé):** `cz.health voltage auto|adc|ina`
  pro zvláštní zapojení, např. INA na solárním panelu a baterie na ADC desky.
  Výchozí `auto` se chová jako dosud.

### Novinky v1.19.0.03

- **Přihlášení na repeater projde vždy:** se zapnutým CzGuard se majitelé
  nemohli přihlásit na vlastní repeater. Přihlašovací požadavky už CzGuard
  nikdy neomezuje (příkaz `cz.guard login flood` je zrušený) a ochrana
  přihlášení jen hlídá: správné heslo přihlásí vždy.
- **RXPS vypnutý:** každý repeater úsporný příjem jednou, při prvním startu
  této verze, vypne. Pokud ho chcete, zapněte ho znovu (`set radio.rxps on`).
- **Aktualizace firmwaru rádiem – LDFU (nRF52):** `start ldfu ota [MHz]`
  restartuje repeater do bootloaderu LDFU, firmware pošle LDFU updater.
  Návod a soubory: [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu).
  **YomaMesh:** aktualizace rádiem jen na vlastní zvážení (restart se může
  změnit v Cold Boot; před aktualizací `reboot` a `powerlog`, pokračovat jen
  při **Soft Reset**).
- **Bluetooth DFU (`start ota`)** na nRF52840 s výkonem +8 dBm a s vypnutým
  RXPS během aktualizace.
- **Úplné reporty CzGuard** (až 72 omezených zdrojů) a **čidla** pro
  Waveshare RP2040-LoRa; INA226 se pozná podle ID čipu.

### Novinky v1.19.0.02

- **Oprava RXPS:** repeater se zapnutým úsporným příjmem (RXPS) mohl na
  hodinu i déle přestat vysílat. Chyba je i ve v1.18.0.03, aktualizaci
  doporučujeme. [Podrobnosti opravy](fixes/RXPS-time-on-air.md).
- **Výchozí nastavení repeaterů:** CzWatchdog zapnutý s limitem 30 minut,
  RXPS v profilu Conservative. Repeatery v provozu je dostanou jednou, při
  prvním startu této verze, i když měly nastaveno něco jiného; vypnuté RXPS
  zůstane vypnuté. Jiné nastavení zadejte po aktualizaci znovu.
- `cz.health send` do hodiny po zprávě CONFIG řekne, kolik zbývá čekat.

### Novinky v1.19.0.01

- **Oficiální MeshCore v1.19.0:** RadioLib 7.8.1, bezpečnostní opravy, heslo
  jen pro čtení (`ro.password`), nové příkazy GPS a nové desky (Heltec
  MeshPocket V2, Heltec RC52, Wio Tracker L1 E-Ink, Raspberry Pi Pico 2 W).
- **CzHealth:** statistika provozu se u vytížených repeaterů už nezastaví
  na 65 535; nastavení (CONFIG) se po aktualizaci firmwaru nebo výměně desky
  pošle do 1–2 hodin a `cz.health config send` ho pošle hned.
- **Teplota:** ESP32-S3 měří teplotu čipu správně i pod nulou; klasický ESP32
  používá jen venkovní čidlo. Chybné čtení čidla se neposílá.
- **Baterie:** YomaMesh má výchozí násobič ADC 1.745; `set adc.multiplier`
  přijme jen 0 nebo 0,5–10, i s desetinnou čárkou.
- `get bootloader.board` (nRF52) rozliší desky podle bootloaderu, např. XIAO
  a XIAO Sense.
- Se zapnutým `powersaving` se GPS jednou denně zapne, získá polohu, seřídí
  hodiny a zase spí.

### Novinky v1.18.0.03

- **CzHealth v5:** přehled chodí každých **10–12 hodin** a nese vždy posledních 24 hodin, takže jedno ztracené
  hlášení nevadí. Jednou denně přibude krátká statistika provozu.
- Alarm (dřívější hlášení) také při **ztrátě externího napájení**.
- `cz.health check` ukazuje verzi hlášení `v5` a výsledek posledního odeslání.
- **CzGuard bez centrálních blokací:** funkce Central Ban z testovacích RC verzí
  byla na základě přání komunity kompletně odebrána; rozhodují jen místní
  automatická pravidla.
  Reporty CzGuard chodí jen při novém banu nebo jeho konci a jednou denně.
- **Ochrana proti hádání hesel:** opakovaná špatná hesla dočasně zablokují
  přihlášení z daného klíče (nastavení `cz.guard login`); flood žádosti
  o přihlášení nad limit se 12 hodin nepřeposílají. Na výchozí heslo
  administrátora upozorní CLI.
- **Ochrana proti přehrání** příkazů administrátora platí i po restartu repeateru.
- `region load` se po 60 s bez řádku zruší a regiony nechá beze změny.
- Opravy převzaté z oficiálního MeshCore.

Podrobný přehled vydání: **[CHANGELOG](CHANGELOG.md)**.

## 📥 Nahrání firmwaru

Použijte soubor pro konkrétní desku z
[Releases](https://github.com/mesh-cz/MeshCore-Czech/releases).

| Platforma | Formát |
|---|---|
| nRF52 | `.uf2` přes USB bootloader nebo `.zip` pro Bluetooth DFU |
| ESP32 — aktualizace | `…-upgrade.bin` |
| ESP32 — čistá instalace | `…-freshInstall-merged.bin`; smaže celou flash včetně nastavení |
| RP2040 | `.uf2` |

Firmware MeshCore Czech nahrajete i přímo z prohlížeče komunitním
[Flasherem](https://tools.meshcore.cz/flasher) (v testování): v Chrome nebo
Edge, i z telefonu s Androidem přes USB kabel. Flasher repeater také
zkontroluje a nastaví; postup je v
[nápovědě k Flasheru](https://tools.meshcore.cz/flasher/napoveda).
Pro příslušné podporované postupy lze použít i oficiální
[MeshCore Flasher](https://flasher.meshcore.io/). Rozhodující je vždy seznam
skutečně přiložených souborů vydání.

### Bluetooth DFU na Androidu (nRF52)

**V aplikaci nRF Device Firmware Update zkontrolujte před aktualizací:**

| Volba | Nastavení |
|---|---|
| Packets receipt notification | **ON** |
| Number of packets | **8** |
| Request high MTU | **OFF** |
| Disable resume | **ON** |
| Force scanning | **ON** |
| Prepare object delay | **0 ms** |

Na repeateru spusťte `start ota` a vyberte ZIP přesně pro svou desku.
Nevhodné nastavení může vést k hlášení **Completed**, ale repeater následně
nenaběhne. Samotných 100 % nepotvrzuje funkční start: ověřte LoRa a `ver`.
U hlášeného problému na ProMicro a XIAO nRF52 pomohlo toto nastavení bez
změny firmware. Postup odpovídá
[návodu MeshCore](https://blog.meshcore.io/2026/04/02/nrf-ota-update).

<a id="corescope-cz"></a>

## 📊 Kde najdete data v CoreScope

Otevřete [CoreScope](https://analyzer.meshcore.website/).

| Místo | Co hledat |
|---|---|
| **Nodes — seznam** | Česká vlaječka před hvězdičkami označuje uzel s přijatými senzorovými zprávami CzHealth. Popis: „Komunitní FW MeshCore-Czech“. |
| **Nodes — detail repeateru** | Panel **MeshCore-Czech** nad **Recent Adverts**: přijaté hodnoty, baterie, zdroje, uptime, restart a grafy za 1/7/30/90 dní. |
| **Stejný panel po přijetí CONFIG** | Domácí, výchozí a flood regiony, čas konfigurační zprávy a případné označení neúplného seznamu. |
| **Map → Scope Config → FW MC Czech** | Filtr uzlů s přijatými senzorovými zprávami CzHealth; **All** vrátí všechny uzly. |

Vlaječka a filtr vycházejí z přijatých dat; neprokazují kompletní seznam
všech nahraných zařízení.

## 🧪 Ověření a hlášení potíží

Testeři ověřili v1.19.0.04 (stejný kód jako testovací sestavení
v1.19.0.04rc.1) včetně aktualizace rádiem LDFU s vlastním tokenem.
Výjimkou je YomaMesh (aktualizace rádiem jen někdy).
Výsledek konkrétní desky nezaručuje všechny kombinace čidel a zapojení.

Našli jste problém? Založte [Issue na GitHubu](https://github.com/mesh-cz/MeshCore-Czech/issues).
Při hlášení přiložte desku, výstup `ver`, způsob aktualizace, přesný příkaz
a odpověď. Pro CzHealth pomohou `cz.health check`, `cz.health check sensors`
a `cz.health check time`. Hesla neposílejte.

## 🤝 Poděkování a použité úpravy

- **PowerSaving 18** od [IoTThinks / EasySkyMesh](https://github.com/IoTThinks/EasySkyMesh/wiki/PowerSaving) přináší úsporné funkce pro podporovaná zařízení.
- **YomaMesh:** úpravy podpory desky od **RadekCX** ([cncnet-info](https://github.com/cncnet-info)), včetně kalibrace rádia a nastavení desky.

Děkujeme autorům za jejich práci a přínos komunitě.

## ☕ Podpořte vývoj

Pokud vám MeshCore Czech pomáhá a chcete podpořit další vývoj, můžete přispět
na [Ko-fi](https://ko-fi.com/wamidev). Děkujeme!

## 📜 Původ a licence

Základ projektu: [meshcore-dev/MeshCore](https://github.com/meshcore-dev/MeshCore).
Původní MIT text a autorství jsou v [license.txt](license.txt).

---

## English

**[📦 Download firmware](https://github.com/mesh-cz/MeshCore-Czech/releases)** ·
**[🚀 Quick start](#quick-start-en)** ·
**[📖 CLI manual](CLI-manual.md#english)** ·
**[📊 CoreScope](#corescope-en)** ·
**[🧰 Tools](https://tools.meshcore.cz/)** ·
**[📝 Changelog](CHANGELOG.md#english)**

Community firmware for mesh-cz repeaters. MeshCore Czech is a fork of
[MeshCore](https://github.com/meshcore-dev/MeshCore), extended with features
for the Czech community in the Czech Republic.

### 💡 Why this fork?

**The goal of this fork is to make repeaters, particularly outdoor ones,
easier to run reliably and efficiently in the Czech community network.** It
gives repeater operators an overview of device health so they can identify
potential battery, charging, or winter operation issues early. It also offers
protection against excessive traffic and settings to suit operators' needs.

The project grows with the community and builds on the work of the MeshCore
authors and other contributors.

> [!WARNING]
> **OTA updates may leave the repeater unable to boot.**
> Even after **100% / Completed**, the repeater may fail to start and require flashing again over USB.
>
> - Prefer repeaters you can **physically access and recover using a cable**. Update inaccessible remote devices only when an on-site recovery option is available.
> - Before updating, **export and securely save a backup of the repeater configuration and identity**, if your application supports it. Also download the previously working firmware for your exact board for recovery.
> - To minimize nRF52 Bluetooth OTA problems, **use the recommended nRF Device Firmware Update settings below**: [DFU settings](#android-bluetooth-dfu-nrf52). A completed transfer does not replace checking LoRa operation and `ver`.

**Current release:** [v1.19.0.04](https://github.com/mesh-cz/MeshCore-Czech/releases/tag/v1.19.0.04).

<a id="quick-start-en"></a>

### 🚀 Quick start after flashing

1. Download and flash the file for your board from the
   [v1.19.0.04 release](https://github.com/mesh-cz/MeshCore-Czech/releases/tag/v1.19.0.04),
   or flash the firmware right from your browser with the community
   [Flasher](https://tools.meshcore.cz/flasher).
   Before nRF52 OTA, read the [Bluetooth DFU settings](#android-bluetooth-dfu-nrf52).
2. Log in as an **administrator** and check the version with `ver`.
3. Set the actual battery chemistry and number of series cells. Example for 1S Li-ion:

   ```text
   powersaving on
   cz.health battery liion
   cz.health battery.cells 1
   cz.health on
   cz.health sensors on
   cz.health config on
   ```

   The defaults are `auto` and one cell. See the [CLI manual](CLI-manual.md#english)
   for other battery types and settings.
4. **Wait about one minute for the first sample**, then you can try
   `cz.health send`. If rejected, check `cz.health check`. Manual sends are
   limited to once per four hours; rebooting during the wait starts it again.
   Data appears on [tools.meshcore.cz](https://tools.meshcore.cz/czhealth)
   and in CoreScope after a report is received.

### 💚 CzHealth and operational data

**CzHealth** provides an overview of repeater health. It helps operators spot
a weakening battery, unusual temperature or a repeater restart. It shares technical device information: measurements,
battery chemistry and cell count, uptime, restart reason and, once a day, short
traffic statistics (noise floor, airtime, packet counts). Configured
regions, firmware version and board type can be shared separately.

The repeater status from CzHealth reports is public on
[tools.meshcore.cz](https://tools.meshcore.cz/czhealth) in the **CzHealth** tab
(battery, temperature, power, restarts and radio traffic over the last 30 days,
with charts for each repeater), in [CoreScope](https://analyzer.meshcore.website/)
and on the community [map](https://mapa.meshcore.cz/).
Sharing is enabled by default and controlled by the operator: `cz.health off`
disables sampling and sensor reports; `cz.health config off` disables
configuration sharing. Use both commands to disable both parts.

### 🛡️ CzGuard – protection against excessive traffic

**CzGuard** helps protect the repeater from excessive traffic. Only the
repeater itself decides, by local rules; there is no central blocking since v1.18.0.03.
Inspect its status and activity with `cz.guard`, `cz.guard stats` and
`cz.guard list`. CzGuard status in the network is on
[tools.meshcore.cz](https://tools.meshcore.cz/czguard) in the **CzGuard** tab:
who is limited right now, why, and how to fix it. See the
[CLI manual](CLI-manual.md#english) for configuration details and
[What are CzHealth and CzGuard](CO-JE-CZGUARD-A-CZHEALTH.md#english-version).

### ⚡ Features

- **PowerSaving and RX power saving:** energy-saving modes depend on the board/radio;
  since v1.19.0.03 RXPS is off by default on repeaters.
- **CzGuard:** local automatic protection against excessive traffic. Inspect
  `cz.guard`, `cz.guard stats` and `cz.guard list`.
- **CzHealth:** voltage, temperature and available current/humidity history,
  battery chemistry, series cells, measurement sources, uptime and restart reason.
- **Repeater configuration:** home/default/flood regions in an extensible report;
  the board name is added when space permits.
- **CzWatchdog:** radio silence monitoring; on repeaters it is on with a
  30-minute limit since v1.19.0.02.
- **Radio updates (LDFU, nRF52):** `start ldfu ota` sends a repeater with the
  LDFU bootloader into an update, and an LDFU updater sends the firmware from
  within radio range. See [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu)
  and [LDFU](https://github.com/mesh-cz/LDFU).

### New in v1.19.0.04

- **LDFU – own token:** `start ldfu ota [MHz] [token]` takes a token the admin
  picks beforehand (16 hex digits). When the repeater's reply gets lost on the
  way, you already have the token. The LDFU page
  [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu) and the updater's
  page prepare the whole command with a random token.
- **LDFU 1.1.0:** bootloader and updater with a safer protocol (the token never
  goes on the air, the image is checked with SHA-256). **Update the updater to
  1.1.0 first, then the bootloaders** – an older updater does not see
  repeaters with bootloader 1.1.0. Updater 1.1.0 also has its own page over
  Wi-Fi.
- **CzHealth – voltage source (advanced):** `cz.health voltage auto|adc|ina`
  for special wiring, e.g. an INA on the solar panel and the battery on the
  board ADC. The default `auto` works as before.

### New in v1.19.0.03

- **Repeater login always gets through:** with CzGuard on, owners could not
  log in to their own repeater. CzGuard never limits login requests any more
  (`cz.guard login flood` is gone) and the login guard only watches: a
  correct password always logs in.
- **RXPS off:** every repeater switches RX power saving off once, at the
  first boot of this version. If you want it, switch it on again
  (`set radio.rxps on`).
- **Firmware updates over the radio – LDFU (nRF52):** `start ldfu ota [MHz]`
  restarts the repeater into the LDFU bootloader and an LDFU updater sends
  the firmware. Guide and files: [tools.meshcore.cz/ldfu](https://tools.meshcore.cz/ldfu).
  **YomaMesh:** the radio update is at your own discretion (the restart can
  turn into a Cold Boot; before the update run `reboot` and `powerlog`, go on
  only with **Soft Reset**).
- **Bluetooth DFU (`start ota`)** on the nRF52840 at +8 dBm, with RXPS off
  during the update.
- **Complete CzGuard reports** (up to 72 limited sources) and **sensors** for
  the Waveshare RP2040-LoRa; the INA226 is recognised by its chip ID.

### New in v1.19.0.02

- **RXPS fix:** a repeater with RX power saving (RXPS) on could stop
  transmitting for an hour or more. The bug is in v1.18.0.03 too, updating
  is recommended. [Fix details](fixes/RXPS-time-on-air.md#english).
- **Repeater defaults:** CzWatchdog on with a 30-minute limit, RXPS in the
  Conservative profile. Repeaters in service get them once, at the first
  boot of this version, even if they had other settings; RXPS that is off
  stays off. Enter other settings again after the update.
- Within an hour after a CONFIG message `cz.health send` says how long is
  left to wait.

### New in v1.19.0.01

- **Upstream MeshCore v1.19.0:** RadioLib 7.8.1, security fixes, a read-only
  password (`ro.password`), new GPS commands and new boards (Heltec MeshPocket
  V2, Heltec RC52, Wio Tracker L1 E-Ink, Raspberry Pi Pico 2 W).
- **CzHealth:** traffic statistics of busy repeaters no longer stop at 65,535;
  the settings report (CONFIG) goes out 1–2 hours after a firmware update or a
  board change, and `cz.health config send` sends it now.
- **Temperature:** the ESP32-S3 reads its chip temperature correctly, also
  below zero; the classic ESP32 uses only an external sensor. A broken sensor
  reading is not sent.
- **Battery:** YomaMesh has the default ADC multiplier 1.745; `set adc.multiplier`
  takes only 0 or 0.5–10, also with a decimal comma.
- `get bootloader.board` (nRF52) tells boards apart by their bootloader, e.g.
  XIAO and XIAO Sense.
- With `powersaving` on, the GPS wakes once a day, gets a fix, sets the clock
  and sleeps again.

### New in v1.18.0.03

- **CzHealth v5:** the overview is sent every **10–12 hours** and always carries the last 24 hours, so one
  lost report does not matter. Short traffic statistics are added once a day.
- Alarm (early report) also on **loss of external power**.
- `cz.health check` shows the report version `v5` and the result of the last send.
- **CzGuard without central blocking:** the Central Ban feature of the RC test
  versions has been removed completely, following the wishes of the community;
  only the local automatic rules decide.
  CzGuard reports are sent only when a ban starts or ends, and once a day.
- **Protection against password guessing:** repeated wrong passwords lock
  logins from that key for a while (settings `cz.guard login`); flood login
  requests above the limit are not forwarded for 12 hours. The CLI warns about
  the default admin password.
- **Replay protection** of administrator commands also holds across restarts.
- `region load` is cancelled after 60 s without a line and leaves regions unchanged.
- Fixes taken over from upstream MeshCore.

Release details: **[CHANGELOG](CHANGELOG.md#english)**.

### 📥 Firmware installation

Select the exact board file from
[Releases](https://github.com/mesh-cz/MeshCore-Czech/releases).

| Platform | Format |
|---|---|
| nRF52 | USB bootloader `.uf2` or Bluetooth DFU `.zip` |
| ESP32 — update | `…-upgrade.bin` |
| ESP32 — clean installation | `…-freshInstall-merged.bin`; erases all flash, including settings |
| RP2040 | `.uf2` |

You can also flash MeshCore Czech firmware right from your browser with the
community [Flasher](https://tools.meshcore.cz/flasher) (in testing): in Chrome
or Edge, even from an Android phone over a USB cable. The Flasher also checks
and sets up the repeater; see the
[Flasher help](https://tools.meshcore.cz/flasher/napoveda).
The official [MeshCore Flasher](https://flasher.meshcore.io/) can also be used
where applicable. The files actually attached to a release determine which
builds are available.

### Android Bluetooth DFU (nRF52)

**Check nRF Device Firmware Update settings before uploading:**

| Option | Value |
|---|---|
| Packets receipt notification | **ON** |
| Number of packets | **8** |
| Request high MTU | **OFF** |
| Disable resume | **ON** |
| Force scanning | **ON** |
| Prepare object delay | **0 ms** |

Run `start ota` on the repeater and select its exact ZIP. Unsuitable settings
may produce **Completed** without a working boot. Check LoRa and `ver` after
the update. These settings resolved the reported ProMicro and XIAO nRF52
issue without changing firmware. See the
[MeshCore guide](https://blog.meshcore.io/2026/04/02/nrf-ota-update).

<a id="corescope-en"></a>

### 📊 Finding data in CoreScope

Open [CoreScope](https://analyzer.meshcore.website/).

| Location | What to look for |
|---|---|
| **Nodes — list** | Czech flag before the stars identifies nodes with received CzHealth sensor reports; tooltip: “Komunitní FW MeshCore-Czech”. |
| **Nodes — repeater detail** | **MeshCore-Czech** above **Recent Adverts**: measurements, battery, sources, uptime, restart and 1/7/30/90-day charts. |
| **Same panel after CONFIG reception** | Home/default/flood regions, configuration timestamp and an incomplete-list indicator if needed. |
| **Map → Scope Config → FW MC Czech** | Filter for nodes with received CzHealth sensor reports; **All** restores all nodes. |

Flags and filtering depend on received data; they do not enumerate all flashed
devices.

### 🧪 Testing and reporting issues

Testers checked v1.19.0.04 (the same code as the test build
v1.19.0.04rc.1), including radio updates with LDFU and an own token. The
exception is YomaMesh (radio update only sometimes). This does not establish every board/sensor/wiring combination.

Found a problem? Open an [issue on GitHub](https://github.com/mesh-cz/MeshCore-Czech/issues).
Include board name, `ver`, update method, exact command and response in the
issue report. For CzHealth, include `cz.health check`, `cz.health check sensors`
and `cz.health check time`. Do not share passwords.

### 🤝 Acknowledgements and contributions

- **PowerSaving 18** by [IoTThinks / EasySkyMesh](https://github.com/IoTThinks/EasySkyMesh/wiki/PowerSaving) provides power-saving features for supported devices.
- **YomaMesh:** board support improvements by **RadekCX** ([cncnet-info](https://github.com/cncnet-info)), including radio calibration and board settings.

Thank you to the authors for their work and contributions to the community.

### ☕ Support the development

If MeshCore Czech helps you and you want to support further development, you can
chip in on [Ko-fi](https://ko-fi.com/wamidev). Thank you!

### 📜 Origin and license

Based on [meshcore-dev/MeshCore](https://github.com/meshcore-dev/MeshCore).
The original MIT notice and attribution are in [license.txt](license.txt).
