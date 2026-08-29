# Identidade visual — Elite Mind & Business

Fonte: `Identidade_Visual_MBA.pdf` (manual de marca oficial, 4 páginas).

## Paleta

Do manual (página 2):

| Cor | Hex | Uso |
|---|---|---|
| Navy | `#1C2651` | Cor primária da marca |
| Dourado | `#D9AF4E` | Acento |
| Cinza | `#AAAEAC` | Texto secundário |

Tons derivados acrescentados para a LP (não estão no manual, foram criados para
dar profundidade ao dark mode):

| Token | Hex | Uso |
|---|---|---|
| `navy-deep` | `#0F1631` | Fundo do hero e do fecho |
| `navy-soft` | `#263160` | Superfícies elevadas sobre navy |
| `gold-deep` | `#B08430` | Extremo escuro do gradiente |
| `gold-light` | `#F2DC9C` | Brilho do gradiente |
| `bone` | `#F6F7F9` | Fundo das secções claras |

O "&" do logótipo tem acabamento metálico. Gradiente assinatura usado na LP:

```css
linear-gradient(135deg, #B08430 0%, #F2DC9C 45%, #D9AF4E 100%)
```

## Tipografia

O manual define **Loew Next**, nos pesos **Extrabold** e **Medium**.

Loew Next é uma fonte licenciada e não está disponível em CDN público. Sem os
ficheiros `.woff2` licenciados, a LP usa **Outfit** (Google Fonts) como
substituta — a geométrica de desenho mais próximo. Títulos a 800, corpo a
400/500.

Se a licença web da Loew Next existir, basta colocar os ficheiros no projeto e
trocar a família — o resto do sistema tipográfico não muda.

## Logótipo

O manual traz o logótipo em vetor sobre fundo navy. Os ficheiros em `assets/`
foram extraídos do PDF a 400 dpi, recortados à caixa do símbolo e convertidos
para fundo transparente:

- `logo-emb-branco.png` (1600×566) — lettering branco, "&" dourado. Para fundos escuros.
- `logo-emb-navy.png` (1600×566) — lettering navy, "&" dourado. Para fundos claros.

**Não recriar o logótipo em texto ou SVG.** O "&" tem um desenho próprio, com
gradiente, que nenhuma fonte reproduz.

## Sub-marcas

O manual (páginas 3 e 4) define três lock-ups com descritor por baixo do
lettering: **DIGITAL**, **ACADEMY** e **MENTORING**. Foram extraídos da página 3
do PDF a 400 dpi, recortados dentro do painel navy e convertidos para fundo
transparente, para uso sobre fundos escuros:

- `assets/lockup-academy.png` (1200×547)
- `assets/lockup-mentoring.png` (1200×547)
- `assets/lockup-digital.png` (1200×547)

São usados na secção "O Ecossistema" da LP, com estas descrições **fornecidas
pelo cliente** — não são inferidas nem inventadas:

| Frente | Descrição |
|---|---|
| ACADEMY | Formação certificada para empresas e profissionais |
| MENTORING | Acompanhamento estratégico personalizado |
| DIGITAL | Presença e crescimento online |

O programa de desenvolvimento de equipas, que é o objecto desta LP, corre sob a
marca-mãe.
