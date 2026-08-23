# Desenvolvimento

Registro das decisões do projeto e do porquê delas. A intenção é que quem voltar
aqui (inclusive o autor, meses depois) não refaça caminho já andado nem desfaça
uma escolha sem saber o que ela resolvia.

O `CLAUDE.md` diz **como** mexer no código. Este arquivo diz **por quê** ele
está assim.

---

## Origem

O app nasceu como "Caderno de Tatame": um único `index.html` com tema escuro,
fontes carregadas do Google Fonts e progresso guardado em `window.storage`. Em
2026-08-23 foi renomeado para **OSS**, ganhou identidade visual nova e passou a
viver em <https://github.com/brittog/oss-bjj>.

O motor nunca mudou: SM-2 simplificado, baralho semente de 40 cards, quatro notas,
import/export em JSON. Todo o trabalho desde então foi de aparência, persistência
e empacotamento.

---

## Decisões

### 1. Um arquivo, sem build

Mantido de propósito. Sem bundler, sem `package.json`, sem dependências: o app
abre por `file://`, funciona offline e cabe num anexo de e-mail. Qualquer
proposta que quebre isso precisa pagar o próprio custo.

A única concessão foi a pasta `fonts/` ao lado — avaliamos embutir os `woff2` em
base64 para manter arquivo único, mas os diffs do git ficariam ilegíveis
(uma linha de centenas de KB por fonte). Vencedor: pasta separada, HTML legível.

### 2. Fontes auto-hospedadas, nenhuma requisição ao Google

Requisito desde o começo. Os `@font-face` declaram `unicode-range` por subset
para o navegador baixar só o que usar — `latin-ext` só desce se aparecer um
caractere dessa faixa.

### 3. A saga da tipografia

Três voltas até assentar. Vale registrar porque duas delas parecem
retrocesso sem o contexto.

**Sedgwick Ave Display quase invisível (`713ab66`).** A escolha original do autor
foi Sedgwick Ave Display para títulos. Ela entrou só no wordmark, no título do
modal e na tela de fila vazia — os dois últimos raramente à vista. Pior: "Oss",
em caixa mista, usa O-s-s, as três letras mais redondas e menos características
da fonte. O resultado não parecia a fonte escolhida, e a queixa foi justa.

**Sedgwick espalhada demais (`0e725c4`).** A correção foi levá-la para abas,
títulos de posição, botão de revelar e rótulos das notas. Também errado: é traço
de marcador, não sustenta rótulo pequeno nem caixa-alta espacejada. Reprovada
pelo autor com o diagnóstico certo — "ela é ruim para usos que não sejam display".

**Assentou (`b003b4e`, `c9a5e88`).** Sedgwick **só no wordmark**. Corpo e UI em
IBM Plex Sans, escolhida contra queixas específicas à Fira Sans (arredondada,
jocosa, alongada verticalmente): a Plex tem esqueleto humanista com terminais
retos e curvas achatadas. IBM Plex Mono nos números, por ser da mesma família.

Descartadas no caminho: Alegreya Sans (lírica demais), Libre Franklin e Source
Sans 3 (comparadas lado a lado com a Plex em texto real do app).

**Nunca** aplique `text-transform:uppercase` ou `letter-spacing` na Sedgwick: a
minúscula dela já é desenhada como versalete e espacejar traço de marcador
desmancha a ligadura visual das letras.

### 4. O "OZZ" é intencional

O S maiúsculo da Sedgwick é um zigue-zague que lê como Z, então "OSS" em caixa
alta parece "OZZ". Isso foi medido, mostrado ao autor com espécime renderizado, e
**a decisão foi manter**. Chegamos a trocar a fonte por Permanent Marker
(`4da7566`), que resolvia a legibilidade — e foi revertida (`c9a5e88`) por ser
"clichê e infantil". O caráter valeu mais que a leitura literal.

Não "conserte" isso.

### 5. Cores de faixa como sistema

Os destaques usam as cores das faixas em dois eixos:

- **Tipo do card → cor**, no chip e na borda esquerda da linha do Baralho.
  mecânica=azul, problema=marrom, gatilho=roxa, conceito=preta.
- **Notas → progressão de faixa.** Os quatro botões são pedaços de faixa com
  ponteira preta, na ordem branca → azul → roxa → marrom, que espelha o quanto
  você "graduou" naquele card. O botão branco mantém ponteira preta, como um
  quimono de verdade.

O wordmark é `--grafite` (`#31353a`), cor de faixa preta já surrada, e não preto
puro. Ele fica logo acima da ponteira em `--preta` (`#12151a`): é o contraste
entre as duas que vende o "gasto" — sem uma preta de verdade por perto, grafite
sozinho só pareceria cinza escuro.

### 6. Trama de quimono, puxada para baixo duas vezes

O fundo tem duas grades finas cruzadas mais uma diagonal quase invisível. Começou
em alfa `.038`, chegou a aparecer em botões e na barra de progresso, e foi
reprovada por "muito destacada". Hoje está em `.016` (diagonal `.007`) e **só no
fundo**. De perto ainda lê como tecido; de longe parou de vibrar.

### 7. Persistência em cascata

O app original só sabia gravar em `window.storage`, que existe apenas quando ele
roda como Artifact. Fora disso o progresso vivia em memória e sumia ao recarregar
— um bug silencioso, porque nada avisava.

