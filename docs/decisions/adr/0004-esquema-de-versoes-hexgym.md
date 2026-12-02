# ADR 0004 — Esquema de versões do HexGym e relação com o openGym

- **Status:** proposed
- **Date:** 2026-12-02 (America/Sao_Paulo)
- **Issue:** #55
- **Human gate:** required (`human:pending` → `/decide`)
- **Decider:** _(filled when the human answers)_

## Context
O HexGym é um fork do openGym e ainda não tem número de versão próprio. Hoje todo campo de versão
traz o número do openGym:

- `frontend/package.json` e `api/package.json`: 1.4.3; `mcp/package.json`: 0.1.0;
- `frontend/android/app/build.gradle`: `versionName "1.4.3"`, `versionCode 28`;
- `frontend/ios/App/App.xcodeproj/project.pbxproj`: `MARKETING_VERSION = 1.4.3` (o app Capacitor do
  openGym, não o app nativo do HexGym);
- `CHANGELOG.md`: herdado e sincronizado com o upstream, seções `## vX.Y.Z (data)`, a última v1.4.3.

O fork não tem tags. O openGym tem de `v1.0.0` a `v1.4.5`
(`git ls-remote --tags https://github.com/DuarteSantos8/openGym`): o HexGym está baseado na v1.4.3,
duas versões atrás.

O design (`docs/superpowers/specs/2026-10-31-hexgym-native-app-design.md`, seções 8.11 e 9.1) e a
nota `docs/decisions/notes/2026-11-01-relentless-no-git-flow.md` já definem o fluxo: cada fase
termina num PR de `release/<versão>` para `main`, com tag `v<versão>` e build interno de TestFlight;
o upstream entra por PRs `sync/opengym-<data>`, com merge normal. Nenhum dos dois diz o que é
`<versão>` nem como ela se relaciona com o número do openGym.

Restrições que qualquer opção precisa respeitar:

1. **App Store.** O app nativo (projeto próprio em `apple/`, ainda fora do repositório, com bundle ID
   próprio) leva a versão em `CFBundleShortVersionString`: no máximo três inteiros separados por
   ponto, e cada versão enviada precisa ser maior que a anterior. Um sufixo como `-hexgym.1` não cabe.
2. **Tags.** Uma tag `v1.x.y` do HexGym colide com a tag de mesmo nome do openGym num clone que
   busque as tags do upstream (o sync faz `fetch` do upstream).
3. **Sync.** Os arquivos que o upstream muda a cada versão (`package.json`, `build.gradle`, o
   `project.pbxproj` do Capacitor, `CHANGELOG.md`) dão conflito no sync se o HexGym escrever o
   próprio número neles.
4. **Rastreabilidade.** Quem empacota precisa descobrir, só com o repositório, em qual versão do
   openGym uma versão do HexGym se baseia. O sync traz o `upstream/main`, que pode ter commits depois
   da última tag do openGym.

## Options

### 1. SemVer próprio do HexGym, com tabela "baseado no openGym" (recomendada)
O HexGym numera as próprias versões em SemVer, independente do openGym, começando em `0.1.0` no fim
da fase 0 (`1.0.0` quando for ao público). A tag é `hexgym-v<versão>`. O número do HexGym fica no
app nativo (`apple/`, `MARKETING_VERSION`) e nas notas da versão no GitHub. Os campos herdados
(`package.json`, `build.gradle`, o `project.pbxproj` do Capacitor) e o `CHANGELOG.md` continuam com
o número do openGym e passam a significar "a base do openGym". Uma tabela em `docs/VERSIONING.md`
liga cada versão do HexGym à base: versão do openGym e data e commit do último sync. A nota de cada
versão do HexGym diz "Baseado no openGym vX.Y.Z".
- Pros: cabe na App Store sem segundo número; não colide com tags do upstream; o sync não mexe no
  número do HexGym; o ritmo de versões segue as fases do HexGym, não o do openGym; começar em 0.x
  deixa qualquer esquema maior para depois.
