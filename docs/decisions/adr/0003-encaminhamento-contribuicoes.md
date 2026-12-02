# ADR 0003 — Encaminhamento de contribuições entre HexGym e openGym

- **Status:** accepted
- **Date:** 2026-12-02 (America/Sao_Paulo)
- **Issue:** #43
- **Human gate:** required (`human:pending` → `/decide`)
- **Decider:** Marcelus

## Context
O CONTRIBUTING.md herdado fala em nome do openGym. O HexGym precisa dizer quais contribuições aceita e como encaminhar funcionalidades e correções gerais. O design já coloca o app nativo no escopo do fork, exige compatibilidade e propõe melhorias nas regras de treino ao openGym. A regra geral de encaminhamento ainda não foi decidida.

## Options

### 1. Código específico no HexGym; mudanças gerais primeiro no openGym (recomendada)
Aceitar no HexGym mudanças específicas do app nativo, integração, testes e documentação do fork. Orientar funcionalidades e correções gerais compartilháveis a serem propostas primeiro ao openGym e incorporadas por sincronização; exceções dependem de avaliação dos mantenedores. As regras de treino seguem o design existente.
- Pros: reduz divergência e beneficia ambos os projetos.
- Cons: depende do processo e do ritmo do upstream; exceções exigem julgamento.

### 2. HexGym recebe também mudanças gerais e faz a triagem
Aceitar propostas específicas e gerais no HexGym; mantenedores avaliam se encaminham mudanças compartilháveis ao openGym, respeitando as restrições do design.
- Pros: um ponto de entrada para contribuidores; permite resposta local mais rápida.
- Cons: mais trabalho de triagem e maior risco de divergência ou de não encaminhar ao upstream.

## Decision
Decided 2026-12-02 (new decision): option 1. Option 1: shared features and fixes go to openGym first; HexGym takes fork-specific work. Keeps the fork close to upstream and the triage load small.


## Consequences
O CONTRIBUTING.md orienta mudanças gerais ao openGym e contribuições específicas ao HexGym. A sincronização traz mudanças aceitas pelo upstream; exceções são avaliadas pelos mantenedores. O canal de segurança continua conforme o ADR 0002.

## Evidence
- `CONTRIBUTING.md`
- `docs/superpowers/specs/2026-10-31-hexgym-native-app-design.md`, §§2 e 8.11
- `docs/decisions/adr/0002-hexgym-security-reporting.md`
