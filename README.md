# OSS

Ferramenta de repetição espaçada para jiu-jitsu. Um arquivo, sem build, sem
servidor, sem dependências: abre e treina.

O app afia o lado **declarativo** do jiu-jitsu — nomes, sequências e "quando ele
faz X, eu faço Y". O lado motor se constrói no tatame.

## Rodando

```sh
python3 -m http.server 8000   # depois abra http://localhost:8000
```

Um servidor local é necessário porque as fontes são carregadas de `fonts/`;
abrindo o `index.html` direto pelo `file://` o Chrome bloqueia os `woff2` e a
tipografia cai no fallback do sistema. O resto do app funciona normalmente.

## Como funciona

- **Agendamento:** SM-2 simplificado. Quatro notas — *De novo · Difícil · Bom ·
  Fácil* — ajustam o `ease` e o intervalo do card. Card errado volta pra fila na
  mesma sessão.
- **Limite:** 20 cards novos por dia, mais tudo que estiver vencido.
- **Progresso:** guardado em `localStorage` (ou em `window.storage`, se rodando
  como Artifact). Nada sai da sua máquina.
- **Backup:** *Baralho → Exportar backup* gera um JSON. Use antes de trocar de
  navegador — `localStorage` é por origem e some se você limpar os dados do site.

## Atalhos

| Tecla | Ação |
|---|---|
| `espaço` | revelar o verso |
| `1` `2` `3` `4` | De novo · Difícil · Bom · Fácil |

## Cards

O baralho semente tem 40 cards cobrindo o currículo de faixa branca → azul (veja
`curriculo-faixa-azul-bjj.md`). Cada card tem uma **posição** e um **tipo**:

| Tipo | Para quê | Cor |
|---|---|---|
| `mecânica` | o passo-a-passo de uma técnica | azul |
| `problema` | "ele fez X, e agora?" | marrom |
| `gatilho` | escolha rápida sob pressão | roxa |
| `conceito` | princípio que atravessa posições | preta |

Escreva o verso **com suas palavras**. Copiar a legenda de um vídeo cria a
ilusão de saber; descrever como *você* faria é o que gruda.

## Design

Papel branco com a trama do quimono ao fundo. O wordmark em Sedgwick Ave
Display, caixa alta, num grafite de faixa preta desbotada; texto e UI em IBM
Plex Sans e números em IBM Plex Mono — todas auto-hospedadas em `fonts/`,
nenhuma requisição para o Google. A display fica restrita ao wordmark: traço de
marcador não sustenta corpo de texto nem rótulo pequeno. Os destaques usam as cores das faixas, e as
quatro notas são pedaços de faixa com ponteira preta, na progressão
branca → azul → roxa → marrom.

## Licenças

Código sob MIT (veja `LICENSE`). As fontes são SIL OFL 1.1 e vão com suas
licenças em `fonts/OFL-*.txt`.
