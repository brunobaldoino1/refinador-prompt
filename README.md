# ⚡ Refinador de Prompt para Claude

Transforme pedidos simples em prompts estruturados, detalhados e otimizados para extrair o máximo do [Claude](https://claude.ai).

**100% offline** — é um único arquivo HTML que roda direto no navegador. Sem API, sem chave, sem login, sem custo. Cada pessoa usa os prompts gerados na **própria conta de Claude**.

## 🚀 Como usar

1. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/brunobaldoino1/refinador-prompt.git
   ```
2. Abra o arquivo `index.html` no navegador (dois cliques resolve)
3. Digite seu pedido, clique em **Gerar** e copie o prompt pronto
4. Cole no Claude (claude.ai, Claude Code ou app) logado na sua conta

## ✨ Modos

### ✨ Prompt refinado
Pega seu pedido "cru" e monta um prompt profissional com:
- **Detecção automática** do tipo de tarefa (código, escrita, marketing, análise, educação, design, dados, negócios)
- Persona de especialista, contexto estruturado e requisitos específicos do tipo de tarefa
- Raciocínio passo a passo, critérios de qualidade e formato de resposta configurável
- Ajustes de tom (didático, técnico, criativo) e nível de detalhe

### 🤖 Time autônomo (10 tasks)
Gera um plano de projeto estilo Notion com **10 especialistas** trabalhando de forma autônoma:

| Especialista | Função |
|---|---|
| 🧭 Gerente de Projeto | Orquestra o quadro e o escopo |
| 💻 Dev Sênior | Implementa e valida em 3 camadas de verificação |
| 🎨 Designer UI/UX | Interface em React/JS, mobile-first |
| 💼 Gerente de Negócios | Custos, implantação e retorno |
| 📣 Gestor de Tráfego | Estratégias orgânicas e pagas, funil e testes A/B |
| + outros | QA, Copywriter, SEO, Dados, Social Media, LGPD, DevOps... conforme o projeto |

Cada task vem com subtarefas em checkbox, critérios de conclusão (*Definition of Done*) e camadas de verificação. O prompt instrui o agente a **executar tudo sozinho**, só consultando você em decisões indispensáveis — você acompanha e dá comandos como `ajustar [algo]`, `pular task`, `refazer task 3` ou `status`.

## 🔒 Privacidade

Nenhum dado sai do seu navegador. O arquivo não faz requisições externas — tudo acontece localmente.

## 📄 Licença

[MIT](LICENSE) — use, modifique e compartilhe à vontade.
