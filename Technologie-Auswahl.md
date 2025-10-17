## Auswahl an Technologien:

- PHP 🐘
- Python 🐍
- Ruby 💎
- Java ☕️
- C 🧩
- Flask

### Entscheidung – Vergleich geeigneter Programmiersprachen für die Berechnungslogik

**Bewertete Kriterien:**\
Zukunftssicherheit, Community-Support, Bekanntheit/Nutzungsgrad, aktueller Entwicklungsstatus, Einfachheit/Wartbarkeit, Integration mit Docker, Performance

---

### Technologie-Bewertung (Backend)

| Technologie | Zukunfts- sicherheit | Community- Support | Bekanntheit / Nutzungsgrad | Entwicklungs- status | Einfachheit / Wartbarkeit | Docker- Integration | Performance | Durchschnitt |
|-------------|:--------------------:|:------------------:|:--------------------------:|:--------------------:|:-------------------------:|:-------------------:|:-----------:|--------------|
| **Python** | ★★★★☆ | ★★★★★ | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★☆☆ | 4.3 |
| **Java** | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | ★★★☆☆ | ★★★★★ | ★★★★★ | 4.7 |
| **PHP** | ★★★☆☆ | ★★★★☆ | ★★★★☆ | ★★★☆☆ | ★★★☆☆ | ★★★★★ | ★★★☆☆ | 3.7 |
| **Ruby (on Rails)** | ★★★☆☆ | ★★★☆☆ | ★★☆☆☆ | ★★★☆☆ | ★★★☆☆ | ★★★★☆ | ★★★☆☆ | 3.3 |
| **C** | ★★★★★ | ★★★☆☆ | ★★★☆☆ | ★★☆☆☆ | ★★☆☆☆ | ★★★☆☆ | ★★★★★ | 3.6 |

---

## Fazit

Nach der gemeinsamen Bewertung der möglichen Programmiersprachen und Technologien ergibt sich ein deutliches Bild hinsichtlich ihrer Eignung für unser Projekt.\
Dabei wurden insbesondere die Kriterien **Zukunftssicherheit**, **Community-Support**, **Bekanntheit**, **Entwicklungsstatus**, **Einfachheit/Wartbarkeit**, **Integration mit Docker** und **Performance** betrachtet.

**Python** erweist sich hierbei als die **beste Gesamtwahl** für die Umsetzung unseres Projekts.\
Die Sprache bietet eine ausgezeichnete Kombination aus **Entwicklerfreundlichkeit, Stabilität, Flexibilität und Zukunftssicherheit**.\
Durch Frameworks wie **FastAPI** oder **Django** kann Python sowohl für moderne REST-APIs als auch für klassische Webanwendungen eingesetzt werden.\
Die saubere, gut lesbare Syntax ermöglicht es, dass auch größere Teams effizient zusammenarbeiten können.\
Zusätzlich steht eine breite Auswahl an Bibliotheken zur Verfügung – etwa für **Mathematik, Datenverarbeitung, API-Kommunikation** oder **Webentwicklung**.\
Ein weiterer Vorteil ist die sehr gute Integration in **Docker-Umgebungen**, wodurch Deployment und CI/CD-Prozesse einfach umsetzbar sind.\
Kleinere Schwächen zeigt Python in der reinen **Performance** (verglichen mit kompilierenden Sprachen wie Java oder C) sowie in der **Typisierung**, die optional bleibt.\
Für unser Projekt, das keine extrem hohen Latenzanforderungen hat, ist Python jedoch ideal.

**Java** bietet eine sehr robuste und leistungsfähige Grundlage für große, komplexe Systeme mit hohen Lastanforderungen.\
Es überzeugt durch **hohe Stabilität**, **exzellente Performance** und eine **lange Lebensdauer**.\
Allerdings ist die Integration in unser Frontend mit HTML/CSS aufwändiger und komplexer, und die Projektstruktur erfordert mehr Konfiguration und Fachwissen.\
Für Enterprise-Projekte ist Java hervorragend geeignet – für unser Team und die Zielsetzung jedoch **zu umfangreich und schwergewichtig**.

