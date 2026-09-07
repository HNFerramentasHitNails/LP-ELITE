# Decisões e pendentes

## Decidido com o cliente (29/08/2026)

| Tema | Decisão |
|---|---|
| Conversão | CTA abre **WhatsApp** para **+351 910 867 847**, com mensagem pré-preenchida. Sem formulários, sem backend. |
| Destino | Projeto **Lovable autónomo**, sem herdar o menu do site atual. Domínio/subdomínio a definir depois. |
| Secção 11 (equipa) | **Fora.** Não há conteúdo real e não se usam placeholders. |
| Secção 13 (testemunhos) | **Fora.** Mesma razão. |
| Tipografia | **Outfit** (Google Fonts) como substituta da Loew Next licenciada. |
| Secção de contactos | **Acrescentada** a pedido do cliente, com mapa Leaflet/OpenStreetMap, tal como no site atual. |
| Imagens de fundo | **Acrescentadas** a pedido do cliente. Atmosféricas e arquitetónicas, geradas por IA — nunca fotografias de sessões, equipas ou instalações, que seriam lidas como registo real de algo que não aconteceu. |
| Tom de abertura | **Institucional antes do confronto.** O hero foi aligeirado e criou-se a secção "Quem Somos" antes de "O Problema", para a LP funcionar como porta de entrada da marca e não como anúncio directo. |
| Auto-diagnóstico | **Acrescentado.** 6 perguntas, tudo no cliente, sem backend e sem recolha de dados. Devolve as áreas de intervenção mais referidas nas respostas e leva-as na mensagem de WhatsApp. Sem pontuações nem percentagens — não há base para as calcular. |
| Ecossistema EM&B | **Construído e depois removido**, por decisão do cliente. Os lock-ups extraídos do manual ficam em `assets/`, com as descrições fornecidas registadas em `identidade-visual.md`, caso a secção volte a fazer sentido. |
| Canal alternativo ao WhatsApp | **Recusado pelo cliente.** Sem email na página. Quem prefere escrever, ou está a ver ao fim da noite no computador, continua sem alternativa ao WhatsApp. |
| Analytics | **Camada de eventos sem cookies.** `track()` empurra para `window.dataLayer`; nenhum script de terceiros instalado, logo sem banner de consentimento nem política de privacidade. A ferramenta liga-se depois sem tocar nos componentes. |
| Domínio | **Por decidir.** Os URL absolutos (og:image, canonical) derivam da origem real do pedido, com `SITE.url` só como recurso. Tem de ser confirmado antes de publicar. |
| Repetição do CTA | O rótulo "Agendar Diagnóstico Estratégico Gratuito" aparecia igual quatro vezes, duas delas em secções seguidas. Reduzido a dois botões grandes com esse texto — a abertura e o fecho — e os restantes variam com o contexto. |
| Nome do curso de Inteligência Emocional | Passou a **Mentalidade & Performance**. A área chamava-se "Inteligência Emocional e Performance" e vinha de `src/config/areas.ts`, que alimenta o cartão da secção "Áreas de Intervenção" e a faixa marquee. O nome antigo continua visível, mas só no cartão, numa linha pequena — "Antiga Inteligência Emocional". No marquee e no resultado do auto-diagnóstico aparece apenas o nome novo. |

## Escrito por mim, precisa de aprovação

As **respostas do FAQ** não vinham no PDF — só as 7 perguntas. Escrevi as
respostas a partir do resto do documento (método, certificação DGERT,
acompanhamento, personalização). Nenhuma inventa factos novos, mas todas
precisam de validação antes de publicar, sobretudo:

- *"Como é definido o investimento?"* — descreve o modelo de preço sem dar valores.
- *"A formação é certificada?"* — afirma certificação DGERT da entidade, tal como o PDF.

## Erro meu, corrigido

Afirmei ao cliente que a utility `dot-pattern` não estava definida e que não havia
uma única regra `.leaflet-*` no `src/styles.css`. **Era falso.** Ambas existiam
desde o commit `fe2914f0`. A causa foi minha: a leitura do ficheiro veio truncada
logo a seguir ao `@utility gold-rule` e eu tomei-a como o ficheiro completo, em vez
de confirmar que tinha o ficheiro todo antes de afirmar pela negativa.

Consequência: o commit `9e0c5ac` mexeu em CSS que já estava correcto — subiu o
padrão de pontos de `0.04`/26px para `0.06`/22px (efeito desejado, por acaso) e
acrescentou `!important` na atribuição do mapa, que era desnecessário.

O terceiro problema que apontei era real e está corrigido: o `<h1>` do hero
arrancava com `opacity: 0` e, sendo SSR, o HTML do servidor chegava sem headline
visível. Passou a haver um estado `hydrated` que rende texto normal antes da
hidratação.

## Melhorias aplicadas depois da primeira revisão