- Cons: dois números para explicar (HexGym e base do openGym); a tabela precisa ser atualizada em
  cada versão; muda o `v<versão>` do design e da nota do Git Flow para `hexgym-v<versão>`.
- Custo de reverter: baixo antes da primeira tag. Depois do primeiro TestFlight, a App Store só
  aceita números maiores: dá para trocar para a opção 3 (2026.x é maior que 0.x ou 1.x), não para a
  opção 2 com base menor que a última versão enviada.

### 2. Número do openGym com sufixo do fork
A versão do HexGym é a base do openGym mais um contador do fork: `1.4.3-hexgym.1`, `1.4.3-hexgym.2`
(ou `1.4.3+hexgym.1`); a tag é `v1.4.3-hexgym.1`. O contador volta a 1 quando um sync muda a base.
- Pros: a base do openGym está no próprio número, sem tabela; quem conhece o openGym entende na hora.
- Cons: não cabe na App Store, então o iPhone mostraria só `1.4.3`, igual ao app do openGym, e o
  sufixo ficaria só na tag e nas notas; em SemVer, `1.4.3-hexgym.1` é pré-versão e vem antes de
  `1.4.3`, e `+hexgym.1` é ignorado na ordem, então duas versões do HexGym empatam; se o sufixo for
  para o `package.json`, cada versão nova do openGym dá conflito no sync; um sync com mudança só
  interna obriga a trocar o número visível.
- Custo de reverter: médio. Os números da App Store já estariam presos à faixa 1.4.x do openGym, e
  um esquema próprio teria que começar acima da maior base já enviada.

### 3. Versão por calendário (CalVer) com tabela "baseado no openGym"
A versão do HexGym é `AAAA.M.N` (ex.: `2026.12.0`), com tag `hexgym-v2026.12.0`. Os campos herdados
e a tabela funcionam como na opção 1.
- Pros: cabe na App Store; impossível confundir com o openGym 1.x; não colide com tags; diz quando a
  versão saiu.
- Cons: não diz nada sobre compatibilidade (uma mudança no documento de dados parece igual a uma
  correção); as fases do HexGym não seguem o calendário; pouco comum em apps de iPhone.
- Custo de reverter: alto depois do primeiro TestFlight. Um número 2026.x na App Store obriga todo
  esquema futuro a começar acima dele.

## Decision
_(pending: the decider answers on issue #55; `/decide` fills this section.)_

## Consequences
Para qualquer opção:
- A issue de documentação (#56) escreve `docs/VERSIONING.md` em inglês, com o esquema decidido, a
  tabela de bases e quais campos levam qual número, e liga o documento a partir do `docs/README.md` e
  do cabeçalho do `CHANGELOG.md`.
- Nenhum campo de versão, tag ou versão muda nesta onda.

Se a opção 1 ou 3 for aceita:
- O `v<versão>` da seção 9.1 do design e da nota do Git Flow passa a ser `hexgym-v<versão>`; os dois
  textos são ajustados numa issue de acompanhamento.
- Cada `release/<versão>` acrescenta uma linha à tabela de bases.

## Evidence
- `frontend/package.json`, `api/package.json`, `frontend/android/app/build.gradle`,
  `frontend/ios/App/App.xcodeproj/project.pbxproj`, `CHANGELOG.md`
- `git ls-remote --tags https://github.com/DuarteSantos8/openGym` (de `v1.0.0` a `v1.4.5`);
  `git ls-remote --tags origin` (nenhuma tag)
- `docs/superpowers/specs/2026-10-31-hexgym-native-app-design.md`, seções 8.11 e 9.1
- `docs/decisions/notes/2026-11-01-relentless-no-git-flow.md`
- `docs/decisions/adr/0003-encaminhamento-contribuicoes.md` (mudanças gerais vão ao openGym primeiro)
- `docs/APP_STORES.md` (onde as versões são trocadas hoje)
