# Hubner Assessoria Contábil — Site institucional

Landing page institucional da **Hubner Assessoria Contábil** — contabilidade 100% digital
para empresas em todo o Brasil.

Site estático em **HTML + CSS + JavaScript puro**, sem build e sem dependências.
Pronto para publicar no **GitHub Pages** ou na **Vercel**.

---

## Dados da marca

| | |
|---|---|
| Razão | Hubner Assessoria Contábil |
| CNPJ | 64.486.317/0001-62 |
| WhatsApp | (44) 98439-8005 |
| E-mail | contato@hubnercontabilidade.com.br |
| Responsável técnico | Adaelson Hubner — Contador, CRC/PR-083899/O-5 |
| Instagram | [@hubnerassessoriacontabil](https://www.instagram.com/hubnerassessoriacontabil) · [@adaelsonhubner](https://www.instagram.com/adaelsonhubner) |

**Posicionamento:** 100% digital · Brasil — *menos imposto, mais lucro.*

---

## Estrutura

```
.
├── index.html          # página única, todas as seções
├── css/styles.css      # design system + layout + responsivo
├── js/main.js          # interações (vanilla, sem libs)
└── assets/img/         # logo, monograma, favicon, artes da marca
```

### Seções da página

1. **Hero** — proposta de valor, CTAs e selo do CRC
2. **100% Digital** — os quatro pilares do atendimento remoto
3. **Serviços** — os 7 serviços do escritório
4. **Consultoria inicial sem custo** — análise de MEI / Simples Nacional
5. **Como funciona** — os 4 passos da contratação
6. **O contador** — Adaelson Hubner e o registro no CRC
7. **Dúvidas frequentes** — acordeão
8. **Contato** — formulário que abre a conversa no WhatsApp
9. **Rodapé** — dados cadastrais e canais

---

## Decisões de UI/UX

- **Identidade fiel à marca:** preto profundo (`#0A0908`) + gradiente ouro extraído do
  logotipo. Display em *Cinzel* (serifada, ecoa o logotipo) e texto em *Manrope*.
- **Hierarquia:** uma ação primária dourada por seção; ações secundárias em contorno.
  Escala tipográfica fluida com `clamp()` — sem saltos entre breakpoints.
- **Movimento com propósito:** reveal on scroll via `IntersectionObserver`, parallax leve
  em `transform` dentro de `requestAnimationFrame`, contadores animados, brilho que segue
  o cursor nos cards. Nada bloqueia leitura ou interação.
- **Conversão:** CTA fixo de WhatsApp após meia dobra, formulário sem backend que monta a
  mensagem e abre o `wa.me` já preenchido, e barra de progresso de leitura no topo.
- **Acessibilidade:** HTML semântico, `skip link`, foco visível, `aria-expanded` no menu,
  contraste conferido e suporte completo a `prefers-reduced-motion`.
- **Responsivo:** breakpoints em 1080 / 920 / 640 px. Menu off-canvas no mobile, grids que
  colapsam, alvos de toque de 44 px.
- **SEO:** meta tags, Open Graph, `canonical` e JSON-LD `AccountingService` com CNPJ, CRC
  e área de atuação.

---

## Rodar localmente

```bash
python3 -m http.server 4321
```

Depois abra `http://localhost:4321`.

---

## Publicar

### GitHub Pages

Em **Settings → Pages**, selecione `Deploy from a branch` → branch `main` → pasta `/ (root)`.
O site fica em `https://<usuario>.github.io/hubner-contabilidade/`.

### Vercel

Importe o repositório. Não há build: em **Framework Preset** escolha `Other`, deixe o
comando de build vazio e o *output directory* como a raiz.

---

## Manutenção rápida

| O que mudar | Onde |
|---|---|
| Número do WhatsApp | `js/main.js` (constante `WHATSAPP`) e os links `wa.me` no `index.html` |
| Cores e tipografia | bloco `:root` em `css/styles.css` |
| Serviços, FAQ, textos | `index.html` |
| Logo e artes | `assets/img/` |
