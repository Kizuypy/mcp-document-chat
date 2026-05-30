# 🤖 MCP Document Chat

<p align="center">
  <img src="https://img.shields.io/badge/Anthropic-Claude-D4A843?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-1.8.0-6B46C1?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FastMCP-Server-10B981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Concluído-22C55E?style=for-the-badge" />
</p>

<p align="center">
  Projeto desenvolvido durante o curso oficial da Anthropic: <strong>Introduction to Model Context Protocol</strong><br/>
  <a href="https://verify.skilljar.com/c/cjb5ijmdm8fy">🏆 Certificado de Conclusão</a> ·
  <a href="https://anthropic.skilljar.com/introduction-to-model-context-protocol">📚 Curso Original</a>
</p>

---

## 📋 Sobre o Projeto

Interface de chat via terminal que integra o **Claude (Anthropic)** com documentos via **Model Context Protocol (MCP)**. A IA consegue ler e editar documentos em tempo real através de ferramentas MCP, além de aceitar comandos e referências diretas a documentos.

Este projeto foi desenvolvido acompanhando o curso oficial da Anthropic, onde implementei o **servidor MCP** (`mcp_server.py`) e o **cliente MCP** (`mcp_client.py`). A infraestrutura de interface de linha de comando (`core/`) foi fornecida pelo curso.

---

## 🏗️ Arquitetura

```
MCP Document Chat
│
├── mcp_server.py        # Servidor MCP com tools, resources e prompts
├── mcp_client.py        # Cliente MCP para comunicação com o servidor
├── main.py              # Entry point da aplicação
│
└── core/
    ├── claude.py        # Integração com a API da Anthropic
    ├── chat.py          # Lógica base do chat
    ├── cli_chat.py      # Chat com suporte a comandos e recursos
    ├── cli.py           # Interface de linha de comando interativa
    └── tools.py         # Gerenciador de ferramentas MCP
```

### Fluxo de funcionamento

```
Usuário → CLI → CliChat → Claude API
                    ↕
              MCP Client → MCP Server → docs (ferramentas/recursos)
```

---

## ✨ Funcionalidades

### Tools (Ferramentas)
| Tool | Descrição |
|------|-----------|
| `read_doc_contents` | Lê o conteúdo de um documento pelo seu ID |
| `edit_document` | Edita um documento substituindo texto específico |

### Resources (Recursos)
| URI | Descrição |
|-----|-----------|
| `docs://documents` | Lista todos os IDs de documentos disponíveis |
| `docs://documents/{doc_id}` | Retorna o conteúdo de um documento específico |

### Prompts
| Prompt | Descrição |
|--------|-----------|
| `/format` | Reformata um documento para o padrão Markdown |

---

## 🚀 Como executar

### Pré-requisitos

- Python 3.10+
- Chave de API da Anthropic ([console.anthropic.com](https://console.anthropic.com))

### Instalação

```bash
# Clone o repositório
git clone https://github.com/Kizuypy/mcp-document-chat
cd mcp-document-chat

# Crie e ative o ambiente virtual
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/Mac

# Instale as dependências
pip install anthropic python-dotenv prompt-toolkit "mcp[cli]==1.8.0"
```

### Configuração

Crie um arquivo `.env` na raiz do projeto:

```env
CLAUDE_MODEL=claude-sonnet-4-5
ANTHROPIC_API_KEY=sua-chave-aqui
USE_UV=0
```

### Executando

```bash
python main.py
```

---

## 💬 Como usar

### Chat simples
```
> What is the report.pdf about?
```

### Referenciar documento com @
```
> Summarize @deposition.md for me
```

### Usar um prompt com /
```
> /format report.pdf
```

---

## 📄 Documentos disponíveis

| ID | Descrição |
|----|-----------|
| `deposition.md` | Depoimento de Angela Smith, P.E. |
| `report.pdf` | Relatório de torre condensadora de 20m |
| `financials.docx` | Orçamento e despesas do projeto |
| `outlook.pdf` | Projeção de performance futura do sistema |
| `plan.md` | Plano de implementação do projeto |
| `spec.txt` | Especificações técnicas do equipamento |

---

## 📚 O que aprendi

Este projeto foi desenvolvido durante o curso **Introduction to Model Context Protocol** da Anthropic, cobrindo:

- Conceito e arquitetura do MCP (Model Context Protocol)
- Criação de **MCP Servers** com FastMCP
- Definição de **Tools**, **Resources** e **Prompts**
- Implementação de **MCP Clients** para comunicação com servidores
- Uso do **MCP Inspector** para testar ferramentas
- Integração do MCP com a API do Claude

---

## 🛠️ Tecnologias

- [Python](https://python.org) — Linguagem principal
- [Anthropic SDK](https://github.com/anthropic/anthropic-sdk-python) — Integração com Claude
- [FastMCP](https://github.com/jlowin/fastmcp) — Framework para criar servidores MCP
- [prompt-toolkit](https://python-prompt-toolkit.readthedocs.io) — Interface de terminal interativa
- [pydantic](https://docs.pydantic.dev) — Validação de dados e Field
- [python-dotenv](https://github.com/theskumar/python-dotenv) — Variáveis de ambiente

---

## 📜 Créditos

- Curso e estrutura base: [Anthropic](https://anthropic.com)
- Certificado: [Introduction to Model Context Protocol](https://verify.skilljar.com/c/cjb5ijmdm8fy)
- Implementação do servidor e cliente MCP: **Vinicius Ferreira** (acompanhando o curso)

---

<p align="center">
  Feito com ☕ e muito aprendizado por <a href="https://github.com/Kizuypy">Kizuypy</a>
</p>
