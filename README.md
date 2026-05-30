<div align="center">

<img src="https://img.shields.io/badge/Claude-Anthropic-D4A843?style=for-the-badge&logo=anthropic&logoColor=white&labelColor=1a1a2e" />

# 🤖 MCP Document Chat

> *Dê mãos ao Claude — conecte IA a documentos reais com Model Context Protocol*

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-1.8.0-6B46C1?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMSAxNXYtNEg3bDUtOXY0aDRsLTUgOXoiLz48L3N2Zz4=" />
  <img src="https://img.shields.io/badge/FastMCP-Server-10B981?style=flat-square" />
  <img src="https://img.shields.io/badge/Anthropic_SDK-latest-D4A843?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Concluído_✓-22C55E?style=flat-square" />
</p>

<p>
  <a href="https://verify.skilljar.com/c/cjb5ijmdm8fy">🏆 Certificado de Conclusão</a> ·
  <a href="https://anthropic.skilljar.com/introduction-to-model-context-protocol">📚 Curso Oficial Anthropic</a> ·
  <a href="https://github.com/Kizuypy">👤 Meu GitHub</a>
</p>

</div>

---

## 💡 O que é MCP?

> **Model Context Protocol (MCP)** é um protocolo open-source criado pela **Anthropic** que funciona como uma **ponte entre IAs e o mundo real**.

Por padrão, uma IA como o Claude só sabe conversar — ela não consegue ler arquivos, acessar bancos de dados, chamar APIs externas ou modificar documentos. O MCP resolve isso.

Pensa assim: se a IA é um cérebro, o MCP é o sistema nervoso que conecta esse cérebro a mãos, olhos e ouvidos.

```
Sem MCP:   Usuário ──► IA ──► Resposta  (só texto)

Com MCP:   Usuário ──► IA ──► MCP Server ──► Arquivos / APIs / Banco de dados
                         ◄────────────────── Resultado real
```

### Por que isso importa?

O MCP está sendo adotado por ferramentas como **VS Code**, **Cursor**, **Zed** e dezenas de outros produtos. Saber construir servidores MCP é uma das habilidades mais relevantes do momento para quem trabalha com IA.

---

## 📋 Sobre este projeto

Interface de **chat via terminal** que conecta o **Claude** a um conjunto de documentos usando MCP. O Claude consegue ler, editar e reformatar documentos em tempo real — sem que o usuário precise escrever código.

Este projeto foi desenvolvido durante o curso oficial **Introduction to Model Context Protocol** da Anthropic. Implementei o **servidor MCP** e o **cliente MCP** — o restante da infraestrutura de terminal foi fornecida pelo curso.

### O que o Claude consegue fazer aqui?

| Ação | Como funciona |
|------|---------------|
| Ler um documento | Claude chama a tool `read_doc_contents` automaticamente |
| Editar um trecho | Claude usa a tool `edit_document` com o texto exato |
| Listar documentos | Claude acessa o resource `docs://documents` |
| Reformatar em Markdown | Claude executa o prompt `/format` |

---

## 🏗️ Arquitetura

```
mcp-document-chat/
│
├── mcp_server.py     ← Servidor MCP (tools, resources, prompts)
├── mcp_client.py     ← Cliente que se comunica com o servidor
├── main.py           ← Entry point
│
└── core/             ← Infraestrutura do curso
    ├── claude.py     ← Integração com a API da Anthropic
    ├── chat.py       ← Lógica base do chat
    ├── cli_chat.py   ← Chat com suporte a @ e /comandos
    ├── cli.py        ← Interface de terminal interativa
    └── tools.py      ← Gerenciador de ferramentas MCP
```

### Fluxo completo

```
Você digita: "What is @report.pdf about?"
      │
      ▼
   CLI (prompt-toolkit)
      │
      ▼
   CliChat → monta o prompt com contexto
      │
      ▼
   Claude API ← recebe o prompt + lista de tools disponíveis
      │
      ▼  (Claude decide usar read_doc_contents)
   MCP Client → chama o MCP Server
      │
      ▼
   MCP Server executa read_document("report.pdf")
      │
      ▼
   Retorna: "The report details the state of a 20m condenser tower."
      │
      ▼
   Claude usa o conteúdo e responde você
```

---

