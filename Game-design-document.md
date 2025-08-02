# Game Design Document

## Naslovna stranica
**Naslov igre:** Zombie Apocalypse Survivor  
**Datum:** 2.8.2025.
**Inačica:** 1.0  
**Autor:** Domagoj Lovošević

## Sadržaj
- [Pregled igre](#pregled-igre)
- [Osnove igranja](#osnove-igranja)
- [Svijet i atmosfera](#svijet-i-atmosfera)
- [Vizualni identitet](#vizualni-identitet)
- [Audio design](#audio-design)
- [Tehnička specifikacija](#tehnička-specifikacija)
- [Razvoj i implementacija](#razvoj-i-implementacija)

---

## Pregled igre
**Koncept:**  
Dead Zone je post-apokaliptična survival shooter igra koja koristi Mode7 rendering tehniku za stvaranje prividne 3D perspektive. Igrač se bori za preživljavanje u svijetu preplavljenom zombijima kroz beskonačne valove neprijatelja.

**Ključne značajke:**
- Mode7 grafika inspirirana SNES erom  
- Post-apokaliptična atmosfera  
- Realistična oružja
- Dinamički sustav preživljavanja  

---

## Osnove igranja
### Osnovne mehanike
**Upravljanje:** WASD za kretanje, Space za pucanje, ESC za izlaz  

**Oružja:**
- **Glock** – Precizni pištolj, sporiji tempo pucanja, veća šteta  
- **Uzi** – Automatska puška, brži tempo, manja šteta po metku  

### Sustav preživljavanja
- Igra se vodi kroz dane (wave-ove)  
- Svaki dan donosi više i jačih zombija  
- Cilj je preživjeti što duže moguće  

### Powerup sustav
- **Zdravlje** – Obnavlja životne bodove  
- **Brzina** – Privremeno povećava brzinu kretanja  
- **Oružje** – Privremeni pristup boljim oružjima  

### Neprijatelji
- **Obični zombiji** – Standardni protivnici  
- **Brute zombiji** – Sporiji ali jači, više zdravlja  
- **Runner zombiji** – Brzi, eksplozivni pri kontaktu  

### Progresija
- Svaki novi dan povećava broj zombija  
- Okruženje se mijenja kroz dane (različite teksture)  
- Rezultat se temelji na broju preživljelih dana i uništenih zombija  

---

## Svijet i atmosfera
**Narativ:**  
Svijet je zahvaćen zombie apokalipsom. Igrač je jedan od rijetkih preživjelih koji se bori dan za danom protiv sve većih horda zombija. Svaki dan je borba za život, svaki preživljeni dan je pobjeda.

**Okruženja po danima:**
- Dani 1-3: Pustinjski krajolici s pjeskom  
- Dani 4-6: Zagađen okoliš s vulkanskim pepelom  
- Dani 7-9: Radioaktivne zone  
- Dani 10+: Industrijski kompleksi, ledena prostranstva, močvare  


---

## Vizualni identitet
**Grafički stil:**
- Mode7 perspektiva – Pseudo-3D prikaz koji stvara dubinu  
- Post-apokaliptična paleta – Zagašene boje, hrđa, pustoš  

**Vizualni efekti:**
- Muzzle flash – Različit za svako oružje (bijeli za Glock, žuti za Uzi)  
- Hit efekti – Zombiji bljeskaju bijelo kada su pogođeni  
- Damage numbers – Plutajući brojevi štete  
- Wave transitions – Žuti flash između dana  
- Različite boje metaka – Žuti za Glock, narančasti za Uzi  

**UI design:**
- Crosshair – Jednostavan bijeli križ u centru  
- Panel informacija – Prikazuje dan i broj zombija  
- Zdravstvena traka – Animirana traka zdravlja  
- Oružje UI – Prikazuje trenutno oružje s frameom  

---

## Audio design
**Zvučni efekti:**
- **Oružja:**  
  - Desert Eagle zvuk za Glock – Snažan, precizan zvuk  
  - Machine gun zvuk za Uzi – Brz, automatski zvuk  
- **Ostali efekti:**  
  - Eksplozije zombija  
  - Prikupljanje powerupova  
  - Zvukovi pogotka  
  - Ambient zvukovi apokalipse  

**Glazba:**
- Glavni meni – Atmosferična tema  
- In-game – Napeta, ritmična pozadinska glazba  
- Level up – Kratki zvuk napretka između dana  

---

## Tehnička specifikacija
**Engine i alati:**
- Python 3.11+ – Glavni programski jezik  
- Pygame – Grafička i audio biblioteka  
- NumPy – Matematičke operacije za Mode7  
- Custom Mode7 renderer – Vlastiti sustav za pseudo-3D  

**Arhitektura:**
- Apply to engine.py  
- Mode7  

**Performanse:**
- Cilj FPS: 60  
- Optimizacija: Učinkovito upravljanje objektima, pygame optimizacije  
- Kompatibilnost: Windows, macOS, Linux  

**Sistemski zahtjevi:**  
**Minimalni:**
- OS: Windows 7/macOS/Linux  
- RAM: 1GB  
- CPU: Dual-core 1.5GHz  
- Python 3.8+  

---


**Distribucija:**
- Free-to-play model  
- Open source – dostupno na GitHub-u  
- Cross-platform – Windows/macOS/Linux podrška  
- Standalone executable – PyInstaller paket  
