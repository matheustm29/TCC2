# Anotações dos avaliadores

Extraídas dos dois PDFs devolvidos pela banca, em 02/12/2026.

* **Avaliador 1** — `2026s02_TCC2_MatheusFerreira_-_Anotado_por_Alexandre_Feitosa.pdf`,
  116 anotações, autor `alexandreromolo`. Marcações de texto e notas adesivas.
* **Avaliador 2** — `2026s02_TCC2_MatheusFerreira_Sugestoes.pdf`, 18 anotações em
  caixas de texto. É uma versão rasterizada, sem camada de texto, então cada nota
  foi localizada pelo recorte da região da página.

A numeração de página citada aqui é a do PDF, não a do rodapé.

---

## Avaliador 1 — por tipo

### A. Tabelas 1 a 6 viram Quadros, e as demais são renumeradas (54 marcações)

É a mudança de maior alcance, e explica sozinha quase metade das anotações.

Pela ABNT, quadro é a ilustração de conteúdo predominantemente textual, fechada
nas laterais; tabela é a de dados numéricos, aberta nas laterais. As seis
primeiras são todas descritivas e estão todas na metodologia:

| Hoje | Vira | Conteúdo |
| --- | --- | --- |
| Tabela 1 | Quadro 1 | Bibliotecas empregadas e respectivas funções |
| Tabela 2 | Quadro 2 | Correspondência entre fases do CRISP-DM e componentes |
| Tabela 3 | Quadro 3 | Distribuição dos testes automatizados por módulo |
| Tabela 4 | Quadro 4 | Colunas dos arquivos originais, por grupo |
| Tabela 5 | Quadro 5 | Defeitos identificados nos dados e tratamento |
| Tabela 6 | Quadro 6 | Variáveis derivadas na etapa de preparação |

Com isso, as tabelas de resultados recuam seis posições:

| Hoje | Vira |
| --- | --- |
| Tabela 7 | Tabela 1 |
| Tabela 8 | Tabela 2 |
| Tabela 9 | Tabela 3 |
| Tabela 10 | Tabela 4 |
| Tabela 11 | Tabela 5 |
| Tabela 12 | Tabela 6 |
| Tabela 13 | Tabela 7 |
| Tabela 14 | Tabela 8 |
| Tabela 15 | Tabela 9 |
| Tabela 16 | Tabela 10 |

O template já tem o float `quadro` e o comando `\incluirlistadequadros`, hoje
comentado no `main.tex`. A renumeração é automática, porque tudo é referência
cruzada por `\ref`.

### B. Falta citação de referência (cerca de 25 notas adesivas)

Páginas 15 a 20 (fundamentação), 31. São afirmações conceituais apresentadas sem
fonte. A mais citada, apontada também pelo Avaliador 2:

> "o código é o instrumento de medida, e um resultado só vale o quanto vale o
> programa que o produziu" (p. 16)

### C. Travessão separando partes da frase (8 marcações)

O avaliador associa o uso a texto gerado por IA e pede para evitar. Trechos
marcados, nas páginas 20, 29, 40, 45, 46 e 49:

* p. 20 — dois travessões a trocar por "`, tais como:`" e por vírgula
* p. 29 — "— uma para cada equipe — e"
* p. 40 — "— mesmos elencos, mesmo calendário e mesmo regulamento —"
* p. 45 — "— gols são contagens, cada clube possui capacidades distintas…"
* p. 46 — "— o que eleva a acurácia —" e "— resultado que conecta a etapa preditiva…"
* p. 49 — "— que recebe sistematicamente menos cartões amarelos que o visitante —"
  e "— resultado que ilustra concretamente a inadequação da acurácia…"

Na p. 4 há ainda uma marcação no resumo com a mesma observação.

### D. Conceitos e siglas em nota de rodapé, com referência (7 marcações)

`pipeline` (p. 18), `p-valores` (p. 20), `TCC` (p. 21), `notebook` (p. 21),
`CSV` (p. 21), `bootstrap` (p. 25), `SHA-256` (p. 26), `L-BFGS-B` (p. 32).

Para as siglas, pede o significado na primeira ocorrência, no idioma original e
traduzido.

### E. Título repetido dentro da figura (7 marcações)

As figuras trazem o título desenhado dentro da imagem e de novo na legenda. Pede
para retirar o de dentro e deixar só a legenda. Figuras nas páginas 34, 37, 40
(duas), 41, 45 e 46.

### F. Figura no meio do parágrafo (4 notas)

Páginas 17, 22, 37 e 34. Pede a figura isolada do texto e próxima de onde foi
citada.

### G. Referência cruzada clicável (4 marcações, p. 13)

"Capítulo 2", "Capítulo 3", "Capítulo 4" e "Capítulo 5" na organização do
trabalho estão como texto solto. Devem usar `\ref` para virar link.

### H. Itálico (3 marcações)

`Pipeline` (p. 17), `pipelines` (p. 18), `pipeline` (p. 49).

### I. Listagem fora das margens (2 notas, p. 25 e p. 29)

As Listagens 2 e 3 estouram a margem do documento.