Detectadas ao rever o `head` e o rodapé, e aprovadas pelo cliente:

1. **`og:image` não existia** e o `og:url`/`canonical` estavam a `"/"`, relativos. Numa
   LP cujo único canal é WhatsApp, partilhar o link mostrava um bloco sem imagem.
   Criada `assets/og-emb.jpg` (1200×630), desenhada com a Outfit e a paleta da
   marca, renderizada em Chromium a partir de HTML para a tipografia sair fiel.
2. **Livro de Reclamações** ausente do rodapé. O site actual da marca tem-no; esta
   LP não tinha.
3. **Nenhuma medição.** Camada de eventos neutra ligada aos CTA (com `location`),
   ao percurso do auto-diagnóstico e ao botão de direções do mapa. Sem dados
   pessoais: só índices de pergunta e opção, e a lista de áreas do resultado.

## Peso em mobile

O cliente reportou que a página estava pesada e lenta a abrir em telemóvel, depois
do lote de animações. Causas identificadas **a ler o código, sem medição** — não
consegui abrir a pré-visualização nem correr o Lighthouse contra ela:

1. As quatro imagens de fundo servidas a telemóveis em resolução de desktop, a do
   hero com prioridade, estando a 15–25% de opacidade por baixo de um gradiente.
2. `Contactos.tsx` fazia `useEffect(() => setMounted(true), [])`, que dispara na
   hidratação e não quando a secção fica visível — o Leaflet, o CSS dele e os
   tiles eram pedidos logo no arranque, com o mapa quase no fim da página.
3. `blur-[140px]` e `blur-[160px]` em círculos de 42rem no hero, no fecho e no
   auto-diagnóstico. `filter: blur` a esta escala é dos efeitos mais caros para
   uma GPU de telemóvel.
4. `backdrop-blur-xl` no header e na barra fixa, a obrigar a recompor a cada scroll.

### Medição, depois de publicar

Com autorização do cliente o projeto foi publicado em
`https://elite-mind-business-equipas.lovable.app`, o que permitiu medir. Bytes
transferidos no primeiro carregamento, com User-Agent de telemóvel:

| | Antes | Depois |
|---|---|---|
| Total | **320 KB** | **237 KB** |
| Logótipo | 103 KB (`.png`, 1600×566) | 18,7 KB (`.webp`, 600×212) |
| JavaScript | ~184 KB | ~184 KB |
| CSS | 17 KB | 17 KB |
| Imagens de fundo | 0 (não são pedidas abaixo de 768px) | 0 |

Confirmado no HTML publicado: cada imagem de fundo é um `<picture>` com
`<source media="(min-width: 768px)">` em WebP e um GIF transparente de 1×1 em
data URI como recurso — em telemóvel não se transfere imagem de fundo nenhuma.
As quatro WebP de desktop somam 184 KB.

**Erro meu:** o logótipo que extraí do manual tinha 1600 px de largura e 103 KB,
e era servido assim a todos os dispositivos para ser desenhado a ~136 px no
header. Eram 32% de todo o carregamento inicial. Substituído por WebP de 600 px:
**84,7 KB poupados, 26% do total.**

Falta ainda medir LCP, TBT e CLS — isso precisa do PageSpeed Insights, que o
cliente vai correr. Os ~184 KB de JavaScript são o que sobra como peso
dominante, e reduzi-los implica cortar animação.

## Por verificar

- **Morada**: fornecida pelo cliente — *R. Conselheiro Lopo Vaz, Lt. AB, Loja J,
  1800-142 Lisboa*. Geocodificada em Nominatim/OpenStreetMap para
  **38.7687747, -9.1017265** (resultado com código postal 1800-142 coincidente).
  As coordenadas apontam para a rua, não para a porta do Lt. AB, Loja J —
  convém confirmarem o pino no mapa.
- **Email e telefone fixo**: continuam por fornecer. Não estão no código do site
  atual (vêm de base de dados Supabase, que não consultei). A LP publica apenas
  morada e WhatsApp.
- **Página atual do elitemindbusiness.com**: não consegui renderizá-la nesta
  sessão (o Chromium não passa o proxy de rede — `ERR_CONNECTION_RESET`). Li o
  HTML e os bundles JS, que mostram que o domínio é uma das marcas de uma app
  React multi-marca do ecossistema HN, com o hero *"A primeira escola de
  negócios para a área da beleza"*. Não vi a página renderizada.
- **Posicionamento**: o site atual é B2C (venda de formações para a área da
  beleza) e esta LP é B2B (desenvolvimento de equipas, venda consultiva). São
  públicos diferentes — vale a pena decidir se a LP fica num subdomínio próprio
  ou se o posicionamento do domínio principal muda.
- **Imagens**: a LP não usa fotografia. Se existir banco de imagens da marca
  (sessões, formadores, instalações), acrescenta profundidade ao hero e às
  secções de método.
