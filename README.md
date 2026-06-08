# 🤖 Recoloca IA

Sistema multi-agente de desenvolvimento de carreira desenvolvido durante a **Imersão IA da Alura**, utilizando linguagem natural para orquestrar agentes especializados através da ferramenta **Zed** com integração de modelos de IA via **OpenRouter**. O projeto auxilia profissionais em sua jornada de recolocação no mercado de trabalho, combinando busca de vagas, recomendação de cursos e simulação de entrevistas.

> Projeto desenvolvido individualmente com foco na aplicação de conceitos de sistemas multi-agente, engenharia de prompts e orquestração de IAs através de linguagem natural — sem código de programação tradicional.

---

## 🎯 Objetivo

Criar um assistente conversacional capaz de conduzir o usuário por um fluxo completo de recolocação profissional: desde o levantamento do perfil via quiz, passando pela busca inteligente de vagas e cursos alinhados às lacunas de habilidades, até a simulação de entrevistas — tudo orquestrado por agentes de IA especializados.

---

## ⚙️ Funcionalidades

- Quiz de perfil profissional (área, nível, localização, habilidades, objetivo de carreira)
- Geração automática de perfil consolidado a partir das respostas
- Busca de vagas em plataformas como LinkedIn, Indeed, Catho, Glassdoor e Infojobs
- Correspondência entre habilidades do usuário e requisitos das vagas
- Recomendação de cursos na Alura para preencher lacunas de habilidades
- Simulação de entrevistas em múltiplas fases (até 6 rodadas)
- Persistência de estado em arquivos Markdown
- Fluxo de menu interativo com retomada de sessão

---

## 🛠️ Tecnologias Utilizadas

- **Zed** — editor com suporte nativo a agentes de IA (`spawn_agent`, `terminal`, `find_path`)
- **OpenRouter** — roteamento e acesso a modelos de linguagem (MoE — Mixture of Experts)
- **Firecrawl CLI** — busca e scraping de conteúdo web via linha de comando
- **Markdown** — linguagem de definição de personas, skills e persistência de estado

---

## 🧠 Conceitos Aplicados

- Sistema multi-agente com orquestrador e sub-agentes especializados
- Engenharia de prompts para modelos MoE
- Linguagem natural como lógica de controle (sem código tradicional)
- Protocolo de despacho e handoff entre agentes via envelopes estruturados
- Persistência de estado em arquivos Markdown
- Web scraping e busca semântica com Firecrawl
- Arquitetura orientada a personas e skills reutilizáveis

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────┐
│                    Usuário                       │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│            MAESTRO (Orquestrador)               │
│  - Interface principal com o usuário            │
│  - Conduz o quiz e gera o perfil                │
│  - Coordena os agentes especializados           │
│  - Consolida resultados e apresenta ao usuário  │
└──┬──────────────┬──────────────┬────────────────┘
   │              │              │
   ▼              ▼              ▼
┌─────────┐  ┌──────────┐  ┌──────────────┐
│ SCOUT   │  │ CURATOR  │  │ COACH        │
│ (Busca  │  │ (Busca   │  │ (Simulação   │
│  Vagas) │  │ Cursos)  │  │ Entrevistas) │
└─────────┘  └──────────┘  └──────────────┘
```

### Agentes

| Agente | Responsabilidade |
|---|---|
| **Maestro** | Orquestrador principal — conduz o quiz, gera o perfil e despacha sub-agentes |
| **Scout** | Busca vagas nas principais plataformas e compara com as habilidades do usuário |
| **Curator** | Recomenda cursos na Alura para preencher lacunas identificadas |
| **Coach** | Simula entrevistas em até 6 fases: perguntas, avaliação, feedback e resumo |

---

## 📂 Estrutura do Projeto

```plaintext
recoloca-ia/
│
├── AGENTS.md                   # Instruções de inicialização — ponto de entrada do sistema
│
├── personas/
│   ├── maestro.md              # Orquestrador principal
│   ├── scout.md                # Agente de busca de vagas
│   └── curator.md              # Agente de recomendação de cursos
│
├── skills/
│   ├── dispatch.md             # Protocolo de despacho e handoff entre agentes
│   ├── firecrawl.md            # Definição dos comandos Firecrawl CLI
│   ├── job-search.md           # Fluxo completo de busca e extração de vagas
│   └── course-search.md        # Fluxo de busca e filtragem de cursos
│
└── data/
    ├── personality-quiz.md     # Respostas do quiz do usuário
    ├── user-profile.md         # Perfil consolidado gerado pelo Maestro
    ├── job-search-results.md   # Vagas encontradas pelo Scout
    └── course-search-results.md # Cursos recomendados pelo Curator
```

---

## 🔄 Como Funciona

| Etapa | Descrição |
|---|---|
| 1. Inicialização | O Zed lê `AGENTS.md` e adota a persona do **Maestro** |
| 2. Quiz | O Maestro conduz 7 perguntas para montar o perfil do usuário |
| 3. Perfil | As respostas são consolidadas em `data/user-profile.md` |
| 4. Menu | O usuário escolhe entre buscar vagas, cursos ou simular entrevista |
| 5. Despacho | O Maestro envia um *Envelope de Despacho* ao sub-agente via `spawn_agent` |
| 6. Execução | O sub-agente executa sua tarefa (busca, scraping, entrevista) e retorna um *Envelope de Resposta* |
| 7. Persistência | Os resultados são salvos em arquivos Markdown em `data/` |
| 8. Exibição | O Maestro apresenta os resultados ao usuário e retorna ao menu |

---

## 🚀 Como Executar

### 1️⃣ Pré-requisitos

- [Zed Editor](https://zed.dev/) instalado
- Conta e chave de API no [OpenRouter](https://openrouter.ai/)
- [Firecrawl CLI](https://github.com/mendableai/firecrawl) instalado e configurado

---

### 2️⃣ Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

---

### 3️⃣ Configure o OpenRouter no Zed

Nas configurações do Zed, adicione sua chave de API do OpenRouter para habilitar o acesso aos modelos de linguagem.

---

### 4️⃣ Abra o projeto no Zed

```bash
cd recoloca-ia
zed .
```

---

### 5️⃣ Inicie o agente

Abra o painel de agentes do Zed e inicie uma sessão. O editor irá automaticamente ler o arquivo `AGENTS.md` e ativar a persona do **Maestro**, que conduzirá o fluxo a partir daí de forma conversacional.

---

## 📈 Melhorias Futuras

- Implementação completa do agente **Coach** para simulação de entrevistas
- Integração com mais plataformas de vagas (Gupy, VAGAS.com, Trampos)
- Suporte a múltiplos perfis de usuário
- Exportação do relatório de recolocação em PDF
- Painel visual de lacunas de habilidades
- Integração com outras plataformas de cursos além da Alura

---

## 👨‍💻 Autor

Yuri Rodrigues Lombardi

🔗 LinkedIn: https://linkedin.com/in/yuri-rodrigues-lombardi
💻 GitHub: https://github.com/yuriRLombardi
