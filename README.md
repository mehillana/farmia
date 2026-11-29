# 🏔️ Farmia — La Vall de la Dama

**Farmia** és un videojoc alpí 3D per a navegador ambientat en un poble suspès sobre un mar de núvols. Cultiva l’hortet, explora la vall, comercia amb caravanes, defensa les cases i decideix quines ofrenes fer a la Dama del cim.

👉 **[Juga a Farmia](https://mehillana.github.io/farmia)**

## 🎮 Mecàniques principals

- **Hortet i estacions:** sembra les llavors, rega els bancals i collita cultius. El clima, la humitat i les quatre estacions afecten la producció.
- **Gestió del poble:** recull llenya i pedra, mantén el foc, construeix i millora les cases i gestiona els recursos disponibles.
- **Veïns i ocupacions:** assigna veïns a tasques i conversa amb els habitants per conèixer les seves necessitats.
- **Mercat i caravanes:** comercia amb recursos i negocia amb visitants exteriors.
- **Defensa:** protegeix les cases dels atacs de llops i bandits mitjançant combat i vigilància.
- **Exploració:** camina per les muntanyes, visita el mirador i la mina i descobreix llocs importants de la vall.
- **Dama del cim:** fes ofrenes a l’altar i accepta benediccions… o assumix-ne les conseqüències.
- **Progressió i final:** supera els objectius de la partida i desbloqueja noves construccions i possibilitats. Al final podràs continuar en mode infinit.

## 🕹️ Controls

| Acció | Control |
|---|---|
| Mou-te | `WASD` o fletxes |
| Córrer | `Shift` |
| Saltar | `Espai` |
| Interactuar | `E` |
| Atacar | `F` |
| Curar | `Q` |
| Seleccionar llavors | `1–6` |
| Alternar càmera | `C` |
| Pausa | `P` |
| Silenciar | `M` |
| Amagar controls | `H` |

Amb el ratolí també pots girar i acostar o allunyar la vista.

## 💾 Partides

El joc permet desar i continuar la partida des del menú de pausa. Els progrés i les configuracions es conserven al navegador mitjançant emmagatzematge local.

## 🛠️ Desenvolupament

Farmia és un videojoc íntegrament per al navegador. Tot el projecte es troba principalment a [`index.html`](index.html):

- HTML5 i CSS3 per a la interfície i els panells.
- JavaScript per a la lògica, les mecàniques i el sistema de partida.
- [Three.js](https://threejs.org/) per al món i els personatges 3D.
- [Google Fonts](https://fonts.google.com/) per a les tipografies Google Sans i JetBrains Mono.
- Textures, models, paisatge i efectes de so generats procedimentalment, sense necessitat d’imatges externes per a l’escenari.
- Disseny adaptat a ordinador i dispositius mòbils.

### Executar localment

No cal compilar el projecte. Obre `index.html` directament o serveix la carpeta amb qualsevol servidor HTTP:

```bash
python3 -m http.server 8000
```

A continuació, obre `http://localhost:8000` al navegador.

## 📄 Llicència

Aquest projecte està distribuït sota la llicència MIT. Consulta [`LICENSE`](LICENSE) per als termes complets.
