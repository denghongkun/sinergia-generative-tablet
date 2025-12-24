# 🧠 SinerGia - Generative Tablet

<div align="center">

[![Italiano](https://img.shields.io/badge/lang-Italiano-green.svg)](README.md)
[![English](https://img.shields.io/badge/lang-English-red.svg)](README_EN.md)
[![中文](https://img.shields.io/badge/lang-中文-blue.svg)](README_CN.md)

![SinerGia Banner](https://via.placeholder.com/1200x400/0f1923/00c8ff?text=SinerGia+-+Il+Tablet+che+Pensa+con+Te)

**Il primo tablet che è un'interfaccia fisica per dialogare con l'IA**  
*Hardware minimale + Intelligenza massimale*

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![CI Status](https://github.com/Artkill24/sinergia-generative-tablet/actions/workflows/ci.yml/badge.svg)](https://github.com/Artkill24/sinergia-generative-tablet/actions/workflows/ci.yml)
[![GitHub Stars](https://img.shields.io/github/stars/Artkill24/sinergia-generative-tablet?style=for-the-badge)](https://github.com/Artkill24/sinergia-generative-tablet/stargazers)
[![Contributors](https://img.shields.io/github/contributors/Artkill24/sinergia-generative-tablet?style=for-the-badge)](https://github.com/Artkill24/sinergia-generative-tablet/graphs/contributors)
[![Codespaces](https://img.shields.io/badge/Codespaces-Ready-blue?style=for-the-badge&logo=github)](https://codespaces.new/Artkill24/sinergia-generative-tablet)

[🚀 Prova in Codespaces](#-quick-start-con-codespaces) • [📖 Documentazione](docs/) • [🤝 Contribuisci](#-come-contribuire) • [💬 Discussioni](https://github.com/Artkill24/sinergia-generative-tablet/discussions)

</div>

---

## 🎬 Demo Rapida

<table>
<tr>
<td width="33%" align="center">
<img src="assets/screenshots/sketch_mode.png" alt="Sketch Mode"/>
<br><b>🎨 Sketch Mode</b><br>
<em>Disegna il pensiero, l'IA lo realizza</em>
</td>
<td width="33%" align="center">
<img src="assets/screenshots/world_mode.png" alt="World Mode"/>
<br><b>🌍 World Mode</b><br>
<em>Vedi l'invisibile con AR + IA</em>
</td>
<td width="33%" align="center">
<img src="assets/screenshots/dialogue_mode.png" alt="Dialogue Mode"/>
<br><b>💬 Dialogue Mode</b><br>
<em>Visualizza il processo mentale</em>
</td>
</tr>
</table>

## 🎯 Cos'è SinerGia?

SinerGia non è un tablet tradizionale. È un **partner cognitivo** che amplifica il tuo potenziale creativo attraverso l'IA generativa.

### 💡 Filosofia del Progetto
Hardware Minimale + Intelligenza Massimale = Potenziale Infinito

- 🧠 **Simbiotico**: Non sostituisce il pensiero umano, lo estende
- 🎨 **Generativo**: Crea contenuti dinamicamente in base al contesto
- 🌐 **Open Source**: Costruito dalla community, per la community

### ⚡ Features Chiave

<table>
<tr>
<td width="50%">

#### 🎨 Sketch Mode
- ✏️ **Sketch → CAD**: Trasforma schizzi in modelli 3D
- 📐 **Wireframe → Code**: Genera codice da diagrammi
- 🗺️ **MindMap → Progetto**: Struttura progetti automaticamente

</td>
<td width="50%">

#### 🌍 World Mode
- 🔧 **Manutenzione AR**: Analisi componenti in tempo reale
- 📚 **Apprendimento**: Anatomia, architettura, botanica
- 🏗️ **Progettazione**: Overlay progetti su spazi fisici

</td>
</tr>
<tr>
<td colspan="2">

#### 💬 Dialogue Mode
- 🧠 **Visualizzazione Pensiero**: Vedi il processo mentale dell'IA
- 🗺️ **Mappe Concettuali Live**: Generate dinamicamente
- 🔄 **Ragionamento Iterativo**: Collaborazione uomo-IA

</td>
</tr>
</table>

---

## 🚀 Quick Start con Codespaces

**Inizia a sviluppare in 30 secondi senza installare nulla!**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/Artkill24/sinergia-generative-tablet)

1. Clicca sul badge sopra  
2. Attendi il setup automatico (~2 minuti)  
3. Esegui:

```bash
python hardware_simulator/main.py
```

Il simulatore partirà in modalità headless. Per generare screenshot:

```bash
python generate_screenshots.py
```

### 💻 Setup Locale (Alternativo)

```bash
# 1. Clona il repository
git clone https://github.com/Artkill24/sinergia-generative-tablet.git
cd sinergia-generative-tablet

# 2. Crea ambiente virtuale
python -m venv sinergia-env
# Linux/Mac
source sinergia-env/bin/activate
# Windows (PowerShell)
sinergia-env\Scripts\Activate.ps1

# 3. Installa dipendenze
pip install -r requirements.txt

# 4. Avvia il simulatore
python hardware_simulator/main.py
```

### 🎮 Controlli Simulatore

| Tasto               | Azione                 |
|---------------------|------------------------|
| 1                   | 🎨 Sketch Mode         |
| 2                   | 🌍 World Mode          |
| 3                   | 💬 Dialogue Mode       |
| Click bordo sinistro| 🔄 Rotazione modalità  |
| Click bordo destro  | 🎯 Azione contestuale  |
| ESC                 | ❌ Esci                |

## 🏗️ Architettura del Progetto

```text
sinergia-generative-tablet/
├── 🎮 hardware_simulator/    # Simulatore PyGame
│   ├── main.py               # Entry point + UI
│   └── __init__.py
├── ⚙️ kernel/                # SinerGiaOS Core
│   ├── state_manager.py      # Gestione stato globale
│   ├── event_bus.py          # Sistema eventi
│   └── resource_manager.py   # Gestione risorse
├── 🧠 ai/                    # Modulo IA Generativa
│   ├── gemini_client.py      # Client Google Gemini
│   ├── prompt_engine.py      # Sistema prompt
│   └── context_manager.py    # Gestione contesto
├── 🎨 modes/                 # Modalità operative
│   ├── sketch_mode.py        # Logica Sketch
│   ├── world_mode.py         # Logica World/AR
│   └── dialogue_mode.py      # Logica Dialogue
├── 🌐 api/                   # Backend FastAPI
│   ├── server.py             # API REST
│   └── websocket.py          # Real-time WS
├── 📚 docs/                  # Documentazione
├── 🧪 tests/                 # Test suite
└── 🎨 assets/                # Risorse multimediali
    └── screenshots/          # Screenshot simulatore
```

## 🗺️ Roadmap di Sviluppo

<details>
<summary><b>✅ Fase 1: Prototipo Virtuale (0-3 mesi) - IN CORSO</b></summary>

- Simulatore base PyGame  
- Sistema di modalità  
- Struttura progetto  
- GitHub Codespaces integration  
- CI/CD pipeline  
- Integrazione API Gemini  
- Sketch recognition basico  
- World Mode simulato  
- Sistema di testing  

Obiettivo: Demo funzionante e convincente
</details>

<details>
<summary><b>🚧 Fase 2: MVP Funzionale (3-6 mesi)</b></summary>

- IA generativa completa  
- Sketch → 3D pipeline  
- AR tracking simulato  
- Dialogue con visualizzazione  
- API backend completo  
- Mobile companion app  

Obiettivo: Prodotto utilizzabile quotidianamente
</details>

<details>
<summary><b>🔮 Fase 3: Prototipo Fisico (6-12 mesi)</b></summary>

- Partnership hardware  
- Prototipo fisico v1  
- Testing con early adopters  
- Ottimizzazione performance  
- Campagna crowdfunding  

Obiettivo: Dal virtuale al fisico
</details>

<details>
<summary><b>🌟 Fase 4: Ecosistema (12-18 mesi)</b></summary>

- App marketplace  
- Plugin system  
- Community platform  
- Produzione di massa  
- Partnership educative  

Obiettivo: Ecosistema completo
</details>

## 📋 Roadmap Dettagliata

In arrivo.

## 🤝 Come Contribuire

Cerchiamo contributori appassionati! Ogni competenza è benvenuta.

### 🎯 Aree di Contribuzione

| Area            | Skills Richieste           | Difficoltà |
|-----------------|----------------------------|------------|
| 🎨 UI/UX Design | Figma, Design Systems      | 🟢 Easy    |
| 🧠 AI Integration | Python, OpenAI/Gemini APIs | 🟡 Medium  |
| 🎮 Simulatore   | PyGame, Computer Vision    | 🟡 Medium  |
| 📱 Mobile App   | React Native, Flutter      | 🟡 Medium  |
| 🌐 Backend      | FastAPI, WebSockets        | 🟠 Advanced|
| 🔧 Hardware     | Raspberry Pi, Arduino      | 🔴 Expert  |

### 🚀 Primi Passi

- 🍴 Fork il repository  
- 📥 Apri in Codespaces per setup immediato  
- 🔍 Leggi `CONTRIBUTING.md`  
- 🎯 Scegli una Good First Issue  
- 💻 Sviluppa la tua feature  
- 📤 Pull Request con descrizione dettagliata  

### 💬 Community

- 🐛 Bug? → Apri una Issue  
- 💡 Idea? → Feature Request  
- ❓ Domande? → Discussions  
- 🎓 Nuovo? → First-Time Contributors Guide  

## 🏆 Contributors

Grazie a tutti coloro che hanno contribuito! 🙏  
<a href="https://github.com/Artkill24/sinergia-generative-tablet/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Artkill24/sinergia-generative-tablet" />
</a>  
Vuoi apparire qui? Contribuisci ora!

## 📊 Project Stats

In arrivo.

## 📜 License

Distribuito con licenza MIT. Vedi `LICENSE` per dettagli completi.  
TL;DR: Puoi fare tutto quello che vuoi, basta citare il progetto originale! ❤️

## 📞 Contatti

- Apri una Issue  
- Partecipa alle Discussions  
- Invia una Pull Request  

<div align="center">

💡 Vision  
"SinerGia non è un prodotto, è un partner cognitivo che amplifica il potenziale umano attraverso la simbiosi uomo-IA"  
Made with 💙 by the SinerGia Community  
⬆ Torna su

</div>
