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
| Ecossistema EM&B | **Construído.** O cliente enviou uma frase por frente. Usa os lock-ups oficiais extraídos do manual, não tipografia recriada. |
| Repetição do CTA | O rótulo "Agendar Diagnóstico Estratégico Gratuito" aparecia igual quatro vezes, duas delas em secções seguidas. Reduzido a dois botões grandes com esse texto — a abertura e o fecho — e os restantes variam com o contexto. |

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