## ✨ O que foi implementado

### 🔧 Tools — ações que a IA executa

| Tool | Descrição |
|------|-----------|
| `read_doc_contents` | Lê o conteúdo de um documento pelo ID |
| `edit_document` | Substitui um trecho específico do documento |

### 📦 Resources — dados que a IA consulta

| URI | Descrição |
|-----|-----------|
| `docs://documents` | Lista todos os documentos disponíveis |
| `docs://documents/{doc_id}` | Conteúdo de um documento específico |

### 💬 Prompts — instruções pré-definidas

| Comando | Descrição |
|---------|-----------|
| `/format <doc_id>` | Reformata o documento em Markdown com headers, listas e tabelas |

---

## 🚀 Como executar

### Pré-requisitos

- Python 3.10+
- Chave de API da Anthropic → [console.anthropic.com](https://console.anthropic.com)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/Kizuypy/mcp-document-chat.git
cd mcp-document-chat

# Crie e ative o ambiente virtual
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux/Mac

# Instale as dependências
pip install anthropic python-dotenv prompt-toolkit "mcp[cli]==1.8.0"
```

### Configuração

Crie um arquivo `.env` na raiz:

```env
CLAUDE_MODEL=claude-sonnet-4-5
ANTHROPIC_API_KEY=sk-ant-...
USE_UV=0
```

### Rodando

```bash
python main.py
```

---

## 💬 Como usar

```bash
# Chat simples — Claude usa as tools automaticamente
> What is the report.pdf about?

# Referenciar documento diretamente com @
> Summarize @deposition.md for me

# Executar um prompt com /
> /format financials.docx
```

---

## 📄 Documentos do projeto

| ID | Conteúdo |
|----|----------|
| `deposition.md` | Depoimento de Angela Smith, P.E. |
| `report.pdf` | Estado de uma torre condensadora de 20m |
| `financials.docx` | Orçamento e despesas do projeto |
| `outlook.pdf` | Projeção de performance futura |
| `plan.md` | Plano de implementação |
| `spec.txt` | Especificações técnicas do equipamento |

---

## 🛠️ Tecnologias

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Anthropic_SDK-D4A843?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/FastMCP-10B981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />
  <img src="https://img.shields.io/badge/prompt--toolkit-4B5563?style=for-the-badge" />
  <img src="https://img.shields.io/badge/python--dotenv-ECD53F?style=for-the-badge&logoColor=black" />
</p>

| Tecnologia | Uso |
|------------|-----|
| [Python](https://python.org) | Linguagem principal |
| [Anthropic SDK](https://github.com/anthropics/anthropic-sdk-python) | Integração com o Claude |
| [FastMCP](https://github.com/jlowin/fastmcp) | Framework para criar servidores MCP |
| [Pydantic Field](https://docs.pydantic.dev) | Documentação e validação de parâmetros |
| [prompt-toolkit](https://python-prompt-toolkit.readthedocs.io) | Terminal interativo com autocomplete |
| [python-dotenv](https://github.com/theskumar/python-dotenv) | Gerenciamento de variáveis de ambiente |

---

## 📚 O que aprendi

Curso: **Introduction to Model Context Protocol** — Anthropic

- O que é MCP e por que ele existe
- Diferença entre **Tools**, **Resources** e **Prompts** no MCP
- Como criar um **MCP Server** com FastMCP
- Como criar um **MCP Client** para se comunicar com o servidor
- Uso do **MCP Inspector** para testar ferramentas sem precisar de uma IA
- Como o Claude decide **qual tool usar** baseado nas descriptions
- Integração completa: Claude API + MCP + Terminal

---

## 📜 Créditos

- Curso e infraestrutura base (`core/`): [Anthropic](https://anthropic.com)
- Certificado: [verify.skilljar.com/c/cjb5ijmdm8fy](https://verify.skilljar.com/c/cjb5ijmdm8fy)
- `mcp_server.py` e `mcp_client.py`: **Vinicius Ferreira** — desenvolvidos acompanhando o curso

---

<div align="center">

*Estudante de Python, IA e Arquitetura de Software*

[![GitHub](https://img.shields.io/badge/GitHub-Kizuypy-181717?style=flat-square&logo=github)](https://github.com/Kizuypy)

</div>
