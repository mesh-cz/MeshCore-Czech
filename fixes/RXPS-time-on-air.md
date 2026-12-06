# Oprava RXPS: doba vysílání bez dotazu na rádio

[EN — English version below](#english)

Opraveno ve **MeshCore Czech v1.19.0.02**. Popis je pro správce repeaterů
i pro vývojáře jiných firmwarů, kterých se může týkat stejná chyba.

## Příznaky

- Repeater se zapnutým úsporným příjmem (RXPS) na desítky minut až přes
  hodinu přestane vysílat. V některých hlášeních se zastavil i příjem.
- Pak se sám vzpamatuje, nebo pomůže až restart.
- Bez debuggeru to vypadá jako zamrzlé rádio: procesor běží, ale do sítě
  nic nejde.

## Koho se to týká

- Repeatery MeshCore Czech **v1.18.0.03, v1.19.0.01** a testovací verze RC,
  na kterých je RXPS zapnuté. U repeaterů je zapnuté od výroby.
- Jen rádia, která RXPS umí: **SX1262** a **LR1110**. Ostatní rádia
  přijímají nepřetržitě a chyba se jich netýká.
- Stejná chyba může být v jiných firmwarech, které používají RXPS
  s RadioLibem (viz
  [IoTThinks/EasySkyMesh#141](https://github.com/IoTThinks/EasySkyMesh/issues/141)).

## Příčina

Než repeater odešle paket, odhadne, jak dlouho bude vysílání trvat. Podle
toho hlídá rozpočet vysílacího času (duty cycle) a časový limit vysílání.

1. Odhad dělala funkce RadioLibu `getTimeOnAir()`. Ta se nejdřív zeptá
   rádia přes SPI, jaký typ paketu má nastavený.
2. S RXPS rádio mezi krátkými okny příjmu spí. Když dotaz přijde ve chvíli,
   kdy rádio spí, čtení selže. RadioLib (verze 7.8.1) pak u SX1262 místo doby
   vrátí kód chyby −20 (`RADIOLIB_ERR_WRONG_MODEM`). LR1110 se ptá podobně
   (na typ modemu) a chybu přehlíží.
3. Kód chyby se přečetl jako číslo bez znaménka: 4 294 967 276 µs, tedy
   odhad **zhruba 71,6 minuty** na jeden paket.
4. S takovým odhadem:
   - Repeater před vysíláním potřebuje v rozpočtu aspoň polovinu odhadu
     největšího paketu, tady asi 35,8 minuty. Při výchozím `af 1.0` je rozpočet nejvýš
     30 minut za hodinu, takže na to nikdy nestačí. Další vysílání se proto
     odloží o 11,6 až 71,6 minuty podle toho, kolik rozpočtu zbývá.
   - Každé další neúspěšné čtení vysílání znovu odloží.
   - Časový limit na dokončení vysílání se natáhne na 1,5 násobek odhadu,
     asi **107 minut**.

Chyba se projevuje náhodně, protože záleží na tom, jestli dotaz trefí chvíli,
kdy rádio spí. Proto ji šlo dlouho přehlédnout.

## Oprava

Doba vysílání se už nečte z rádia, ale **počítá se z nastavení LoRa**, které
firmware zná: SF, šířka pásma, kódovací poměr a délka preambule. Výpočet dělá
funkce RadioLibu `calculateTimeOnAir()`. Je to čistý výpočet bez komunikace
s rádiem, stejný, jaký RadioLib použije po přečtení typu paketu.

1. Při každém nastavení rádia (`setParams()`) prochází nastavení LoRa funkcí
   `calcMaxPacketMillis()`. Ta si ho teď uloží:

   ```cpp
   _toa_sf = sf;
   _toa_bw = bw;
   _toa_cr = cr;
   _toa_preamble = preambleSymbols;
   _toa_known = sf >= 5 && sf <= 12 && bw > 0 && cr >= 5 && cr <= 8;
   ```

2. Odhad doby vysílání se počítá z uložených hodnot:

   ```cpp
   uint32_t RadioLibWrapper::loraTimeOnAirUs(int len_bytes) const {
     DataRate_t dr = {};
     PacketConfig_t pc = {};
     dr.lora.spreadingFactor = _toa_sf;
     dr.lora.bandwidth = _toa_bw;
     dr.lora.codingRate = _toa_cr;      // 5..8, as RadioLib's getTimeOnAir() maps it
     pc.lora.preambleLength = _toa_preamble;
     pc.lora.implicitHeader = false;    // explicit header on every radio here
     pc.lora.crcEnabled = true;         // every radio here sets CRC
     // RadioLib's automatic LDRO: on from a 16 ms symbol
     pc.lora.ldrOptimize = (float)(1UL << _toa_sf) / _toa_bw >= 16.0f;
     return _radio->calculateTimeOnAir(RADIOLIB_MODEM_LORA, dr, pc, len_bytes);
   }

   uint32_t RadioLibWrapper::getEstAirtimeFor(int len_bytes) {
     if (_toa_known) return loraTimeOnAirUs(len_bytes) / 1000;
     // no setParams() yet, or a radio without calcMaxPacketMillis() (SX1276): no RXPS, chip awake
     return _radio->getTimeOnAir(len_bytes) / 1000;
   }
   ```

3. Stejný výpočet používá i `calcMaxPacketMillis()` pro délku největšího
   paketu, ze které se nastavují časy RXPS.

Rádia bez `calcMaxPacketMillis()` (SX1276) RXPS nemají, rádio u nich nespí
a čtení z rádia pro ně zůstalo beze změny.

## Jak poznat opravenou verzi a co dělat na starší

- Příkaz `ver` musí ukázat **v1.19.0.02** nebo novější.
- Na starší verzi chybě předejdete příkazem `set radio.rxps off` a restartem
  (`reboot`). Rádio pak přijímá nepřetržitě a odebírá víc proudu.
- Nejlepší je aktualizovat na v1.19.0.02.

## Ověření

Oprava prošla testovací verzí v1.19.0.02rc.1 na deskách Heltec V4,
XIAO nRF52, SenseCAP Solar P1 a AlbaMesh.

## Poděkování a licence

- Chybu popsal **jhuebert** v
  [IoTThinks/EasySkyMesh#141](https://github.com/IoTThinks/EasySkyMesh/issues/141)
  a opravil ve svém firmwaru
  [jhuebert/MeshCore v1.19.0-r1](https://github.com/jhuebert/MeshCore/releases/tag/v1.19.0-r1).
- Firmware MeshCore Czech vychází z [MeshCore](https://github.com/meshcore-dev/MeshCore)
  a je pod licencí MIT. Opravu může převzít kdokoli.

---

<a id="english"></a>

## English

**RXPS fix: time on air without asking the radio.** Fixed in **MeshCore Czech v1.19.0.02**. This note is for repeater operators
and for developers of other firmware that may have the same bug.

### Symptoms

- A repeater with RX power saving (RXPS) on stops transmitting for tens of
  minutes, up to more than an hour. In some reports reception stopped too.
- It then recovers on its own, or only a restart helps.
- Without a debugger it looks like a frozen radio: the MCU runs, but nothing
  goes out to the mesh.

### Who is affected

- MeshCore Czech repeaters on **v1.18.0.03, v1.19.0.01** and the RC test
  versions with RXPS on. It is on by default for repeaters.
- Only radios that support RXPS: **SX1262** and **LR1110**. Other radios
  receive continuously and are not affected.
- Other firmware that uses RXPS with RadioLib may have the same bug (see
  [IoTThinks/EasySkyMesh#141](https://github.com/IoTThinks/EasySkyMesh/issues/141)).

### Cause

Before sending a packet, the repeater estimates how long the transmission
will take. It uses the estimate for the airtime budget (duty cycle) and for
the transmit timeout.

1. The estimate came from RadioLib's `getTimeOnAir()`. It first asks the
   radio over SPI which packet type is set.
2. With RXPS the radio sleeps between short receive windows. When the query
   arrives while the radio sleeps, the read fails. RadioLib (version 7.8.1)
   then returns error code −20 (`RADIOLIB_ERR_WRONG_MODEM`) on the SX1262
   instead of a time. The LR1110 asks in a similar way (for the modem type)
   and ignores the error.
3. The error code was read as an unsigned number: 4,294,967,276 µs, an
   estimate of **about 71.6 minutes** for one packet.
4. With such an estimate:
   - Before sending, the repeater needs at least half the estimate for the
     largest packet in its budget, here about 35.8 minutes. With the default
     `af 1.0` the budget is at most 30 minutes per hour, so it is never enough. The
     next transmission is postponed by 11.6 to 71.6 minutes, depending on
     how much budget is left.
   - Every further failed read postpones it again.
   - The transmit completion timeout becomes 1.5 times the estimate, about
     **107 minutes**.

The bug shows up at random, because it depends on whether the query hits a
moment when the radio sleeps. That is why it went unnoticed for a long time.

### Fix

The time on air is no longer read from the radio. It is **calculated from
the LoRa settings** the firmware already knows: SF, bandwidth, coding rate
and preamble length. RadioLib's `calculateTimeOnAir()` does the calculation.
It is pure math without talking to the radio, the same calculation RadioLib
uses after reading the packet type.

1. Every radio setup (`setParams()`) passes the LoRa settings through
   `calcMaxPacketMillis()`, which now saves them (code above, step 1).
2. The time-on-air estimate is calculated from the saved values (code above,
   step 2: `loraTimeOnAirUs()` and `getEstAirtimeFor()`).
3. `calcMaxPacketMillis()` uses the same calculation for the largest packet,
   from which the RXPS timing is set.

Radios without `calcMaxPacketMillis()` (SX1276) have no RXPS, their radio
does not sleep, and reading from the radio stays unchanged for them.

### How to tell the fixed version, and what to do on an older one

- `ver` must show **v1.19.0.02** or later.
- On an older version you avoid the bug with `set radio.rxps off` and a
  restart (`reboot`). The radio then receives continuously and draws more
  current.
- Updating to v1.19.0.02 is the best option.

### Validation

The fix went through the test version v1.19.0.02rc.1 on Heltec V4,
XIAO nRF52, SenseCAP Solar P1 and AlbaMesh.

### Credits and license

- The bug was reported by **jhuebert** in
  [IoTThinks/EasySkyMesh#141](https://github.com/IoTThinks/EasySkyMesh/issues/141)
  and fixed in their firmware
  [jhuebert/MeshCore v1.19.0-r1](https://github.com/jhuebert/MeshCore/releases/tag/v1.19.0-r1).
- MeshCore Czech firmware is based on [MeshCore](https://github.com/meshcore-dev/MeshCore)
  and is under the MIT license. Anyone may take over the fix.