### J. Individuais

* **p. 2** — `Prof.` na folha de rosto deve ser **`Prof. Me.`** (o orientador).
* **p. 4** — "por cento" no resumo, duas vezes, deve ser **`%`**.
* **p. 4** — o resumo deve dar visão geral de todo o documento, incluindo a
  revisão da literatura, e não só dos resultados alcançados.
* **p. 5** — corrigir o abstract conforme o novo resumo.
* **p. 11** — "única alteração do período": quais foram as outras? cabe citá-las.
* **p. 26** — "os arquivos os arquivos" duplicado.
* **p. 24** — ajuste de pontuação ("a" → ". A").
* **p. 49** — a conclusão generaliza além da Premier League; restringir ao
  contexto estudado.

---

## Avaliador 2 — as 18 caixas

| # | Pág. | Onde | O que diz |
| --- | --- | --- | --- |
| 1 | 4 | resumo, "partidas decididas" | risco sobre "decididas" |
| 2 | 4 | resumo, "a parte de cima da tabela" | trocar por "superior" |
| 3 | 4 | resumo, "da parte de baixo" | trocar por "inferior" |
| 4 | 11 | "(Premier League, 2024)" | ver a citação PREMIER LEAGUE, 2024 |
| 5 | 14 | lista de mecanismos, "apoio da torcida" | acrescentar "clubes com menor torcida" |
| 6 | 16 | início da Seção 2.3 | revisar a frase do código como instrumento de medida |
| 7 | 17 | Figura 1, CRISP-DM | "após a implantação, o ciclo termina?" — o anel externo está aberto |
| 8 | 19 | Equação 1 | identificar na equação o ataque do mandante e a defesa do visitante |
| 9 | 23 | Listagem 1, linha 5 | `df` = dataframe? explicar |
| 10 | 24 | Tabela 2 | margens da tabela estouram |
| 11 | 34 | Figura 3, barras de teste | "uma temporada?" — o bloco de teste não está explicado |
| 12 | 35 | Tabela 7, n do teste binomial | por que 3190? |
| 13 | 35 | Tabela 7, coluna p | "resultados iguais?" — três linhas com o mesmo < 10⁻¹⁹ |
| 14 | 38 | Tabela 10 | e o Manchester City? não aparece na lista |
| 15 | 38 | Figura 5 | identificar o outlier abaixo da linha de identidade |
| 16 | 39 | Tabela 11 | outras causas da oscilação: investimentos, lesões, transferências, clima |
| 17 | 40 | Figura 6 | quando o VAR passou a ser adotado? |
| 18 | 46 | Figura 12, calibração | por que o gradient boosting se comporta assim nas pontas? |

---

## Convergências entre os dois

* A frase "o código é o instrumento de medida…" (p. 16): um pede citação, o
  outro pede reescrita.
* As margens: o Avaliador 1 aponta as listagens (p. 25 e 29), o Avaliador 2
  aponta a tabela da p. 24.
* O resumo (p. 4) recebe pedidos dos dois.

## Pontos que merecem discussão antes de aplicar

* **Riscar "decididas" no resumo (Avaliador 2, nº 1).** Os 58,09% são a
  proporção entre os jogos que tiveram vencedor. Sem a palavra, a frase passa a
  dizer que o mandante vence 58% de todas as partidas, o que é falso: a
  proporção sobre o total é 44,33%. Vale confirmar a intenção dele.
* **Travessões (Avaliador 1).** O orientador já tinha pedido linguagem mais
  simples e menos travessão no Capítulo 3.5. O pedido é coerente, mas vale
  decidir se a troca é feita em todo o texto ou só nos trechos marcados.

---

## Estado

### Feito em 02/12/2026

* **Seção A, quadros.** Tabelas 1 a 6 convertidas no float `tabframed`, com
  moldura fechada nas laterais. Lista de Quadros no pré-texto. Tabelas de
  resultados renumeradas de 7-16 para 1-10, conferido contra as anotações.
* **Seção C, travessões.** As 14 ocorrências, em 8 construções, reescritas em
  todo o texto, e não só nos trechos marcados. Zero travessões de prosa
  restantes. Os `---` que sobram são marcadores de "sem valor" em células de
  tabela geradas por script.
* **Dois-pontos no meio de frase.** A anotação 4 do Avaliador 1, no resumo,
  marca um dois-pontos com a mesma observação dos travessões. Varridos os
  cinco capítulos mais o resumo e o abstract: 58 reescritos. Os 10 que
  permanecem abrem lista ou equação, uso corrente e não assinalado.
* **Arrastados junto**, por estarem nas mesmas frases:
  * "por cento" vira `\%` no resumo e no abstract (Avaliador 1, p. 4);
  * "da parte de baixo para a parte de cima" vira "da parte inferior para a
    parte superior" (Avaliador 2, nº 2 e 3);
  * "os arquivos os arquivos" duplicado, na metodologia (Avaliador 1, p. 26).

### Feito em 02/12/2026, segunda rodada

Depois da defesa, com a lista consolidada que a banca passou.

