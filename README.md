# ML Template

Template para projetos de Machine Learning usando [uv](https://github.com/astral-sh/uv).

## 📋 Pré-requisitos

- Python 3.11+
- [uv](https://github.com/astral.sh/uv) instalado

## 🚀 Como usar

### 1. Clone o repositório

```bash
git clone https://github.com/renatorrocha/ml-template
cd ml-template
```

### 2. Crie o ambiente virtual

```bash
uv venv
```

### 3. Ative o ambiente virtual

```bash
# macOS/Linux
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### 4. Sincronize as dependências

```bash
uv sync
```

## 📁 Estrutura

```
ml-template/
├── data/           # Dados do projeto
├── src/            # Código fonte
    └── notebooks/      # Jupyter notebooks
├── pyproject.toml  # Configuração e dependências
└── uv.lock         # Lock file das dependências
```

## 🔧 Comandos úteis

```bash
# Adicionar nova dependência
uv add nome_da_dependencia

# Adicionar dependência de desenvolvimento
uv add --dev nome_da_dependencia

# Atualizar dependências
uv lock --upgrade
uv sync

# Remover dependência
uv remove nome_da_dependencia

# Listar dependências
uv tree
```

## 📚 Dependências principais

- **numpy**: Computação numérica
- **pandas**: Manipulação de dados
- **scikit-learn**: Machine Learning
- **matplotlib**: Visualização
- **jupyter**: Notebooks interativos

---

**Happy Coding! 🎉**
