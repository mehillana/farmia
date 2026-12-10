# 🏔️ Farmia — La Vall de la Dama

**Farmia** és una aventura alpina 3D per a navegador sobre un poble suspès sobre un mar de núvols. Guia la Batllessa entre tres barris, cuida l’hortet, comercia amb caravanes i pobles veïns, defensa la vall i decideix el destí de la Dama del cim.

👉 **[Juga a Farmia](https://mehillana.github.io/farmia/)**

## 🎮 Modes de joc

### 🏔️ Mode Clàssic

Aconsegueix que el poble prosperi sense perdre de vista els habitants i els recursos. Descobreix els camins de muntanya, conversa amb els veïns i ajuda la comunitat abans de dirigir-te al cim.

### 🩸 Mode Apocalíptic

Un mode més exigent inspirat en una dictadura de la Dama. Paga tributs diaris, conserva la resistència clandestina i supera les missions finals abans que l’obediència i els recursos de la vall s’esgotin.

## ✨ Mecàniques principals

- **Hortet i estacions:** sembra llavors, rega les parcel·les i collita cultius en les quatre estacions.
- **Clima i temps:** el vent, la pluja, la neu i la temperatura afecten el poble i els cultius.
- **Gestió del poble:** recull llenya i pedra, mantén el foc i construeix i millora les instal·lacions.
- **Veïns i professions:** conversa amb els habitants i assigna’ls a tasques com pagesia, mineria, caça, pastura o defensa.
- **Comerç i caravanes:** negocia amb altres poblacions i envia caravanes amb recursos i mercaderies.
- **Tres barris:** explora la Plaça, el Torrent i els Hortets, cadascun amb els seus establiments i serveis.
- **Defensa i combat:** protegeix les cases dels llops, bandits i altres criatures amb espasa, escut i habilitats especials.
- **Exploració alpina:** travessa ponts, cims nevats, coves, torrents i la vall fins al santuari de la Dama.
- **Progressió i construccions:** desbloqueja eines, armes, armadures, el molí, la torre de guaita i altres millores.
- **Dama del cim:** fa ofrenes a l’altar i accepta benediccions per aconseguir avantatges permanents.
- **Història i final:** completa el pròleg i els objectius principals per arribar a la batalla final. El mode infinit permet continuar després de la victòria.

## 🕹️ Controls

| Acció | Teclat |
|---|---|
| Mou-te | `WASD` o `Fletxes` |
| Córrer | `Shift` |
| Saltar | `Espai` |
| Interactuar | `E` |
| Espasa | `F` |
| Escut | `G` |
| Remolí | `X` |
| Esquiva | `R` |
| Tret | `T` |
| Curar | `Q` |
| Llavors | `1–6` |
| Càmera | `C` o `V` |
| Pausa | `P` |
| Silenciar | `M` |
| Amagar controls | `H` |

Amb el ratolí pots girar la càmera i fer zoom. La interfície també inclou un punt de navegació per presentar les accions disponibles.

## 💾 Partides

Les partides es desaven des del menú de pausa i es conserven al navegador mitjançant emmagatzematge local.

## 🛠️ Tecnologies i desenvolupament

Tot el projecte es troba principalment a [`index.html`](index.html):

- HTML5 i CSS3 per a la interfície i els panells.
- JavaScript per a la lògica del joc, la gestió de resources i el sistema de saves.
- [Three.js](https://threejs.org/) per al món i els personatges 3D.
- [Google Fonts](https://fonts.google.com/) per a les tipografies Google Sans i JetBrains Mono.
- Models, textures i paisatges generats proceduralment sense una necessitat obligatòria d’imatges externes.
- Disseny adaptat a ordinadors i dispositius mòbils.

### Executar localment

No cal compilar el projecte. Pots obrir `index.html` directament o iniciar un servidor HTTP:

```bash
python3 -m http.server 8000
```

A continuació, obre `http://localhost:8000` al navegador.

## 📄 Llicència

Aquest projecte està distribuït sota la llicència MIT. Consulta [`LICENSE`](LICENSE) per als termes complets.
