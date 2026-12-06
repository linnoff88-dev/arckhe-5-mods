[![arckhe-5-mods — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-5-mods/guia/)

# 5-mods â€” cinco mods para o Claude Code

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![5-mods](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-5-mods/guia/index.html)

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-5-mods/guia/**

Cinco **mods** prontos para o Claude Code: economizar em chats grandes, esconder dados sensÃ­veis enquanto vocÃª grava, acompanhar o progresso de um `/goal`, evitar que dois chats editem o mesmo arquivo e receber sugestÃµes de prÃ³ximo passo ao fim de cada resposta.

| Mod | Comandos | Para que serve |
|---|---|---|
| **Cache Keeper** | `/cache`, `/keepwarm`, `/board`, `/handoff` | Mostra se o cache do chat estÃ¡ quente ou frio e quanto custaria recomeÃ§ar frio; mantÃ©m chats grandes aquecidos; pergunta antes de um envio caro; quadro com todos os chats; passa o chat para um novo |
| **Recording Mode** | `/rec`, `/rec strict`, `/rec off`, `/rec config` | Esconde chaves, dados pessoais e nÃºmeros de negÃ³cio na tela e fecha arquivos privados enquanto vocÃª grava |
| **Goal Meter** | `/goals` | Barra de progresso para o `/goal`, feita a partir do plano de tarefas do prÃ³prio Claude, com previsÃ£o de tÃ©rmino |
| **Collision Guard** | `/guard` | Pergunta antes de editar um arquivo que outro chat aberto mudou nos Ãºltimos 30 minutos |
| **Next Steps** | `/next`, `/next on`, `/next off` | Ao fim de cada resposta, atÃ© 3 sugestÃµes de prÃ³ximo prompt como botÃµes acima do prompt |

---

## 1. O que sÃ£o mods

A ideia Ã© simples: **se vocÃª queria que o Claude Code fizesse algo diferente, pede para ele, e ele muda.** Um mod pode:

- **desenhar na tela** â€” uma linha acima do prompt, um rÃ³tulo no rodapÃ©, um painel lateral;
- **criar comandos** de barra (`/rec`, `/guard`, `/next`â€¦);
- **entrar antes de uma ferramenta rodar** (ex.: antes de um `Edit`) e perguntar algo na interface, em vez de sÃ³ bloquear como um hook comum faria.

Tecnicamente, **mods vivem dentro de plugins**: um arquivo JavaScript (`hooks/register.mjs`) que o Claude Code carrega quando o chat comeÃ§a. Instala com `/plugin` (ou `claude plugin install`) no terminal ou na aba *Code* do app Desktop. E dÃ¡ para criar um novo em linguagem natural: â€œquero um mod que faÃ§a Xâ€.

Outras ideias de mod que circulam: medidor de contexto (*token weather*), prÃ©via do que seria apagado antes de apagar (*blast radius*), replay das ediÃ§Ãµes passo a passo (*replay theater*). Uma boa forma de achar os seus: peÃ§a ao Claude para ler seus logs de sessÃ£o e sugerir os 5 mods que mais ajudariam seu jeito de trabalhar.

### Mod Ã— hook Ã— skill: qual a diferenÃ§a?

| | O que Ã© | Onde aparece | Exemplo |
|---|---|---|---|
| **Skill** | InstruÃ§Ãµes em Markdown que o Claude lÃª quando a tarefa pede | SÃ³ no que o Claude escreve | â€œcomo fazer um handoff de sessÃ£oâ€ |
| **Hook clÃ¡ssico** | Um comando de shell que roda em um evento (antes de uma ferramenta, ao enviar um prompt) | Bloqueia, permite ou injeta texto; nÃ£o desenha nada | â€œnegar `rm -rf`â€ |
| **Mod** | Um mÃ³dulo JavaScript que roda **dentro** do Claude Code | Desenha na interface, cria comandos, pergunta com botÃµes, guarda estado | â€œmostrar uma barra de progresso do `/goal`â€ |

Um mod faz tudo o que um hook faz, mas com interface e memÃ³ria. Por isso o Collision Guard consegue **perguntar** â€œeditar mesmo assim?â€ com botÃµes, em vez de sÃ³ bloquear.

## 2. Conceitos em 2 minutos

Antes de ver cada mod, vale entender quatro ideias que eles usam:

- **Contexto:** tudo o que estÃ¡ no chat (suas mensagens, respostas, arquivos lidos, saÃ­das de comandos). A cada nova mensagem, o modelo relÃª esse contexto inteiro. Um chat longo pode ter 100k, 400k tokens ou mais.
- **Cache de prompt:** para nÃ£o cobrar o preÃ§o cheio a cada releitura, o contexto fica guardado num cache. Ler do cache custa ~10 % do preÃ§o normal. Mas o cache **expira** se o chat fica parado: 5 minutos ou 1 hora, conforme a conta. Na volta, a primeira mensagem precisa **regravar** tudo no cache, a atÃ© 2Ã— o preÃ§o. Ã‰ o â€œrecomeÃ§o frioâ€ que o Cache Keeper evita.
- **`/goal`:** comando do Claude Code para trabalhos longos e autÃ´nomos: vocÃª descreve como Ã© o â€œprontoâ€ e o Claude trabalha atÃ© chegar lÃ¡, conferindo no fim de cada rodada se a meta foi atingida. O Goal Meter transforma isso numa barra de progresso.
- **Git worktree:** uma segunda pasta de trabalho do mesmo repositÃ³rio, em outro branch. Dois chats em worktrees diferentes nÃ£o pisam nos arquivos um do outro. Ã‰ a saÃ­da que o Collision Guard oferece.

## 3. Os mods em detalhe

### Cache Keeper

Cada mensagem relÃª o chat inteiro. Lido do cache, isso custa 1/10 do preÃ§o normal de entrada. Quando o cache expira (5 min ou 1 h parado, conforme a conta), a prÃ³xima mensagem regrava tudo a atÃ© 2Ã— o preÃ§o. Num chat de 400 mil tokens isso pode custar alguns dÃ³lares; manter aquecido custa centavos.

- **Linha acima do prompt:** `â— cache warm 42m â”‚ ctx 412k â”‚ rewrite â‰ˆ $3.30 â”‚ session $5.12`. Fica amarela 5 min antes de expirar, com botÃ£o `keep warm`. Mostra tambÃ©m os limites de 5 h e semanal do plano (amarelo em 80 %, vermelho em 95 %).
- **`/keepwarm [horas|off]`:** mantÃ©m o cache aquecido (padrÃ£o 4 h, mÃ¡x. 24) com um ping pequeno antes de expirar. Se o ping gravar em vez de ler, ele se desliga e avisa.
- **ProteÃ§Ã£o de envio frio:** chat acima de 150k tokens com cache expirado â†’ pergunta *Enviar mesmo assim*, *Compactar antes* ou *Cancelar*.
- **`/board`:** todos os chats locais num painel â€” esperando vocÃª, trabalhando, e os que esfriam primeiro.
- **`/handoff`:** roda a skill `/session-handoff` embutida, salva o resumo, limpa o chat e envia o resumo como primeira mensagem do chat novo (dois cliques em vez de copiar, limpar e colar).
- **`/cache`:** status e ajustes â€” `ttl 5|60|auto`, `guard on|off`, `big 150k`, `alerts on|off`.

Os valores em dÃ³lar vÃªm da tabela de preÃ§os da API. **Na assinatura nÃ£o viram cobranÃ§a**: aparecem como consumo dos seus limites.

### Recording Mode

Rode `/rec` antes de apertar o *gravar*. Vale para todos os chats abertos em atÃ© 3 s; `/rec off` desliga em todos.

- **Mascara na tela:** chaves de API e tokens, todo valor de `.env` da pasta do projeto (e das pastas-mÃ£e), e-mails, nomes, telefones, endereÃ§os, nÃºmeros de cartÃ£o/conta/documento, valores em dinheiro e nÃºmeros perto de palavras de negÃ³cio. `/rec strict` mascara tambÃ©m todo nÃºmero grande e porcentagem.
- **Esconde resultados inteiros** de ferramentas de e-mail, chat, tarefas, agenda, arquivos, CRM e finanÃ§as. O Claude recebe o resultado real; sÃ³ a tela muda.
- **Fecha arquivos:** `.env`, credenciais, chaves SSH/nuvem, a pasta de memÃ³ria do Claude e documentos financeiros.
- **Avisa o Claude** (nota oculta em cada prompt) para nÃ£o citar nomes, nÃºmeros e planos internos.
- **â— REC vermelho** acima do prompt e no rodapÃ©.

Ajuste com `/rec config`, que cria `~/.claude/mods-data/recording-mode/config.json`:

```json
{
  "keepNames": ["Seu Nome", "Sua Marca"],
  "names": ["Um Colega", "Um Cliente"],
  "privatePaths": ["clientes/", "financeiro/", "notas-privadas.md"],
  "businessTools": [],
  "closedTools": []
}
```

> **AtenÃ§Ã£o para uso no Brasil:** as palavras de negÃ³cio e os padrÃµes de mascaramento estÃ£o em inglÃªs (*revenue*, *margin*, *payroll*, `$`). Valores em `R$`, CPF/CNPJ e termos como â€œfaturamentoâ€ podem passar. Use `/rec strict`, preencha `names`/`privatePaths` e **revise o vÃ­deo antes de publicar**. O mod muda o que Ã© desenhado, nÃ£o o que Ã© armazenado, e os tÃ­tulos dos chats na barra lateral do app Desktop nÃ£o sÃ£o mascarados.

### Goal Meter

Digite `/goal <como Ã© o "pronto">` normalmente. O Claude escreve o plano com a ferramenta de tarefas do mod (cada tarefa P, M ou G) e marca inÃ­cio e fim de cada uma.

- **Linha acima do prompt:** `5 of 8 tasks Â· 69%`, barra, tempo decorrido, previsÃ£o (â€œabout 17m leftâ€), quantas vezes o plano cresceu, agentes rodando, Ãºltimas tarefas e prÃ³ximas. Tecla `g` abre a lista completa.
- **RodapÃ©:** `â—Ž goal 69% Â· ~17m`.
- **CÃ¡lculo:** P/M/G valem 1/2/3. A previsÃ£o usa o ritmo do prÃ³prio goal e aparece depois de 2 tarefas concluÃ­das. Se surgir trabalho novo, o plano cresce e a barra pode recuar.
- **`/goals`:** lista deste chat + goals dos outros chats nas Ãºltimas 12 h. Ajustes: `/goals hide|show`, `/goals strict on` (sem editar arquivo antes do plano existir), `/goals clear`.

NÃ£o faz chamadas extras ao modelo.

### Collision Guard

Com vÃ¡rios chats no mesmo projeto, dois podem mexer no mesmo arquivo sem saber. Antes de `Edit`/`Write`/`NotebookEdit`, o mod confere se outro chat aberto alterou aquele arquivo nos Ãºltimos 30 min. Se sim, pergunta:

- **Proceed** â€” edita assim mesmo;
- **Move to a worktree** â€” move o trabalho deste chat para um *git worktree* (quando o arquivo estÃ¡ no git);
- **Cancel** â€” nÃ£o mexe e pergunta como seguir.

`/guard` mostra o que ele vÃª, `/guard off` desliga, `/guard window 60` muda a janela para 60 min. Nada Ã© acrescentado ao prompt do Claude.

### Next Steps

Quando uma resposta termina, o mod pergunta ao modelo â€” reaproveitando o histÃ³rico do prÃ³prio chat, que jÃ¡ estÃ¡ em cache â€” quais sÃ£o os prÃ³ximos passos mais Ãºteis (corrigir um bug antes, rodar os testes, fazer o commit, a prÃ³xima funcionalidade Ã³bvia). Aparecem atÃ© 3 botÃµes acima do prompt:

```
â†’ next steps
  [j] Rode os testes do mÃ³dulo de login
  [k] FaÃ§a o commit das mudanÃ§as
  [l] Atualize o README com o novo comando
  [d] dismiss
```

- Apertar um botÃ£o envia aquele texto como seu prÃ³ximo prompt; `d` descarta.
- Digitar seu prÃ³prio prompt tambÃ©m limpa as sugestÃµes.
- As sugestÃµes saem no idioma em que vocÃª escreve.
- **Fica em silÃªncio enquanto o Recording Mode estiver ligado** (para nÃ£o mostrar nada sensÃ­vel na tela).
- `/next off` desliga (vale para os chats seguintes), `/next on` religa, `/next` mostra o estado.

**Custo:** uma consulta pequena por resposta. Como reaproveita o cache do chat, Ã© quase toda leitura de cache; na assinatura conta no seu limite de uso. Se nÃ£o quiser esse consumo, `/next off`.

## 4. Um dia de uso, na prÃ¡tica

Um exemplo de como os cinco trabalham juntos:

1. **9h â€” vocÃª abre dois chats no mesmo projeto.** Num, pede â€œcorrija o bug do loginâ€; no outro, â€œadicione o selo *mais popular* no plano Pro da pÃ¡gina de preÃ§osâ€.
2. **9h10 â€” os dois querem mexer em `precos.html`.** O primeiro jÃ¡ editou o arquivo. Quando o segundo vai editar, o **Collision Guard** pergunta: *Proceed*, *Move to a worktree* ou *Cancel*. VocÃª escolhe e nenhum chat sobrescreve o outro sem saber.
3. **9h30 â€” vocÃª dispara uma tarefa longa:** `/goal migrar os testes para Vitest e deixar todos passando`. O **Goal Meter** mostra `3 of 7 tasks Â· 41%` e a previsÃ£o de tÃ©rmino. Com `/goals` vocÃª vÃª as metas de todos os chats.
4. **10h â€” fim de cada resposta.** O **Next Steps** sugere â€œRode a suÃ­te completaâ€, â€œFaÃ§a o commit da migraÃ§Ã£oâ€, â€œAtualize o CHANGELOGâ€. Uma tecla e o prompt estÃ¡ enviado.
5. **11h â€” vocÃª vai almoÃ§ar** com um chat de 300k tokens aberto. Antes de o cache esfriar, a linha do **Cache Keeper** fica amarela. VocÃª aperta `keep warm` (ou `/keepwarm 2`) e, na volta, o chat continua barato. Se preferir recomeÃ§ar limpo, `/handoff` resume tudo e abre um chat novo com o resumo.
6. **15h â€” vocÃª vai gravar um tutorial.** Digita `/rec`. Chaves, e-mails, valores e arquivos `.env` somem da tela em todos os chats; um **â— REC** vermelho lembra que estÃ¡ gravando. O Next Steps fica em silÃªncio. No fim, `/rec off`.

## 5. Requisitos

- **Claude Code 2.1.287 ou mais novo** (`claude --version`). Funciona no terminal e na aba *Code* do Desktop (os botÃµes acima do prompt aparecem no terminal).
- **Mods liberados na sua conta** (a liberaÃ§Ã£o estÃ¡ sendo gradual). Numa pasta vazia, rode `claude plugin test`: â€œno hooks module to loadâ€ = pode carregar; â€œserved offâ€ = ainda nÃ£o. DÃ¡ para instalar antes; passa a funcionar quando liberar.

## 6. Instalar

### OpÃ§Ã£o A â€” pedir ao Claude

Abra o Claude Code e cole, com o caminho real desta pasta:

```text
Instale os cinco mods do Claude Code desta pasta: <caminho>/5-mods. Siga o INSTALL-FOR-CLAUDE.md que estÃ¡ nela.
```

Ele confere a versÃ£o, copia para `~/.claude/5-mods`, registra o marketplace, instala os cinco e deixa uma nota no seu `CLAUDE.md` global. Depois **abra um chat novo** e digite `/guard` â€” se responder, estÃ¡ funcionando.

### OpÃ§Ã£o B â€” comandos manuais

```bash
cp -a . ~/.claude/5-mods
claude plugin marketplace add "$HOME/.claude/5-mods"
```

Depois, um por vez (nÃ£o em paralelo â€” todos escrevem no mesmo arquivo de configuraÃ§Ã£o):

```bash
claude plugin install cache-keeper@5-mods
claude plugin install recording-mode@5-mods
claude plugin install goal-meter@5-mods
claude plugin install collision-guard@5-mods
claude plugin install next-steps@5-mods
```

Abra um chat novo: o mod carrega quando o chat comeÃ§a (`/reload-plugins` nÃ£o recarrega).

- **Atualizar:** `claude plugin marketplace update 5-mods` â†’ `claude plugin update <mod>@5-mods` â†’ chat novo.
- **Remover:** `claude plugin uninstall <mod>@5-mods`.

## 7. Personalizar

PeÃ§a em portuguÃªs, em qualquer chat:

- â€œNo modo gravaÃ§Ã£o, nunca esconda meu nome nem o nome da empresa.â€
- â€œFaÃ§a o modo gravaÃ§Ã£o fechar tambÃ©m a pasta `clientes/`.â€
- â€œO collision guard deve olhar 60 minutos para trÃ¡s, nÃ£o 30.â€
- â€œO cache keeper deve avisar antes de envio frio a partir de 100k tokens.â€
- â€œO next steps deve sugerir sÃ³ 2 passos e sempre incluir rodar os testes.â€

O Claude segue o [CUSTOMIZE.md](CUSTOMIZE.md): primeiro tenta um comando do prÃ³prio mod, depois o arquivo de configuraÃ§Ã£o, e sÃ³ por Ãºltimo muda o cÃ³digo (subindo a versÃ£o e reinstalando). Cada mudanÃ§a fica registrada em `CHANGES.md`.

## 8. Onde ficam os dados

Tudo local, em `~/.claude/mods-data/`: batimentos de sessÃ£o e handoffs do Cache Keeper, a flag e a configuraÃ§Ã£o da gravaÃ§Ã£o, o plano de cada goal, as listas de arquivos do Collision Guard e a configuraÃ§Ã£o do Next Steps. **Os mods nÃ£o fazem chamadas de rede prÃ³prias** (sem `fetch`, sem `child_process`). Os Ãºnicos pedidos ao modelo sÃ£o os pings do `/keepwarm` (sÃ³ enquanto ligado) e a consulta de sugestÃµes do Next Steps (sÃ³ enquanto ligado).

## 9. Como criar o seu prÃ³prio mod

VocÃª nÃ£o precisa saber JavaScript. Abra o Claude Code (2.1.287+) e descreva o que quer ver e quando:

```text
Quero um mod que, quando eu digitar /pomodoro, mostre acima do prompt um contador de 25 minutos
e me avise com um toast quando acabar.
```

O Claude escreve os trÃªs arquivos de um mod e carrega na hora (ele pergunta se vocÃª quer ativar o *hot reload* da sessÃ£o):

```
meu-mod/
  .claude-plugin/plugin.json   nome, versÃ£o e descriÃ§Ã£o
  hooks/hooks.json             { "modules": ["./register.mjs"] }
  hooks/register.mjs           o cÃ³digo: export const register = (on) => { ... }
```

Depois pergunte: â€œcomo ligo e desligo?â€, â€œcomo instalo em outro computador?â€. Os cinco mods deste repositÃ³rio sÃ£o bons modelos para copiar: o `next-steps/hooks/register.mjs` Ã© o menor (~180 linhas) e mostra comando, evento de fim de resposta, consulta ao modelo e botÃµes acima do prompt.

Para conferir um mod antes de usar:

```bash
claude plugin validate --strict ./meu-mod   # lÃª o cÃ³digo como o Claude Code vai ler
claude plugin test ./meu-mod                # roda os testes *.test.ts do mod
```

## 10. Estrutura

```
.claude-plugin/marketplace.json   marketplace "5-mods" com os 5 plugins
cache-keeper/                     hooks/register.mjs + pricing.mjs + skills/session-handoff
recording-mode/                   hooks/register.mjs + privacy.mjs
goal-meter/                       hooks/register.mjs + plan.mjs
collision-guard/                  hooks/register.mjs + coach.mjs
next-steps/                       hooks/register.mjs + tests/parse.test.ts
INSTALL-FOR-CLAUDE.md             passo a passo que o Claude segue para instalar
CUSTOMIZE.md                      como o Claude altera um mod depois
```

Verificado em 05/10/2026 com Claude Code 2.1.289: `claude plugin validate --strict` passa nos cinco mods e `claude plugin test next-steps` passa (2/2).

## 11. Perguntas frequentes

**Instalei e nada aparece.** Mods carregam quando o chat **comeÃ§a**. Feche e abra o Claude Code (no terminal, saia e rode `claude` de novo; `/clear` nÃ£o conta). Depois digite `/guard`: se responder, os mods estÃ£o rodando.

**`claude plugin test` diz â€œserved offâ€.** Sua conta ainda nÃ£o recebeu os mods. A instalaÃ§Ã£o fica pronta e passa a funcionar sozinha quando a liberaÃ§Ã£o chegar.

**Um comando nÃ£o existe (`/next`, `/cache`â€¦).** Outro plugin jÃ¡ usava o nome. O mod registra um nome alternativo: `/next-steps`, `/ck-cache`, `/ck-keepwarm`, `/ck-board`, `/ck-handoff`, `/recording`, `/goal-meter` ou `/collision-guard`.

**Os valores em dÃ³lar sÃ£o cobrados?** NÃ£o na assinatura: ali eles viram consumo dos seus limites de 5 h e semanal. Os valores sÃ£o uma estimativa pelo preÃ§o da API, Ãºteis para comparar o que custa mais.

**Posso usar sÃ³ alguns?** Sim. Instale apenas os que quiser (`claude plugin install <mod>@5-mods`) ou desligue cada um pelo comando dele (`/guard off`, `/next off`â€¦).

**Funciona no app Desktop?** Sim, na aba *Code*. A linha acima do prompt com botÃµes Ã© desenhada no terminal; no Desktop, Cache Keeper, Recording Mode e Goal Meter mostram um rÃ³tulo no rodapÃ©, e os comandos de todos funcionam normalmente.

**O Recording Mode garante que nada vaze?** NÃ£o. Ele mascara por padrÃµes (e-mails, chaves, valores, palavras de negÃ³cio em inglÃªs) e fecha arquivos sensÃ­veis, mas texto livre pode escapar. Revise o vÃ­deo antes de publicar.

**Mudei o cÃ³digo de um mod e nada mudou.** O Claude Code roda uma **cÃ³pia** feita na instalaÃ§Ã£o. Suba a versÃ£o no `plugin.json`, rode `claude plugin marketplace update 5-mods` e `claude plugin update <mod>@5-mods`, e abra um chat novo. O [CUSTOMIZE.md](CUSTOMIZE.md) tem o passo a passo.

## LicenÃ§a

MIT â€” ver [LICENSE](LICENSE).

---

Projeto ARCKHÉ