**PHP** ermöglicht einen schnellen Projektstart und einfache Webentwicklung, ist jedoch technologisch **nicht mehr zeitgemäß** und zeigt Schwächen in Wartbarkeit und Codequalität. Das Ökosystem ist zwar groß, aber stark fragmentiert. Für einfache Websites oder Content-Management-Systeme bleibt PHP geeignet, für moderne, strukturierte Anwendungen ist es **keine nachhaltige Option** mehr.

**Ruby on Rails** überzeugt durch seine **hohe Entwicklungsgeschwindigkeit** und klare Konventionen („Convention over Configuration“).\
Für MVPs oder Prototypen ist Ruby ideal, weil sich mit wenig Code sehr viel Funktionalität umsetzen lässt.\
Langfristig wird Rails jedoch durch ein **kleiner werdendes Ökosystem**, **eingeschränkte Performance** und **begrenzte Skalierbarkeit** zum Risiko. Die Wartung größerer Systeme kann ohne erfahrene Entwickler schnell unübersichtlich werden.

**C** bietet maximale Kontrolle und Geschwindigkeit, ist aber für unser Projekt **nicht geeignet**.\
Die Sprache ist sehr systemnah, erfordert manuelles Speichermanagement und ist damit wartungsintensiv und fehleranfällig.\
Sie eignet sich nur für spezielle, rechenintensive Aufgaben oder Bibliotheken, nicht aber als Haupttechnologie für Web- oder API-Backends.\
Ein sinnvoller Einsatz wäre lediglich als **native Erweiterung** für einzelne Berechnungsmodule, falls Performance in Python später zum Engpass werden sollte.

---

### Entscheidung für unser Projekt

Für die Umsetzung unseres Projekts – insbesondere für die **Berechnungslogik** und die **Webintegration** –\
wird **Python** als Hauptsprache eingesetzt.

Python bietet:

- Eine **klare, verständliche Syntax** und hohe Lesbarkeit des Codes
- Ein breites Angebot an **Bibliotheken** für Berechnungen, Datenverarbeitung und API-Entwicklung
- Eine aktive, große **Community**, die langfristigen Support und Stabilität gewährleistet
- Eine **einfache Integration in Docker** sowie ein modernes, modulares Ökosystem
- Die Möglichkeit, durch Frameworks wie **FastAPI** oder **Django** flexibel zwischen API-basierten und klassischen Webanwendungen zu wählen
- Eine gute **Erweiterbarkeit**, falls das Projekt in Zukunft wachsen oder neue Schnittstellen erhalten soll

Für die Berechnungslogik bietet Python dank Bibliotheken wie\
`math`, `decimal`, `numpy` und `pandas` eine robuste Grundlage für präzise und nachvollziehbare Berechnungen.\
Auch bei möglichen Erweiterungen – etwa der Integration eines webbasierten Frontends – bleibt Python flexibel:\
Eine Anbindung über eine REST-API oder die Einbettung per **iFrame** ist ohne großen Aufwand möglich.

Das **Frontend** wird mit **HTML, CSS und JavaScript** realisiert.\
Diese Technologien sind Standard, bieten langfristige Zukunftssicherheit und können bei Bedarf durch Frameworks wie **React** oder **Vue.js** erweitert werden.\
Das Frontend kann über eine Web-API mit dem Python-Backend kommunizieren oder direkt eingebettet werden.

**Java**, **PHP**, **Ruby** und **C** wurden als Alternativen bewertet,\
jedoch aufgrund von Komplexität, Wartungsaufwand, sinkender Relevanz oder fehlender Eignung für den Anwendungsfall ausgeschlossen.

---

### Endergebnis

> **Python (FastAPI / Django)** ist die empfohlene Haupttechnologie für das Backend und die Berechnungslogik.\
> **HTML, CSS und JavaScript** werden als Frontend-Technologien eingesetzt.\
> Damit steht ein **modernes, wartbares und erweiterbares Fundament** für die Projektentwicklung bereit,\
> das sowohl kurzfristig umsetzbar als auch langfristig zukunftssicher ist.