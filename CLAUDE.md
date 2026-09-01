# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é

OSS é uma ferramenta de repetição espaçada para jiu-jitsu, escrita em português
do Brasil. **Toda a interface, os comentários do código e as mensagens de commit
são em pt-BR** — mantenha assim.

## Rodando e verificando

Não há build, bundler, gerenciador de pacotes nem suite de testes. O projeto é
HTML/CSS/JS puro em um arquivo.

```sh
python3 -m http.server 8000        # http://localhost:8000
```

Abrir por `file://` também funciona (inclusive as fontes e o `localStorage`),
mas prefira o servidor: é o mais próximo de como o app é hospedado.

Como não há testes, **verifique mudanças renderizando de verdade**. Chrome
headless resolve:

```sh
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$CHROME" --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=2 \
  --window-size=760,900 --virtual-time-budget=5000 \
  --screenshot=/tmp/oss.png http://localhost:8000/index.html
```

Para checar sintaxe do JS sem abrir o navegador:

```sh
node --check <(sed -n '/^<script>$/,/^<\/script>$/p' index.html | sed '1d;$d')
```

Duas armadilhas do headless, já pagas antes:

- **O viewport tem mínimo de 500px.** `--window-size=390,844` não reproduz um
  celular: o layout sai a 500px e a imagem é só recortada. Para testar largura
  de telefone de verdade, carregue o app dentro de um `<iframe width="390">` e
  meça `contentDocument.documentElement.scrollWidth` lá dentro.
- **Não dá para emular `pointer:coarse`** por linha de comando. A media query
  que esconde os atalhos de teclado só se confirma num celular real.

Para exercitar um estado específico sem clicar, gere uma cópia temporária com um
script injetado antes de `</body>` — as variáveis de topo (`deck`, `session`,
`meta`, `CAP`, `hasLS`) são acessíveis de outro `<script>`:

```sh
sed 's|</body>|<script>setTimeout(()=>{session.revealed=true;renderReview()},900)</script></body>|' \
  index.html > __prev.html      # `__prev*.html` está no .gitignore
```

## Arquitetura

`index.html` (~900 linhas) é o aplicativo inteiro: `<style>`, markup e `<script>`
clássico, sem módulos nem dependências. As seções são delimitadas por comentários
`/* ---------- Nome ---------- */`; use-os para navegar.

**Estado.** Três objetos de topo no `<script>`: `deck` (array de cards),
`meta` (streak, `doneToday`, `dueAtStart`, `lastExport`) e `session` (fila da
sessão atual + flag `revealed`). Não há framework nem reatividade — cada mutação
chama `persist()` e depois as funções `render*` afetadas à mão. Se você mudar
algo que aparece em mais de uma aba, confira se todos os `render*` certos são
chamados; `grade()` é o caminho mais fácil de esquecer, porque ele atualiza a
fila sem passar por `renderAll()`.

**Agendamento.** SM-2 simplificado em `schedule()`, com `previewInterval()`
espelhando a mesma matemática só para rotular os botões. Se mexer num, mexa no
outro. Nota "de novo" não reagenda para outro dia: recoloca o card na fila da
sessão.

**Persistência — o ponto mais delicado.** `sGet`/`sSet` caem em cascata:

1. `window.storage` — existe só quando o app roda como Artifact;
2. `localStorage` — o caso normal (arquivo local, servidor, hospedagem);
3. memória — último recurso, e aí o banner de aviso aparece.

A leitura cascateia mas a escrita para no primeiro nível disponível. Isso é
intencional: dá migração de graça do progresso local para o Artifact.

As chaves são `bjj-deck` e `bjj-meta`, herdadas de quando o app se chamava
"Caderno de Tatame". **Não as renomeie** — trocar a chave apaga o progresso de
quem já usa, e não há migração escrita.

`localStorage` é por origem. `file://`, `localhost:8000` e o domínio de produção
são três cofres separados; o app não detecta a troca, só semeia 40 cards novos.
Vale avisar o usuário quando a hospedagem mudar.

**Baralho semente.** `seedDeck()` traz 40 cards cobrindo faixa branca → azul e
espelha `curriculo-faixa-azul-bjj.md`. Ao mexer nos cards, **atualize os dois no
mesmo commit**. Editar a semente não afeta quem já tem baralho salvo — só vale
para instalação nova ou "Restaurar padrão".

