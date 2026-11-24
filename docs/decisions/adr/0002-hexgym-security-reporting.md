# ADR 0002 — Canal de reporte de vulnerabilidades do HexGym

- **Status:** accepted
- **Date:** 2026-11-24 (America/Sao_Paulo)
- **Issue:** #37
- **Human gate:** required (`human:pending` → `/decide`)
- **Decider:** _(filled when the human answers)_

## Context
O `SECURITY.md` do HexGym foi herdado do openGym (upstream) e ainda fala em nome do mantenedor do
openGym. A seção "Reporting a vulnerability" (`SECURITY.md:19-42`) manda todo reporte para os
advisories privados do upstream (`https://github.com/DuarteSantos8/openGym/security/advisories/new`)
e para o Discord do upstream quando a pessoa precisa de um e-mail. As seções In scope e Out of scope
descrevem código do upstream que o HexGym herda.

O HexGym é um fork do openGym (`docs/README.md`, "Documentation language"). Código exclusivo do
HexGym: o trabalho do app nativo iOS, `scripts/hexgym` e a documentação do HexGym. Todo o resto é
compartilhado com o upstream, então uma falha ali também afeta o openGym, e um reporte só no HexGym
deixaria o upstream sem saber.

O repositório `marcelusfernandes/hexgym-relentless` é privado. O GitHub só oferece private
vulnerability reporting (PVR) e security advisories em repositórios públicos; a API
`repos/.../private-vulnerability-reporting` responde 404. Logo, um link de advisory do HexGym não
funciona hoje. Quem consegue ler o `SECURITY.md` neste repositório é colaborador e consegue abrir
uma issue nele.

Links que apontam para a política: `CONTRIBUTING.md:117` (URL do advisory do upstream mais
`SECURITY.md`), `README.md:278` e `docs/README.md:29` (apenas `SECURITY.md`).

Canal de reporte e relação com o upstream são política de segurança e contrato público do projeto,
então a escolha é um ADR com gate humano. O `SECURITY.md` em si continua em inglês (documento
sincronizado com o upstream).

## Options

Cada opção cobre as duas partes da decisão: o canal do HexGym e a relação com os reportes do upstream.

### 1. Issue privada neste repositório com label `security`; migrar para PVR quando o repo ficar público (recomendada)
Enquanto o repositório for privado, o canal do HexGym é uma issue em
`marcelusfernandes/hexgym-relentless` com a label `security` (a label é criada como parte da
implementação). No dia em que o repositório ficar público, o canal passa a ser o private
vulnerability reporting do GitHub neste repositório, e o `SECURITY.md` troca o link.

Relação com o upstream: o HexGym faz a triagem primeiro. Se a falha está em código compartilhado
com o openGym, o mantenedor do HexGym a encaminha para o advisory do upstream (e quem reportou
também pode reportar diretamente lá). Falhas em código exclusivo do HexGym (app nativo iOS,
`scripts/hexgym`, docs do HexGym) ficam no HexGym. O link do advisory do upstream continua no
`SECURITY.md` para o código do openGym.

- Pros: funciona hoje com o que o repositório privado oferece; não exige nenhuma conta, e-mail ou
  serviço novo; um só lugar para o reporter procurar; o caminho de migração para PVR já fica
  escrito; a triagem no HexGym garante que o upstream seja avisado de falhas compartilhadas.
- Cons/risks: uma issue, mesmo em repo privado, é visível a todos os colaboradores do repositório,
  não só ao mantenedor; se o repo ficar público sem trocar o canal, a label `security` passa a
  expor reportes; o encaminhamento depende do mantenedor do HexGym fazer a triagem com atenção.
- Reversal: baixo. Troca-se o parágrafo do `SECURITY.md` e o link em `CONTRIBUTING.md`; issues já
  abertas continuam onde estão.

### 2. Endereço de e-mail informado pelo decisor
O canal do HexGym é um endereço de e-mail que o decisor informa na nota do `/decide` (nunca um
endereço escolhido por um agente). O `SECURITY.md` publica esse endereço. A relação com o upstream
é a mesma da opção 1: triagem no HexGym, encaminhamento das falhas em código compartilhado para o
advisory do upstream, código exclusivo fica no HexGym.

- Pros: canal realmente privado entre reporter e mantenedor, independente de quem tem acesso ao
  repositório; continua válido se o repositório ficar público ou mudar de lugar; é o formato que
  muitos reporters esperam.
- Cons/risks: exige uma caixa de entrada que alguém monitore e que vire spam com o tempo;
  publicar um endereço é um compromisso de resposta sem SLA; a discussão da correção fica fora do
  GitHub e precisa ser copiada para uma issue ou PR; se o endereço mudar, o `SECURITY.md` fica
  errado até alguém notar.
- Reversal: médio. Trocar o endereço no `SECURITY.md` é fácil, mas e-mails já enviados para o
  endereço antigo precisam continuar sendo lidos por um tempo.

### 3. O reporter decide pela área do código; o HexGym não encaminha
Código compartilhado com o openGym vai direto para os advisories do upstream, como hoje. Só
código exclusivo do HexGym (app nativo iOS, `scripts/hexgym`, docs do HexGym) vai para uma issue
privada neste repositório. O HexGym não faz triagem nem encaminha nada: cabe a quem reporta
classificar a falha.

- Pros: menor carga para o mantenedor do HexGym; o upstream recebe as falhas compartilhadas sem
  intermediário; a mudança no `SECURITY.md` é a menor possível.
- Cons/risks: quem reporta raramente sabe o que é fork e o que é upstream, então classifica errado
  ou desiste; o HexGym pode não saber de uma falha em código compartilhado até o upstream
  publicar a correção; divide a responsabilidade sem ninguém garantindo que o reporte chegue.
- Reversal: baixo em texto, mas reportes já enviados ao upstream por engano não voltam para o
  HexGym.

## Decision
Decided 2026-11-24 (new decision): option 1. Decided on #37 via /decide.


## Consequences
- Opção 1: criar a label `security` no repositório; reescrever a seção "Reporting a vulnerability"
  do `SECURITY.md` apontando para a issue com a label e explicando triagem e encaminhamento;
  `CONTRIBUTING.md:117` passa a apontar para o `SECURITY.md` (ou para a issue) em vez de direto
  para o advisory do upstream; registrar que o canal muda para PVR quando o repo ficar público.
- Opção 2: publicar o endereço no `SECURITY.md` e em `CONTRIBUTING.md:117`; alguém assume a caixa
  de entrada; definir onde a discussão da correção é registrada no GitHub.
- Opção 3: o `SECURITY.md` ganha uma tabela "código compartilhado vai para o upstream, código do
  HexGym vai para uma issue privada aqui"; `CONTRIBUTING.md:117` mantém o link do upstream e ganha
  o segundo caminho; nenhum fluxo de encaminhamento é prometido.
- Em todas as opções o `SECURITY.md` continua em inglês e mantém o link do advisory do upstream
  para o código do openGym.

## Evidence
- `SECURITY.md:19-42` (seção herdada), `CONTRIBUTING.md:117`, `README.md:278`, `docs/README.md:29`.
- `gh api repos/marcelusfernandes/hexgym-relentless/private-vulnerability-reporting` responde 404
  (repositório privado, PVR indisponível).
- Issue #37 e épico #36 (milestone 3, "Security: HexGym reporters know where to report").
