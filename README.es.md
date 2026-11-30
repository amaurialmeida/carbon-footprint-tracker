# 🌍 Carbon Footprint Tracker — Calculadora Interactiva de Impacto Ambiental

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Ciencia de datos aplicada — modelado del impacto ambiental personal**
Actualizado en nov. 2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pregunta del proyecto

> "¿Puede un cuestionario corto de 5 preguntas sobre estilo de vida producir una estimación personalizada y significativa de la huella ambiental de alguien, y comunicarla de forma más intuitiva que una hoja de cálculo de números?"

**Respuesta:** la herramienta puntúa cinco categorías cotidianas (movilidad, alimentación, moda, tecnología, energía) y convierte la puntuación en un perfil de impacto (CO₂, árboles, agua, hielo, calentamiento) mostrado en un globo 3D reactivo. Es una estimación **educativa y relativa**, no una huella de carbono medida (ver limitaciones).

---

## 📊 Cómo funciona

| Componente | Detalle |
|---|---|
| Categorías del cuestionario | 5 (movilidad 1–6 puntos; las otras cuatro 1–5) |
| Rango de puntuación | 5–26 puntos |
| Perfiles de impacto | 5 niveles: 5–8 · 9–12 · 13–17 · 18–22 · 23–26 (de "Guardián de la Tierra" 🟢 a "Crisis Planetaria" 🟣) |
| Métricas derivadas | CO₂/año, árboles para compensar, hielo derretido, agua, contribución al calentamiento |
| Salida | Tablero en 10 idiomas + informe en PDF + enlaces para compartir (X, LinkedIn, WhatsApp) |

---

## 🔵 Características principales

- **Puntuación personalizada** a partir de cinco hábitos: desplazamiento, dieta, compras de ropa, cambio de dispositivos y energía del hogar.
- **Globo 3D reactivo** cuyo color y cuyos puntos por categoría cambian con las respuestas.
- **Desglose multimétrico** y **gráfico por categoría**.
- **Comparación de escenarios** de tu estimación con el promedio global (4,8 t), un escenario "sostenible" (2,0 t) y uno de alto consumo (8,5 t).
- **Recomendaciones por reglas**, activadas cuando una categoría supera un umbral.
- **Informe en PDF** y botones para compartir.
- **10 idiomas nativos** (pt, en, it, es, fr, de, zh, ar RTL, el, af).

---

## 🔬 Metodología

```
puntuación_total = suma de las 5 respuestas (5–26)
CO₂ (t/año)  = puntuación_total × 0,8    → 4,0 a 20,8 t
Árboles      = CO₂ × 45
Hielo        = CO₂ × 3
Agua (L)     = CO₂ × 2.000
Calent. (°C) = puntuación_total × 0,01
```
Son coeficientes lineales ilustrativos para comparar usuarios, no una evaluación de ciclo de vida.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma en la app; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda. Todos los textos están en `translations.py`.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **No es una calculadora de carbono validada.** CO₂ = puntuación × 0,8 es una escala lineal arbitraria; las cifras de "árboles", "hielo", "agua" y "calentamiento" son múltiplos fijos de ella, sin fuente indicada, por lo que no son estimaciones independientes.
- **Piso del resultado:** la menor puntuación posible (5) da 4,0 t, así que el usuario nunca llega al escenario "sostenible" de 2,0 t mostrado como comparación.
- **Los parámetros de comparación están fijos en el código** (4,8 / 2,0 / 8,5 t) y no se citan.
- **Cuestionario grueso por diseño:** cinco respuestas no captan viajes aéreos, vivienda, matriz eléctrica local ni consumo en detalle.
- **PDF y alfabetos no latinos:** el codificador del PDF es Latin-1; textos en chino, árabe y griego (y algunos acentos) pueden aparecer como "?" en el PDF.
- **El globo 3D** carga Globe.gl y las texturas desde un CDN público (unpkg); necesita acceso a internet.
- **No se almacena ni envía ningún dato;** las respuestas quedan solo en la sesión del navegador.
- Un README anterior listaba solo PT/EN/ES; la app ahora tiene 10 idiomas.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Globe.gl / Three.js (WebGL, loaded from unpkg CDN) · Plotly · Pandas / NumPy · fpdf2 · custom dark CSS design system

---

## 📁 Estructura del repositorio

```
carbon-footprint-tracker/
├── app.py               # Quiz, scoring, dashboard, PDF export (10 languages)
├── translations.py      # All texts in 10 languages
├── globe_component.py   # Reactive 3D globe (Globe.gl / Three.js)
├── requirements.txt
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/carbon-footprint-tracker.git
cd carbon-footprint-tracker
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app](https://carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app/)

---

## 📚 Referencias

- Coeficientes ilustrativos definidos por el autor · Globe.gl / three-globe (unpkg) · referencias públicas generales de CO₂ per cápita (no citadas en el código).

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Proyecto de portafolio