## Design

**Fontes auto-hospedadas em `fonts/`, nenhuma requisição ao Google** — isso é
requisito, não detalhe. Os `@font-face` no topo do `<style>` declaram
`unicode-range` por subset (latin / latin-ext) para o navegador só baixar o que
usar. A IBM Plex Sans é **um único arquivo variável** (eixo `wght` 100–700)
declarado com `font-weight:100 700`; não existe peso acima de 700.

Três papéis, e a fronteira importa:

| Uso | Fonte |
|---|---|
| wordmark OSS e só ele | Sedgwick Ave Display (`--display`) |
| texto, UI, rótulos | IBM Plex Sans (`--sans`) |
| números, intervalos, streak | IBM Plex Mono (`--mono`) |

A Sedgwick é traço de marcador: **não a use fora do wordmark**. Já foi tentada em
abas, títulos de posição e botões — some a legibilidade. Ela também não aceita
`text-transform:uppercase` nem `letter-spacing`; a minúscula dela já é desenhada
como versalete. E saiba que o **S maiúsculo dela lê como Z** — "OSS" em caixa
alta parece "OZZ". Isso é escolha deliberada do dono do projeto, não bug.

**Cores de faixa são um sistema, não enfeite.** O tipo do card determina a cor em
dois lugares — o chip no card e a borda esquerda da linha no Baralho — via
`tipoClass()`, que normaliza o acento (`mecânica` → `t-mecanica`). Tipo
desconhecido cai em `t-conceito`. Os quatro botões de nota são pedaços de faixa
com ponteira preta, na progressão branca → azul → roxa → marrom, que espelha o
quanto você "graduou" naquele card. Ao adicionar um tipo de card, acrescente
a cor correspondente **e** inclua-o em `TIPOS`.

O fundo tem a trama do quimono (duas grades finas cruzadas + diagonal quase
invisível) com alfas na casa de `.016`. Ela já foi forte demais e foi puxada para
baixo de propósito — não a use em botões ou na barra de progresso.

## Publicação

**No ar em https://oss.britto.cloud** (Hostinger). Antes vivia em
`walterbgaspar.adv.br/oss/` com upload manual; migrado em 01/09/2026 pro
subdomínio próprio, com deploy automático — ver abaixo. O endereço antigo
redireciona (301, configurado no hPanel, não por `.htaccess`) — precisou de
**duas regras**, com e sem barra final (`/oss` e `/oss/`), porque só a
versão sem barra pegava tráfego de início; um link normal de verdade
(favorito, busca) quase sempre usa a barra.

Todos os caminhos (`fonts/`, `icons/`, `manifest.json`) são relativos, o que
sobrou útil mesmo agora que o app vive na raiz do domínio (era exigido pra
funcionar em subdiretório). **Se algum dia voltar a rodar em subdiretório, a
URL precisa terminar em barra** — `exemplo.com/oss/`, não `exemplo.com/oss` —
ou tudo resolve contra a raiz do domínio e dá 404.

`localStorage` é por origem — quem usava o app em `walterbgaspar.adv.br/oss/`
não vê o baralho salvo em `oss.britto.cloud` (ver nota de persistência acima).

**Deploy é automático**: `.github/workflows/deploy.yml` sobe `index.html`,
`manifest.json`, `fonts/` e `icons/` por FTP a cada push na `main` (lista
explícita — nada além disso chega ao servidor). Requer os secrets
`FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` e `FTP_REMOTE_DIR`
(`/public_html/oss/` — **relativo à raiz da conta FTP**, não o caminho
completo que o hPanel mostra, que é outra coisa e não funciona aqui).
`protocol: ftp` (não `ftps`) porque FTPS trava nessa conta Hostinger com
timeout de conexão. Testar com `workflow_dispatch` + `dry_run: true` antes de
confiar num push.

Os ícones em `icons/` são gerados renderizando um HTML com o wordmark no Chrome
headless e reduzindo com `sips`; não há binário de design no repo.

## Licenças

Código MIT. As fontes são SIL OFL 1.1 e **a licença de cada uma precisa continuar
viajando junto** em `fonts/OFL-*.txt` — é exigência da OFL. Ao trocar de fonte,
troque o arquivo de licença também.
