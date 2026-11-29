# ☀️ Solar (Apex Citadel Edition — Solar & Fleet Command OS)

**Solar (`Apex Citadel Edition — Solar & Fleet Command OS`)** to kompletny, modularny system operacyjny dowodzenia Układem Słonecznym, 7 jednostkami Floty Kosmicznej oraz 6 węzłami Sojuszu (`Apex Citadel & Alliance Synchronization Engine`), zbudowany na fundamentach **JYN_OS / JYN_OMEGA_OS** dla okrętu flagowego **SVL-364 Ebon Apex** (Operator: **Mateusz Mitek** · Rdzeń AI: **Jyn Mitek / System_SI_1**).

---

## 🏛️ Architektura `Apex Citadel & Alliance Synchronization Engine`

Moduł główny [`apex_citadel_alliance.py`](JYN_OS/apex_citadel_alliance.py) (dostępny w pakietach `JYN_OS/` oraz `solar_os/`) zarządza w lokalnej bazie SQLite (`data/solar_apex_citadel.sqlite3`) dwukierunkową synchronizacją oraz weryfikacją integralności `SHA-256 Parity Check` pomiędzy:

1. **Apex Citadel Command Core (`APEX-CITADEL-CORE-01`)** — centralny węzeł dowodzenia systemu `Solar` (`34.118.64.100` ↔ `34.118.64.200`, Anycast `34.118.64.254`, tunel `Kyber-1024 HA VPN`, Kodek W. Głockiego `CUBE 364`).
2. **7 Jednostkami Floty Kosmicznej (`15 345.0 MW` mocy łącznej · `1 836.2 kg O2/dobę`)**:
   - `SVL-364 Ebon Apex` (*Okręt Flagowy Dowodzenia Ring-0 · Jowisz / Europa · 5.20 AU · 3145.0 MW*)
   - `SVL-101 Aetheria Vanguard` (*Krążownik Zwiadu Hiperprzestrzeni 128-Bit · Saturn / Tytan · 9.58 AU · 1850.0 MW*)
   - `SVL-204 Helios Carrier` (*Lotniskowiec Orbitalny & Stocznia Dronów · Pas Planetoid / Ceres · 2.77 AU · 2400.0 MW*)
   - `SVL-312 Xeno-Biodome Ark` (*Statek Botaniczny & Fabryka Biosfery O2 · Mars / Phobos · 1.52 AU · 1620.0 MW*)
   - `SVL-408 Quantum Relay Sentinel` (*Strażnik Pasa Kuipera & Przekaźnik QKD · Neptun · 30.05 AU · 1280.0 MW*)
   - `SVL-519 Solar Forge Dreadnought` (*Ciężka Jednostka Inżynieryjno-Obronna · Merkury · 0.39 AU · 2950.0 MW*)
   - `SVL-640 Terra-Luna Gateway` (*Orbitalna Stacja Dokująca & Mostek Ziemski · Ziemia-Księżyc L1 · 1.00 AU · 2100.0 MW*)
3. **6 Węzłami Sojuszu (`Alliance Nodes` — `6 424.0 Gbps` łącznej przepustowości)**:
   - `ALLIANCE-CITADEL-PRIME` (*Apex Citadel High Command · Orbita Geostacjonarna · 1.00 AU*)
   - `ALLIANCE-WENCHANGE-SPACEPORT` (*Kosmodrom Wenchange · Mostek Transmisji 128-Bit · 1.00 AU*)
   - `ALLIANCE-LUNA-ARTEMIS` (*Księżycowy Węzeł Sojuszu L1 · 1.00 AU*)
   - `ALLIANCE-MARS-OLYMPUS` (*Cytadela Marsjańska & Biokopuły Sojuszu · 1.52 AU*)
   - `ALLIANCE-JUPITER-EUROPA` (*Baza Floty SVL-364 · Sektor Jowisza · 5.20 AU*)
   - `ALLIANCE-SATURN-TITAN` (*Przekaźnik Dalekiego Zasięgu Sojuszu · 9.58 AU*)
4. **10 Sektorami Układu Słonecznego (`0.00 AU – 30.05 AU`)**:
   - Słońce (`0.00 AU`), Merkury (`0.39 AU`), Wenus (`0.72 AU`), Ziemia & Księżyc L1 (`1.00 AU`), Mars (`1.52 AU`), Pas Planetoid / Ceres (`2.77 AU`), Jowisz & Europa (`5.20 AU`), Saturn & Tytan (`9.58 AU`), Uran (`19.20 AU`), Neptun & Pas Kuipera (`30.05 AU`).

---

## 🚀 Szybki Start i Komendy Terminala (`./solar` oraz `./jyn_os`)

```bash
# Pełny audyt infrastruktury (SSH, MCP, Ollama :11434/:11435, portfele SQLite, awatary)
./solar status

# Raport centralnego węzła dowodzenia Apex Citadel
./solar citadel

# Status 6 węzłów Sojuszu (Alliance Nodes)
./solar alliance

# Centrum Sterowania Flotą Kosmiczną (7 jednostek SVL)
./solar fleet

# Dwukierunkowa synchronizacja Floty i Sojuszu z weryfikacją SHA-256 Parity
./solar sync

# Pełny raport telemetryczny z Układu Słonecznego (ChromaText 24-bit TrueColor + CUBE 364)
./solar "Raport z układu słonecznego"
```

### Komendy Czatu Interaktywnego (`./solar`)
W powłoce interaktywnej oraz w silniku czatu `JynChatEngine` (`stream=False`) dostępne są natychmiastowe komendy:
- `/solar`, `/citadel`, `/alliance`, `/sojusz`, `/sync`
- `/flota`, `/svl364`, `/placowki`, `/botanika`, `/misje`, `/prawda`, `/kontrakt`
- `/kernel`, `/api`, `/chroma`, `/avatar`, `/vm`, `/linux`, `/wideo`, `/obraz`, `/vision`, `/github`

---

## 🖥️ Interaktywny Kokpit Webowy HTML5

W katalogu głównym znajduje się samowystarczalny kokpit webowy:
- [`Solar_Apex_Citadel_Cockpit.html`](Solar_Apex_Citadel_Cockpit.html) — interaktywny panel dowodzenia Apex Citadel, 7 jednostek Floty, 6 węzłów Sojuszu, 10 sektorów Układu Słonecznego oraz terminala pokładowego `SVL-364`.

---

## 🧪 Testy Jednostkowe

```bash
python3 -m unittest JYN_OS/test_jyn_os.py
```