Hoje `sGet` cascateia `window.storage` → `localStorage` → memória, e `sSet` para
no primeiro nível disponível. A assimetria é de propósito: dá migração de graça
do progresso local para o Artifact.

As chaves seguem `bjj-deck` / `bjj-meta`, da época do nome antigo. Renomear
apagaria o progresso de quem já usa, e ninguém escreveu migração.

### 8. Sem backend

Avaliado e recusado. A pergunta que decidiu foi "você quer o mesmo baralho no
celular e no computador?" — a resposta foi não, o uso é primariamente no celular.
Supabase custaria login, dependência de rede e o fim do "abre offline no
vestiário", para resolver um problema que não existe neste uso.

Se um dia o uso virar multi-dispositivo, aí sim: são 11 KB de JSON, RLS por
usuário, chave anon no cliente sem problema. Até lá, a defesa é export manual
mais o lembrete automático.

### 9. Celular como alvo principal (`a1b4788`)

Hospedagem própria em subdiretório, então **todos os caminhos são relativos** e a
URL precisa terminar em barra. `manifest.json` e ícones fazem "Adicionar à Tela
de Início" abrir em tela cheia. Atalhos de teclado ("espaço", "1 2 3 4") somem sob
`(hover:none) and (pointer:coarse)`.

O lembrete de backup existe por causa de um risco concreto: o Safari descarta
storage de sites não visitados por alguns dias, e num app de revisão espaçada
sumir por uma semana é comportamento normal. Sem o aviso, o primeiro sinal de
problema seria o baralho já vazio.

### 10. Nada pessoal no repo público

O texto da aba Progresso e dois cards semente citavam uma lesão específica do
autor. Foram generalizados mantendo o conselho (priorizar defesa e fuga, rolar
leve). Cuidado ao mexer na semente: **quem já tem baralho salvo mantém o texto
antigo**, porque `seedDeck()` só roda em instalação nova ou "Restaurar padrão".

---

## Coisas que foram medidas, não supostas

Para não refazer o teste:

- **`localStorage` funciona por `file://` no Chrome** (origin literal `file://`).
  Abrir o arquivo direto não perde progresso. Mas todos os arquivos locais
  compartilham essa mesma origem.
- **O app grava mesmo:** 40 cards, ~11 KB em `bjj-deck`, mais `bjj-meta`.
- **`localStorage` é por origem.** `file://`, `localhost:8000` e o domínio de
  produção são três cofres separados, e o app não detecta a troca — só semeia 40
  cards novos, como se fosse a primeira vez.
- **Chrome headless trava o viewport em 500px.** `--window-size=390,844` não
  testa celular: o layout sai a 500px e a imagem só é recortada. Para largura de
  telefone de verdade, use um `<iframe width="390">` e meça lá dentro. A 390px
  o layout está limpo, sem overflow horizontal.
- **IBM Plex Sans do Google é um arquivo variável só** (eixo `wght` 100–700). A
  API devolve o mesmo `woff2` para cada peso pedido — pedir 400/500/600/700 baixa
  quatro cópias idênticas. Um arquivo por subset, `font-weight:100 700`, e nada
  acima de 700.
- **Permanent Marker é Apache 2.0**, não OFL, e só tem subset latin.

---

## Ideias para depois

Anotadas em 2026-08-23, sem prazo. Cada uma vem com o que ela esbarra, para a
avaliação não começar do zero.

### Seletor de faixa atual

Escolher a própria faixa, mudando a cor do wordmark e o tema do app. Os tokens
já existem (`--branca`, `--azul`, `--roxa`, `--marrom`, `--preta`) e a escolha
caberia em `meta`.

O que precisa ser resolvido antes de implementar: **as cores de faixa já estão
ocupadas com dois outros significados** (decisão 5). Elas codificam o tipo do
card e a progressão das quatro notas. Se a faixa do usuário virar cor de tema,
um faixa-roxa passa a ver roxo como "eu" e como "gatilho" e como a nota "bom" —
três sentidos na mesma cor. Provavelmente exige separar o tema da paleta
semântica, e não só trocar variáveis.

Dois detalhes menores: faixa branca como cor de tema não funciona sobre papel
branco, e o wordmark hoje é `--grafite` de propósito, para ler como faixa preta
surrada ao lado da ponteira (decisão 5) — colori-lo com a faixa do usuário
desfaz isso.

### Sincronização entre dispositivos com Supabase

Já avaliado e adiado uma vez (decisão 8), então o que falta não é análise, é o
gatilho: **o uso virar multi-dispositivo**. Enquanto for só celular, o custo
(login, dependência de rede, fim do "abre offline no vestiário") não se paga.

Quando for a hora: são ~11 KB de JSON por baralho, RLS por usuário, chave anon no
cliente sem problema. O ponto sensível é que hoje `sGet`/`sSet` cascateiam com
escrita síncrona e local; sincronizar traz conflito de versão entre dispositivos,
que o modelo atual não tem onde representar.

---

## Em aberto

- Links de referência sobre currículo de BJJ, para atualizar os cards existentes
  e criar novos. Lembrar de mexer em `seedDeck()` e em
  `curriculo-faixa-azul-bjj.md` no mesmo commit.
- Confirmar no celular, depois de hospedar: a barra final na URL e o sumiço dos
  atalhos de teclado (a media query de toque não é emulável por linha de comando).
