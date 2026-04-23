# 🐉 MythoBeasts

> Un juego RPG web estilo Pokémon con criaturas mitológicas únicas, construido con HTML5 Canvas y JavaScript vanilla.

![Status](https://img.shields.io/badge/status-en%20desarrollo-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)

## 🎮 Descripción

MythoBeasts es un juego de rol por turnos donde exploras un mundo mitológico, combates y capturas criaturas únicas inspiradas en la mitología mundial. Cada criatura tiene tipos, habilidades y evoluciones propias.

### Características Principales
- 🗺️ **Exploración** — Mapa top-down basado en tiles con múltiples zonas
- ⚔️ **Batallas por Turnos** — Sistema completo con 12 tipos elementales
- 🔮 **Captura** — Sistema de esferas con fórmula de probabilidad
- 📈 **Progresión** — Niveles, experiencia y evolución de criaturas
- 📖 **Bestiario** — 25+ criaturas mitológicas para descubrir
- 🎨 **Sprites Procedurales** — Gráficos generados con Canvas API

## 🛠️ Tecnología

- **HTML5 Canvas** — Renderizado multi-capa
- **JavaScript Vanilla** — Sin frameworks ni dependencias
- **CSS3** — UI overlay con animaciones
- **Web Audio API** — Efectos de sonido
- **LocalStorage** — Sistema de guardado

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/Zinmortal/MythoBeasts.git

# Entrar al directorio
cd MythoBeasts

# Instalar servidor local
npm install

# Iniciar el juego
npx serve .
```

Luego abre `http://localhost:3000` en tu navegador.

## 🎮 Controles

| Tecla | Acción |
|-------|--------|
| ↑ ↓ ← → | Movimiento |
| Z / Enter | Confirmar / Interactuar |
| X / Escape | Cancelar / Menú |
| C | Abrir equipo |
| B | Abrir bestiario |

## 📁 Estructura del Proyecto

```
MythoBeasts/
├── index.html          # Punto de entrada
├── css/style.css       # Estilos UI
├── js/
│   ├── main.js         # Bootstrap
│   ├── engine/         # Motor del juego
│   ├── data/           # Datos de criaturas, items, mapas
│   ├── systems/        # Batalla, captura, evolución
│   ├── states/         # Estados del juego (FSM)
│   ├── entities/       # Jugador, criaturas, NPCs
│   ├── ui/             # Diálogos, HUD, menús
│   └── rendering/      # Sprites, animaciones, partículas
└── assets/             # Audio y recursos
```

## 🐾 Criaturas

### Sistema de Tipos (12 tipos)
🔥 Ignis • 💧 Aqua • 🌿 Sylva • ⚡ Voltis • 🌍 Terra • ❄️ Glacius  
🌀 Ventis • ☠️ Toxis • 🌑 Umbra • ✨ Lumen • 👻 Animis • ⚔️ Ferrum

### Rareza
- **Comunes** (8) — Fenrix, Drakomini, Aquilon, Floravix...
- **Poco comunes** (8) — Grifonix, Minotauras, Hydracoil...
- **Raros** (6) — Cerberox, Phoenixar, Krakenite...
- **Legendarios** (3) — Jörmundrix, Solarius, Lunáris

## 📜 Licencia

Este proyecto está bajo la licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Por favor abre un issue primero para discutir cambios grandes.

---

*Desarrollado con 🎮 por [Zinmortal](https://github.com/Zinmortal)*
