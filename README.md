# IA na redação científica

Slides (Quarto + reveal.js) da palestra de 40 minutos **"IA na redação científica: ética, regras editoriais e boas práticas de reporte"**, de Diogo B. Provete (Instituto de Biociências, UFMS · [Biodiversity Synthesis Lab](https://provetelab.org)).

Publicado em **<https://provetelab.org/ia-escrita-cientifica/>**.

Público-alvo: pós-graduação e docentes.

## Conteúdo

| Bloco | Tema |
|---|---|
| 0 | O cenário: crescimento das submissões, prevalência de texto assistido por LLM, retratações |
| 1 | Ética: autoria, responsabilidade, equidade e formação |
| 2 | As políticas das cinco maiores editoras (Elsevier, Springer Nature, Wiley, Taylor & Francis, Sage) + Cambridge, OUP e a posição do COPE |
| 3 | Política de IA no mundo e a Portaria CNPq nº 2.664/2026 |
| 4 | Limites dos LLMs e cuidados ao gerar texto científico |
| 5 | Boas práticas de reporte: o framework AIdIT |

Todas as citações literais de políticas e normas foram extraídas das páginas oficiais e dos PDFs originais; todos os DOIs e URLs foram verificados.

## Roteiro de tempo

São 62 slides, dos quais 6 são aberturas de bloco (5 s cada), 7 são referências e declaração de IA e 2 são de apoio para as perguntas, depois do *Obrigado*. Sobram **~47 slides** apresentáveis.

**Lição da primeira apresentação (out/2026):** as perguntas vieram no meio, não no fim, e custaram de 8 a 15 min. Num grupo engajado isso não sai de corte nenhum — o deck precisa caber em **~28 min de fala**, não em 38. Ou se anuncia no começo que as perguntas ficam para o fim de cada bloco.

**Versão curta (~39 slides).** Os slides marcados com **✂ opcional** no canto superior direito saem, na ordem em que aparecem:

- *Três estudos depois do Kobak* (Kousha & Thelwall, Siler, Bao; o slide anterior já dá a ordem de grandeza)
- *O pano de fundo: integridade sob pressão*
- *Quem faz o quê*
- *Por que estas cinco* (a justificativa bibliométrica da escolha das editoras; diga em uma frase sobre a tabela comparativa)
- *Taylor & Francis e Sage: o que muda* (detalhe editora-a-editora; o semáforo e os quatro usos já dão a regra)
- *Duas a mais que valem a pena conhecer* (Cambridge e OUP)
- *Um periódico que escreveu a sua própria regra* e *O que esse caso ensina* (o caso do *Reviews in Aquaculture*; par, não se corta um só)

A marca vem da classe `.opcional` no cabeçalho (`## Título {.smaller .opcional}`), estilizada em `custom.scss`. Para escondê-la, comente a regra `.reveal section.opcional::after`.

Os slides que **não** devem sair em nenhuma versão: *De onde eu falo* (declaração de conflito de interesses), *Antes de falar de limites: o mapa dos termos*, *Os quatro usos que vocês de fato fazem*, *Responder ao parecerista*, *A taxonomia: estágio × tipo de uso*, *Modelo para tese e dissertação*, e *O contra-argumento que você vai ouvir* (que agora traz a resposta no mesmo slide).

### Fusões feitas na revisão pós-estreia

| Antes | Depois | Por quê |
|---|---|---|
| *O volume de submissões explodiu* + *E a triagem editorial acompanhou* | *O volume subiu — e a triagem foi junto* | Mesma fonte (ScholarOne), mesma mensagem, dois slides |
| *Elsevier: figuras e imagens* + *Wiley: a mesma linha, dita de outro jeito* | *Imagens: evidência não se melhora* | O título do segundo já admitia a repetição |
| *Limite 2 — o viés do corpus* | absorvido em *O problema de equidade tem dois lados* | Usavam a mesma citação da Wiley |
| *A portaria e as editoras: o que exige mais* | absorvido em *Lendo a portaria com atenção* | O cruzamento editora × CNPq já está, e melhor, em *Os quatro usos* |

### Enxugamento do terço final (após a UNILA, 2ª apresentação)

O terço final repetia o que os blocos 1 a 3 já tinham dito. Do COPE à síntese, eram 24 slides; ficaram 14.

| Antes | Depois | Por quê |
|---|---|---|
| Bloco 4 inteiro (*COPE em quatro frases* + *Por que o COPE importa*) | *Quando o periódico não diz nada: o COPE*, no fim do bloco 2 | Autoria e responsabilidade já citam o COPE no bloco 1; só o *onde declarar* era novo |
| *Limite 3 — os detectores* + *E o erro não é aleatório* | *Limite 2 — os detectores não resolvem, e erram contra nós* | Um argumento só |
| *Limite 4 — confidencialidade* | *Limite 3 — leia os termos antes de colar* | A vedação a trabalho alheio já apareceu nos blocos 1, 2 e 3; ficou o que é novo |
| *Limite 5* | as três perguntas foram para *O que a máquina de fato faz* | Repetia *O custo invisível* |
| *Checklist operacional* | removido | Antecipava a *Síntese* |
| *O elemento que falta* (supervisão humana) | absorvido em *A pergunta certa* | Uma ideia, um tópico |
| *E na tese?* | absorvido em *Como implementar* e *Modelo para tese* | O recado aos orientadores aparecia duas vezes |
| *O contra-argumento* + *A resposta* | um slide só | A objeção repetia os detectores |
| *E se descumprir?* e *Outras propostas* | slides de apoio, depois do *Obrigado* | Úteis se alguém perguntar |

## Estrutura do repositório

```
index.qmd                     # os slides
custom.scss                   # tema reveal.js com a paleta do site (--bsl-*)
_quarto.yml                   # projeto Quarto, output-dir: docs, site-url
LICENSE                       # CC BY 4.0 + licenças das figuras de terceiros
assets/qr-slides.png          # QR code do slide final (https://provetelab.org/ia-escrita-cientifica/)
assets/figs/                  # figuras reaproveitadas de artigos abertos
.github/workflows/publish.yml # render + deploy no GitHub Pages
```

## Como renderizar localmente

```bash
quarto render          # gera docs/index.html
quarto preview         # recarrega ao salvar
```

Não há chunks executáveis: o render precisa apenas do Quarto (sem R, sem Python).

`docs/` está no `.gitignore` — a saída é construída pelo GitHub Actions a cada push, não versionada. Isso é **diferente** do repo do site (`diogoprov.github.io`), onde `docs/` precisa ficar versionado.

## Licença

Os slides, o tema e este README estão sob **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br)**.

Atribuição sugerida:

> Provete DB (2026). *IA na redação científica: ética, regras editoriais e boas práticas de reporte.* <https://provetelab.org/ia-escrita-cientifica/> — CC BY 4.0

As figuras em `assets/figs/` vêm de artigos de acesso aberto e **mantêm as licenças dos originais** — duas delas são CC BY-NC-ND, mais restritivas que a deste repositório. O arquivo [`LICENSE`](LICENSE) detalha a procedência e a licença de cada figura.

## Declaração de uso de IA

O último slide traz a declaração de uso de IA generativa na preparação destes slides, no formato AIdIT (Drobniak et al. 2026, doi:10.1186/s41073-026-00230-1).
