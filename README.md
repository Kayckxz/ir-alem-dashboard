# 🌾 Ir Além — Dashboard Agrícola Interativo

**Projeto acadêmico FIAP** — Visualização interativa de dados agrícolas coletados em fases anteriores do projeto, focando em variáveis de solo (umidade, pH, fósforo, potássio) e produtividade para as culturas de Soja, Milho e Café.

---

## 📋 Sobre o Projeto

Este dashboard foi desenvolvido como parte do projeto **"Ir Além"** da FIAP, com o objetivo de visualizar e analisar dados agrícolas de forma interativa. O sistema permite:

- **Filtros interativos** por cultura, região, período e tipo de solo
- **Gráfico de linha** — Variação da umidade do solo ao longo do tempo
- **Gráfico de barras** — Comparação de pH médio por tipo de solo
- **Gráfico de dispersão** — Relação entre Fósforo/Potássio e produtividade
- **Mapa de calor** — Produtividade média por região e cultura
- **Tabela interativa** com dados brutos filtrados e opção de download

### Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python 3.10+ | Linguagem principal |
| Streamlit | Framework para o dashboard web |
| Plotly | Gráficos interativos |
| Pandas | Manipulação de dados |
| NumPy | Geração de dados simulados |

---

## 🚀 Como Instalar e Rodar

### Pré-requisitos

- Python 3.10 ou superior instalado
- pip (gerenciador de pacotes Python)

### Passo a Passo

1. **Clone ou baixe o repositório:**
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd ir-alem-dashboard
   ```

2. **Crie um ambiente virtual (recomendado):**
   ```bash
   python -m venv venv
   # No macOS/Linux:
   source venv/bin/activate
   # No Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o dashboard:**
   ```bash
   streamlit run app.py
   ```

5. **Acesse no navegador:**
   O Streamlit abrirá automaticamente em `http://localhost:8501`

---

## 📁 Estrutura de Arquivos

```
ir-alem-dashboard/
├── app.py              # Dashboard principal (Streamlit)
├── dados.py            # Módulo de geração de dados simulados
├── requirements.txt    # Dependências do projeto
└── README.md           # Este arquivo
```

---

## 📸 Como Capturar Prints da Interface

Para incluir screenshots no relatório ou apresentação:

### Método 1 — Print Screen do Sistema
1. Execute o dashboard com `streamlit run app.py`
2. Navegue pelas diferentes seções
3. Use os atalhos do sistema:
   - **macOS:** `Cmd + Shift + 4` (selecionar área) ou `Cmd + Shift + 3` (tela inteira)
   - **Windows:** `Win + Shift + S` (Ferramenta de Recorte)
   - **Linux:** `PrtSc` ou `Shift + PrtSc`

### Método 2 — DevTools do Navegador
1. Pressione `F12` para abrir as ferramentas de desenvolvedor
2. Clique no ícone de dispositivo (📱) para simular resoluções
3. Use `Ctrl + Shift + P` → "Capture full size screenshot"

### Prints Recomendados para o Relatório
1. **Visão geral** — Dashboard completo com todos os gráficos
2. **Filtros ativos** — Sidebar com filtros selecionados
3. **Gráfico de umidade** — Variação temporal por cultura
4. **Gráfico de pH** — Comparação por tipo de solo
5. **Gráfico de dispersão P/K** — Com linhas de tendência
6. **Tabela de dados** — Dados brutos filtrados

---

## 📊 Dados Utilizados

Os dados são **simulados** pelo módulo `dados.py`, mas seguem parâmetros realistas baseados em:

- Faixas de pH típicas para Latossolo, Argissolo, etc.
- Níveis de fósforo e potássio comuns em lavouras brasileiras
- Variação sazonal de umidade e precipitação
- Produtividades médias de soja, milho e café no Brasil

**Total:** 1.500 registros | **Período:** Jan/2024 a Dez/2025

---

## 🎥 Link do Vídeo de Apresentação

> ⚠️ **Insira aqui o link do vídeo de apresentação do projeto:**
>
> `[INSERIR LINK DO VÍDEO AQUI]`

---

## 👥 Equipe

| Nome | RM |
|---|---|
| *(inserir nome)* | *(inserir RM)* |

---

## 📄 Licença

Projeto acadêmico — FIAP © 2025