* **Folha de aprovação.** Data da defesa e os três signatários. Titulação do
  orientador corrigida para Mestrado, aqui e na folha de rosto.
* **Seção B, referências.** As 15 notas de "falta citação" foram atendidas.
  Quatorze usam referências que já estavam na bibliografia e ficaram sem
  chamada no ponto certo. Só uma exigiu fonte nova: a verossimilhança
  perfilada, agora com Venzon e Moolgavkar (1988).
* **Seção E, título repetido.** Onze figuras perdem o título interno. Fica o
  volume_ofensivo, cujo texto do topo rotula os dois painéis.
* **Seção F, figura no meio do parágrafo.** As doze figuras passam de `[htb]`
  para `[tbp]`, e os limites de flutuante foram afrouxados para que não
  migrem para longe da citação.
* **"Margem de erro para cada item".** Seção nova na conclusão, reunindo os
  intervalos e separando as estimativas estreitas daquelas cujo intervalo
  contém o zero.
* **Jargões de IA.** Além dos travessões e dois-pontos da primeira rodada,
  oito expressões de preenchimento reescritas.
* **Cleber, anel do CRISP-DM.** Fechado. Eram quatro arcos de 70 graus com
  vãos de 20; agora são quatro de 90 que se encostam.
* **Cleber, p-valores iguais.** Não eram. O formatador arredondava os três
  para `<10^-19`. Agora sai a mantissa: 3,2, 6,5 e 2,1 vezes 10⁻²⁰.
* **Cleber, 3190 × 4180.** Explicado no texto. São os 990 empates, que o
  teste binomial condicional deixa de fora.
* **Cleber, VAR.** Estreou em 2019/20, a mesma temporada das primeiras
  partidas sem público. Entra nos resultados, nas limitações e nos trabalhos
  futuros, com a fonte da liga.
* **Cleber, juntar as equações.** Entra nos trabalhos futuros.

### Feito em 02/12/2026, terceira rodada

Fechadas as pendências restantes.

* **D, conceitos e siglas.** Oito notas de rodapé com fonte: `pipeline`,
  p-valor, `notebook`, `CSV`, `bootstrap`, `SHA-256`, `L-BFGS-B`, mais a
  forma extensa de TCC na primeira ocorrência. Cinco referências novas,
  todas conferidas: Efron (1979), Byrd et al. (1995), FIPS 180-4, RFC 4180 e
  Rule et al. (2019).
* **G, referência cruzada.** As chamadas já usavam `\ref`, mas o hyperref
  marcava como link só o número, com 8pt de largura. Seis comandos novos
  embrulham rótulo e número, e a área clicável passa a 51pt. Aplicado às 95
  chamadas do texto.
* **H, itálico** em `pipeline`, nas quatro ocorrências em texto corrido.
* **I, listagens fora das margens.** A moldura é desenhada `framesep` para
  fora do corpo e passava 6,2pt da margem. Com `xrightmargin` param em
  537,6pt, contra 538,6pt da margem.
* **J.** O resumo e o abstract ganham a revisão da literatura em quatro
  frentes, e o resumo fica com 495 palavras, dentro do limite da ABNT. A
  página 11 passa a dizer quais foram as outras alterações de 2020/21. A
  conclusão ganha um parágrafo restringindo o alcance à Premier League.
* **Figura do reajuste em blocos** separada, agora Figura 4, com legenda
  própria. A função foi dividida em duas no código.
* **Cleber nº 5**, clubes de menor torcida, acrescentado ao mecanismo de
  apoio da torcida.
* **Cleber nº 9**, `df` explicado em nota de rodapé como \textit{dataframe}.
* **Cleber nº 11**, o texto agora diz que o bloco de teste é sempre uma
  temporada completa, com 380 partidas, e nomeia as cores das barras.
* **Cleber nº 14**, Manchester City. Ele é o 17º de 28 em diferencial, com
  0,359 ponto, por efeito de teto: faz 2,048 pontos por jogo como visitante,
  a melhor marca do recorte. Explicado no texto.
* **Cleber nº 15**, o outlier é o Ipswich, com 0,368 em casa contra 0,789
  fora, em uma única temporada de amostra. Explicado no texto.
* **Cleber nº 16**, investimento, renovação de elenco, lesões e clima
  entram como causas alheias ao Fator Casa na oscilação anual.

### Em aberto

Dois pontos, os dois dependendo de resposta da banca:

* **Avaliador 2, nº 1**, riscar "decididas" no resumo. Não aplicado de
  propósito: sem a palavra a frase fica incorreta, porque 58,09\% é a
  proporção entre os jogos com vencedor e sobre o total seria 44,33\%.
* **Avaliador 2, nº 4**, "ver a citação PREMIER LEAGUE, 2024". A entrada
  existe e a chamada compila. Pode ser o formato, pode ser que a fonte seja
  fraca para a afirmação de superlativo que sustenta.

* **Avaliador 2, nº 10**, margens da tabela da página 24. Medido no PDF
  atual: nenhuma tabela ultrapassa a margem. O estouro era das listagens,
  já corrigido, e provavelmente foi disso que se tratava.
