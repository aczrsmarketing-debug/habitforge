# ⚔️ HabitForge RPG

**Tu tracker de hábitos gamificado tipo RPG.**  
Construye hábitos de 90 días, sube de nivel, defiende tu HP y compite con amigos.

---

## 🚀 Instalación en GitHub Pages

### 1. Crear el repositorio
1. Ve a [github.com](https://github.com) y crea un **nuevo repositorio público**
2. Nómbralo como quieras, por ejemplo: `habitforge`

### 2. Subir los archivos
Sube **todos** estos archivos manteniendo la estructura de carpetas:
```
habitforge/
├── index.html        ← App principal
├── manifest.json     ← Configuración PWA
├── sw.js             ← Service Worker (offline + notificaciones)
└── icons/
    ├── icon-192.png  ← Ícono app
    └── icon-512.png  ← Ícono splash
```

### 3. Activar GitHub Pages
1. Ve a tu repositorio → **Settings** → **Pages**
2. En **Source**, selecciona `Deploy from a branch`
3. Selecciona la rama `main` y la carpeta `/ (root)`
4. Guarda y espera ~2 minutos

### 4. Tu URL será:
```
https://TU_USUARIO.github.io/habitforge/
```

---

## 📱 Instalar como app

### En iPhone / iPad (Safari)
1. Abre la URL en **Safari** (no Chrome ni Firefox)
2. Toca el botón **Compartir** (cuadro con flecha ↑)
3. Toca **"Añadir a pantalla de inicio"**
4. Toca **"Añadir"**

> ⚠️ iOS **solo permite instalar PWAs desde Safari**. No funciona desde Chrome/Firefox en iOS.

### En Android (Chrome)
1. Abre la URL en Chrome
2. Toca el menú (⋮) → **"Añadir a pantalla de inicio"**
3. O espera el banner automático de instalación

### En PC / Mac (Chrome/Edge)
- Aparecerá un ícono de instalación (⊕) en la barra de dirección

---

## 🎮 Cómo usar la app

### Sistema RPG
- **HP**: Pierdes HP si no completas tus tareas diarias
- **XP**: Ganas XP completando tareas → subes de nivel (1–99)
- **Ranking**: E → D → C → B → A → **S** (máximo)
- **Habilidades**: Salud, Mente y Vida suben según el tipo de misión

### Estructura de Misiones
```
SAGA DE HÁBITO (90 días)
└── Misión 1: Mes 1 — Fundación
│   ├── Tareas Diarias (constantes)
│   └── Retos Semanales
└── Misión 2: Mes 2 — Consistencia
└── Misión 3: Mes 3 — Identidad
```

### Reglas de oro
- Máximo **3 sagas activas** (1 Salud + 1 Mente + 1 Vida)
- Completa tareas diarias para ganar XP y HP
- Si fallas un día, pierdes HP
- Si tu HP llega a 0, pierdes XP

### Generar misiones con IA
1. Ve a la pestaña **IA**
2. (Opcional) Ingresa tu API Key de Claude o ChatGPT
3. Cuéntale qué hábito quieres construir
4. La IA generará tu Saga de 90 días completa

> **Sin API Key**: La app funciona con un generador offline inteligente.

### Personajes múltiples
- Ve a **Perfil** → **Añadir Personaje**
- Crea perfiles para hermanos, pareja o amigos
- Compite en el **Ranking** de la sección Stats

---

## 🔔 Notificaciones Push

La app envía notificaciones automáticas:
- **8:00 AM**: Resumen de misiones del día
- **6:00 PM**: Recordatorio si no has completado tus tareas

> Las notificaciones requieren que des permiso cuando la app lo solicite.  
> En iOS, las notificaciones push solo funcionan si la app está **instalada** en pantalla de inicio.

---

## 🔐 Login Biométrico

- **iOS**: Face ID / Touch ID via WebAuthn
- **Android**: Huella digital via WebAuthn
- Tus datos se guardan **solo en tu dispositivo** (localStorage)

---

## 🛠️ Integración con IA

### Claude (Anthropic)
1. Obtén tu API Key en [console.anthropic.com](https://console.anthropic.com)
2. Pégala en la sección IA de la app

### ChatGPT (OpenAI)  
1. Obtén tu API Key en [platform.openai.com](https://platform.openai.com)
2. Pégala en la sección IA de la app

> Las API Keys se guardan **solo localmente** en tu dispositivo. Nunca se envían a ningún servidor propio.

---

## 📊 Tabla de Niveles y Rangos

| Rango | XP Necesario | Nivel aprox. |
|-------|-------------|--------------|
| E     | 0 XP        | 1–5          |
| D     | 500 XP      | 6–20         |
| C     | 2,000 XP    | 21–40        |
| B     | 6,000 XP    | 41–60        |
| A     | 15,000 XP   | 61–80        |
| S     | 40,000 XP   | 81–99        |

**XP por acción:**
- ✅ Tarea diaria: +25 XP
- 🏆 Reto semanal: +60 XP  
- 🎯 Misión mensual completada: +500 XP

---

*HabitForge RPG — Forja tu destino, un hábito a la vez.*
