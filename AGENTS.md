# AGENTS.md

Guia para agentes de IA que trabalham neste repositório. O conhecimento detalhado do projeto
está em [`.harness/steering/`](.harness/steering/). Leia o arquivo correspondente antes de
mexer na área que ele cobre.

| Arquivo | Quando ler |
|---|---|
| [`product.md`](.harness/steering/product.md) | Contexto do TCC, autores, tema, padrão ABNT |
| [`structure.md`](.harness/steering/structure.md) | Onde fica cada parte do documento, convenções de labels e citações |
| [`tech.md`](.harness/steering/tech.md) | Pacotes, compilação, limpeza, troubleshooting |
| [`orientador.md`](.harness/steering/orientador.md) | Checklist de revisão acadêmica; use ao revisar ou escrever texto |

## O projeto

TCC de Engenharia da Computação (IFF Campos-Centro), em LaTeX com a classe `abntex2`:
**"Comparativo de Redes Neurais Artificiais para Identificação de Imagens"**. Compara os
detectores YOLOv5, YOLOv8, YOLO11, SSD e Faster R-CNN (precisão, *recall*, F1, mAP@0.5,
mAP@0.5:0.95, tempo de treino e de inferência), treinados no Google Colab em GPU Tesla T4
e Blackwell G4.

- Entrada: `Principal.tex`. Capítulos em `textual/t1-introducao.tex` … `t6-conclusoes.tex`.
- Bibliografia: `Referencias.bib`. Figuras: `media/`.
- Pacotes novos vão em `pendencias.tex`, não em `configuracao.tex`.
- Seções são ligadas/desligadas comentando o `\input{}` em `Principal.tex`; nunca apague a linha.

## Regras de escrita (prosa do TCC)

- Português do Brasil, formal e impessoal (3ª pessoa: "utilizou-se", "observou-se").
- Tempo verbal: Fundamentação no presente; Trabalhos Relacionados, Metodologia e Resultados
  no passado; Conclusão no passado e presente.
- Termos em inglês sempre em itálico: `\textit{batch size}`, `\textit{dataset}`,
  `\textit{early stopping}`, `\textit{Recall}`, `\textit{hardware}` etc.
- Números no padrão brasileiro: vírgula decimal (`87,30\%`), diferenças em "p.p.".
- Interprete os números (trade-offs, hipóteses para anomalias), não apenas narre tabelas.
- Mantenha os termos consistentes no texto todo (ex.: escolha "caixa delimitadora" ou
  "*bounding box*" e não alterne).
- Evite dois-pontos (":") no meio da prosa. Prefira ponto final e nova frase, ou uma conjunção.
  Ex.: "em toda a faixa que alcançou: na curva média, ..." vira "em toda a faixa que alcançou. Na
  curva média, ...".
- Evite advérbios e adjetivos subjetivos ou imprecisos ("expressiva", "significativamente",
  "drasticamente", "muito superior"). A escrita científica prioriza objetividade, precisão e
  fundamentação; no lugar deles, informe o valor ou a diferença medida.

## Regras de LaTeX

- Quebra de linha manual em ~100 caracteres nos `.tex`.
- Labels com prefixo: `cap:`, `sec:`, `subsec:`, `fig:`, `tab:`, `eq:`.
- Toda figura/tabela tem `\caption`, `\label`, `\source{Autoria própria (ANO).}` e é
  referenciada no texto (`Tabela~\ref{...}`, `Figura~\ref{...}`).
- **Toda tabela ou figura fica entre dois parágrafos:** o parágrafo imediatamente anterior a
  apresenta (cita com `\ref` e diz o que ela mostra) e o parágrafo imediatamente posterior a
  explica/interpreta. Com várias tabelas seguidas, o padrão fica: texto → tabela → explicação →
  parágrafo que apresenta a próxima → próxima tabela → explicação.
- Tabelas: ambiente `table[H]` com `booktabs` (`\toprule`, `\midrule`, `\bottomrule`),
  `\small`, `\centering`, seguidas de `\vspace{-1em}`.
- Cada tabela tem um comentário acima no formato `% Tabela N - Nome descritivo`, com N igual
  à numeração real do PDF. Renumere esses comentários ao adicionar ou remover tabelas.
- Citações: `\cite{}` (parentético), `\citeonline{}` (autor no texto).
- **Referência nova no `.bib` vai na categoria certa**, ao final dela (artigos, teses, dissertações,
  TCC, livros, conferências, recursos online), nunca no fim do arquivo. As categorias são os
  blocos de comentário do `Referencias.bib`; detalhes em [`structure.md`](.harness/steering/structure.md).
- **Nunca renomeie uma chave do `.bib` sem antes rodar `grep -rn "chave" textual/`.** Se ela
  estiver em uso, adapte os `\cite{}` à chave existente, não o contrário.

## Compilação e verificação

```bash
latexmk -pdf -interaction=nonstopmode Principal.tex
```

Para checar sem sobrescrever o `Principal.pdf` do usuário, compile em outra pasta
(`-outdir=<pasta temporária>`) e procure por `^! ` e `undefined` no `.log`.

## Git

- Branch de trabalho: `tcc2` (principal: `main`).
- Mensagem de commit no padrão do histórico: `Correções: - Capitulo N [Dia NN]`
  (o "Dia" é sequencial por capítulo). Sem trailers de coautoria.
- Os commits incluem o `.tex` alterado **e** o `Principal.pdf` recompilado.
- Commit e push só quando o usuário pedir.
