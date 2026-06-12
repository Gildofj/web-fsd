# 🚀 web-fsd: Gemini CLI & Antigravity Extension

[![Gemini CLI Extension](https://img.shields.io/badge/Gemini%20CLI-Extension-blue.svg)](https://github.com/google/gemini-cli)
[![Architecture: FSD](https://img.shields.io/badge/Architecture-Feature--Sliced%20Design%20(FSD)-green.svg)](https://feature-sliced.design/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

Uma extensão de última geração para o **Gemini CLI** e **Antigravity CLI** que não apenas inicializa projetos Web estruturados em **Feature-Sliced Design (FSD)**, mas também injeta uma **Sandbox de IA Local** autônoma para gerenciar o pipeline de desenvolvimento do projeto de ponta a ponta.

---

## 💡 A Ideia & Conceito

Quando iniciamos um novo projeto Web frontend com React e TypeScript, frequentemente enfrentamos dois grandes desafios:
1. **Organização Arquitetural:** Manter o código escalável, limpo e desacoplado à medida que o projeto cresce.
2. **Ciclo de Desenvolvimento Ágil:** Garantir que revisões de código, qualidade, segurança, performance e testes sejam executados rigorosamente antes de cada entrega.

A extensão `web-fsd` resolve ambos de forma brilhante e automatizada:
1. **Estrutura FSD Pronta para Produção:** Cria o scaffolding completo de um projeto com React + TypeScript + Vite + Vitest configurado e estruturado conforme o padrão **Feature-Sliced Design (FSD)**.
2. **Sandbox Local de Multi-Agentes de IA:** Injeta automaticamente na pasta `.gemini/agents/` do projeto gerado uma equipe altamente especializada de agentes de IA locais (Arquiteto, Desenvolvedor, Revisores e QA) e um arquivo de governança (`GEMINI.md`) para gerenciar as features subsequentes usando um pipeline rigoroso de aprovação e validação.

---

## 🛠️ Como Funciona o Pipeline Local Injetado?

Após gerar seu projeto, qualquer nova feature solicitada por você ao Gemini CLI executará o pipeline de governança obrigatório de 4 etapas através dos agentes locais gerados especificamente para o seu projeto (nomeados de forma personalizada, ex: `meu_projeto_architect`, etc.):

```
[ Usuário solicita Feature ]
             │
             ▼
┌────────────────────────────┐
│ 1. Planejamento (Arquiteto)│ ──► Analisa regras FSD, faz o design e gera plano
└────────────────────────────┘
             │
             ▼
[ Espera Aprovação Humana ] ──► (O pipeline só avança após o seu "Sim")
             │
             ▼
┌────────────────────────────┐
│ 2. Codificação (Dev)       │ ──► Codifica a feature de forma modular e tipada
└────────────────────────────┘
             │
             ▼
┌────────────────────────────┐      ┌───────────────────────────────┐
│ 3. Revisão Tripla (Review) │ ───► │ Quality Reviewer              │ ──► Aprovado?
└────────────────────────────┘      │ Security Reviewer             │
             │                      │ Performance Reviewer          │
             │                      └───────────────────────────────┘
             ├─── (Se houver rejeição, volta para o Dev corrigir)
             ▼
┌────────────────────────────┐
│ 4. Testes e Cobertura (QA) │ ──► Cria e executa testes unitários (Vitest)
└────────────────────────────┘
             │
             ▼
[ Feature Entregue com Sucesso! 🎉 ]
```

---

## 📁 Estrutura de Pastas Gerada

A extensão inicializa o projeto com a seguinte estrutura conceitual do **Feature-Sliced Design (FSD)**:

```text
meu-projeto/
├── .gemini/                       # Sandbox de IA Local Injetada
│   └── agents/                    # Agentes de IA locais personalizados para o projeto
│       ├── meu_projeto_architect.md
│       ├── meu_projeto_developer.md
│       ├── meu_projeto_reviewer_code_quality.md
│       ├── meu_projeto_reviewer_security.md
│       ├── meu_projeto_reviewer_performance.md
│       └── meu_projeto_qa.md
├── src/
│   ├── app/                       # Provedores globais, estilos globais, rotas
│   ├── processes/                 # Processos complexos de múltiplos passos (opcional)
│   ├── pages/                     # Páginas da aplicação compostas por widgets e features
│   ├── widgets/                   # Componentes autônomos que combinam features e entities
│   ├── features/                  # Ações do usuário com valor comercial direto
│   ├── entities/                  # Conceitos de negócios (User, Product, Post)
│   └── shared/                    # Componentes genéricos UI/Kit, hooks e utilitários
├── GEMINI.md                      # Manual de governança do pipeline de IA local
├── package.json                   # Configuração pré-setada (React, TypeScript, Vitest)
├── tsconfig.json                  # Configuração recomendada para TypeScript no FSD
└── vite.config.ts                 # Configuração do Vite com aliases para FSD
```

---

## 🚀 Como Instalar

Como se trata de uma extensão local para o Gemini CLI, você pode instalá-la clonando este repositório diretamente no seu diretório de extensões ou adicionando-a localmente:

1. Clone este repositório para o seu ambiente local:
   ```bash
   git clone https://github.com/Gildofj/web-fsd.git
   ```

2. Certifique-se de que a extensão está registrada ou linkada no arquivo de configuração do seu Gemini CLI ou na pasta de extensões padrão (ex: `~/.gemini/extensions/` ou linkada localmente).

---

## 💻 Como Usar

Com a extensão instalada no seu Gemini CLI, basta invocar o subagente `web-setup` fornecido por ela para iniciar o processo:

```bash
gemini-cli @web-fsd web-setup
```

### Passo a Passo da Execução:
1. O subagente perguntará em qual pasta você deseja criar o projeto (padrão: `./web-project`).
2. Ele identificará o nome do diretório final e criará a versão sanitizada `<nome_projeto>` (substituindo hifens/espaços por underscores).
3. Toda a estrutura de pastas do FSD será gerada juntamente com as configurações base do React, TypeScript e Vite.
4. A sandbox de IA local será criada em `.gemini/` e o arquivo `GEMINI.md` guiará as próximas interações do Gemini CLI para as manutenções futuras desse repositório!

---

## 📜 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para mais detalhes.

Desenvolvido com ⚡ por [Gildofj](https://github.com/Gildofj).
