# Brief da LP — entregue ao Lovable

Este é o brief integral enviado ao agente do Lovable na criação do projeto
`3634ec05-c117-4538-9d58-9d926b3eccb2`. O copy é o do PDF `LP.pdf` fornecido
pelo cliente, com as respostas do FAQ escritas por mim (ver `decisoes.md`).

---

Landing page one-page em português de Portugal para a **Elite Mind & Business
(EM&B)** — programa B2B de Desenvolvimento Estratégico de Equipas. Objetivo
único: converter empresas para agendar um **Diagnóstico Estratégico Gratuito**
via WhatsApp.

## Regras absolutas

1. **Não inventar** números, estatísticas, nomes de clientes, logótipos de
   empresas nem testemunhos. Nada de contadores animados com números falsos ou
   carrosséis de logos.
2. **Sem secção de equipa e sem secção de testemunhos.**
3. Todo o texto em **português de Portugal**. Masculino universal.
4. Todos os CTAs abrem **WhatsApp**, nunca formulários.

## Configuração central

`src/config/site.ts`:

```ts
export const SITE = {
  whatsappNumber: "351910867847",
  whatsappMessage: "Olá! Gostaria de agendar o Diagnóstico Estratégico Gratuito para a minha empresa.",
  brand: "Elite Mind & Business",
} as const;
export const whatsappUrl = () => `https://wa.me/${SITE.whatsappNumber}?text=${encodeURIComponent(SITE.whatsappMessage)}`;
```

## Identidade

Ver `identidade-visual.md`. Tokens HSL no `index.css`, nunca cores hardcoded.
Tipografia Outfit (800 títulos, 400/500 corpo), títulos com `letter-spacing:
-0.03em` e line-height 0.95–1.05, `h1` a `clamp(2.75rem, 7vw, 6rem)`.

## Direção de arte

Dark-first, luxo sóbrio. O navy domina; o dourado é raro e por isso vale.
Secções alternam navy escuro ↔ bone claro para criar ritmo. Espaçamento
vertical generoso (py-24 a py-36). Grão subtil sobre fundos escuros, gradient
mesh dourado ténue em movimento lento no hero e no fecho, linhas de grelha de
opacidade baixíssima, bordas de 1px a `hsl(var(--gold) / 0.15)`.

## Animações (framer-motion + lucide-react)

- Barra de progresso de leitura dourada fixa no topo
- Header sticky que ganha blur e borda dourada a partir de 60px de scroll
- Reveal por palavra na headline do hero (stagger ~55ms)
- Componente `<Reveal>` reutilizável para scroll reveal com stagger nos grupos
- Botão CTA com gradiente dourado e shine sweep no hover
- Cartões com borda em gradiente no hover, glow e tilt 3D até 6°
- Timeline do método com linha dourada desenhada ao scroll
- Cascatas de frases linha a linha
- Accordion FAQ animado
- Barra CTA fixa ao fundo em mobile, a partir do fim do hero
- `prefers-reduced-motion` respeitado (só fades)

## Estrutura

Header · 1 Hero · 2 O Problema · 3 O Custo da Não Mudança · 4 A Solução ·
5 O Método (7 passos) · 6 Áreas de Intervenção (10) · 7 Porque Falham as
Formações · 8 O Que Torna a Elite Diferente (5 pilares) · 9 O Que a Sua Empresa
Recebe (10) · 10 O Retorno do Investimento (8) · 11 O Nosso Compromisso ·
12 FAQ (7) · 13 O Diagnóstico · 14 O Fecho + A Última Pergunta · 15 Footer

O copy integral de cada secção está no PDF `LP.pdf` do cliente e foi passado ao
Lovable palavra a palavra. As secções 11 (equipa) e 13 (testemunhos) do PDF
original foram omitidas por decisão do cliente; a numeração acima é a da LP
construída, não a do PDF.

## Técnico

- SEO: título "Desenvolvimento Estratégico de Equipas | Elite Mind & Business",
  meta description em PT, Open Graph, `lang="pt-PT"`, JSON-LD de Organization
- Um só `h1`, `<section aria-labelledby>`, foco visível dourado, contraste AA
- Responsivo a 360 / 768 / 1280 / 1920 px
- Uma secção por ficheiro em `src/components/sections/`
- Sem dependências pesadas além de framer-motion e lucide-react
