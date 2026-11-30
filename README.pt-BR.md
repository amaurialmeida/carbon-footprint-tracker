# 🌍 Carbon Footprint Tracker — Calculadora Interativa de Impacto Ambiental

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Ciência de dados aplicada — modelagem de impacto ambiental pessoal**
Atualizado em nov/2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pergunta do projeto

> "Um questionário curto de 5 perguntas sobre estilo de vida consegue produzir uma estimativa personalizada e significativa da pegada ambiental de alguém, e comunicá-la de forma mais intuitiva que uma planilha de números?"

**Resposta:** a ferramenta pontua cinco categorias do dia a dia (mobilidade, alimentação, moda, tecnologia, energia) e converte a pontuação em um perfil de impacto (CO₂, árvores, água, gelo, aquecimento) exibido em um globo 3D reativo. É uma estimativa **educativa e relativa**, não uma pegada de carbono medida (veja as limitações).

---

## 📊 Como funciona

| Componente | Detalhe |
|---|---|
| Categorias do questionário | 5 (mobilidade 1–6 pontos; as outras quatro 1–5) |
| Faixa de pontuação | 5–26 pontos |
| Perfis de impacto | 5 níveis: 5–8 · 9–12 · 13–17 · 18–22 · 23–26 (de "Guardião da Terra" 🟢 a "Crise Planetária" 🟣) |
| Métricas derivadas | CO₂/ano, árvores para compensar, gelo derretido, água, contribuição ao aquecimento |
| Saída | Painel em 10 idiomas + relatório em PDF + links de compartilhamento (X, LinkedIn, WhatsApp) |

---

## 🔵 Principais recursos

- **Pontuação personalizada** a partir de cinco hábitos: deslocamento, dieta, compras de roupas, troca de aparelhos e energia residencial.
- **Globo 3D reativo** cuja cor e cujos pontos por categoria mudam com as respostas.
- **Detalhamento multimétrica** e **gráfico por categoria**.
- **Comparação de cenários** da sua estimativa com a média global (4,8 t), um cenário "sustentável" (2,0 t) e um de alto consumo (8,5 t).
- **Recomendações por regras**, acionadas quando uma categoria passa de um limiar.
- **Relatório em PDF** e botões de compartilhamento.
- **10 idiomas nativos** (pt, en, it, es, fr, de, zh, ar RTL, el, af).

---

## 🔬 Metodologia

```
pontuação_total = soma das 5 respostas (5–26)
CO₂ (t/ano)  = pontuação_total × 0,8     → 4,0 a 20,8 t
Árvores      = CO₂ × 45
Gelo         = CO₂ × 3
Água (L)     = CO₂ × 2.000
Aquec. (°C)  = pontuação_total × 0,01
```
São coeficientes lineares ilustrativos para comparar usuários, não uma avaliação de ciclo de vida.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no app; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda. Todos os textos ficam em `translations.py`.

---

## ⚠️ Limitações conhecidas / Transparência

- **Não é uma calculadora de carbono validada.** CO₂ = pontuação × 0,8 é uma escala linear arbitrária; os números de "árvores", "gelo", "água" e "aquecimento" são múltiplos fixos dela, sem fonte indicada, portanto não são estimativas independentes.
- **Piso do resultado:** a menor pontuação possível (5) dá 4,0 t, então o usuário nunca chega ao cenário "sustentável" de 2,0 t exibido para comparação.
- **Os parâmetros de comparação são fixos no código** (4,8 / 2,0 / 8,5 t) e não são citados.
- **Questionário grosseiro por desenho:** cinco respostas não captam viagens aéreas, moradia, matriz elétrica local nem consumo em detalhe.
- **PDF e alfabetos não latinos:** o codificador do PDF é Latin-1; textos em chinês, árabe e grego (e alguns acentos) podem aparecer como "?" no PDF.
- **O globo 3D** carrega o Globe.gl e as texturas de um CDN público (unpkg); precisa de acesso à internet.
- **Nenhum dado é armazenado ou enviado;** as respostas ficam só na sessão do navegador.
- Um README anterior listava apenas PT/EN/ES; o app agora tem 10 idiomas.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Globe.gl / Three.js (WebGL, loaded from unpkg CDN) · Plotly · Pandas / NumPy · fpdf2 · custom dark CSS design system

---

## 📁 Estrutura do repositório

```
carbon-footprint-tracker/
├── app.py               # Quiz, scoring, dashboard, PDF export (10 languages)
├── translations.py      # All texts in 10 languages
├── globe_component.py   # Reactive 3D globe (Globe.gl / Three.js)
├── requirements.txt
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/carbon-footprint-tracker.git
cd carbon-footprint-tracker
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app](https://carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app/)

---

## 📚 Referências

- Coeficientes ilustrativos definidos pelo autor · Globe.gl / three-globe (unpkg) · referências públicas gerais de CO₂ per capita (não citadas no código).

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Projeto de portfólio
