# DESIGN.md: Liga Pokémon da Nego

Direção visual aprovada pelo dono no Portão 2: **1. Noite de Estádio**.

Clima oficial: campeonato de monstrinhos em noite de final, refletores quentes, torcida na arquibancada e rigor de transmissão esportiva.

---

## 1. Paleta e tokens de cor

Superfícies escuras quentes (basalto e carvão de arena), contraste alto para leitura em celular sob qualquer brilho e dourado de troféu reservado para ação principal e destaques da liga.

```css
:root {
  /* Superfícies e linhas */
  --bg: #0c0907;           /* Fundo principal: carvão noturno da arena */
  --surface: #15100d;      /* Faixas secundárias e placas de equipe */
  --surface-alt: #1d1612;  /* Estado hover / destaque suave de superfície */
  --line: #312720;         /* Divisórias horizontais e verticais (1px) */

  /* Texto e neutros */
  --ink: #f7f2ea;          /* Texto principal (17.5:1 sobre --bg / 16.5:1 sobre --surface) */
  --muted: #c6b9a8;        /* Metadados e apoio (10.1:1 sobre --bg / 9.5:1 sobre --surface) */

  /* Acento da liga (troféu / ação primária) */
  --gold: #ffb224;         /* CTA principal, marca, destaques de título (10.2:1 sobre --bg) */
  --gold-hover: #ffc352;   /* Hover do CTA principal */
  --gold-ink: #140d07;     /* Texto dentro do botão dourado (9.8:1 sobre --gold) */

  /* Identidade das 3 equipes confirmadas */
  --crimson: #e03c28;      /* Esquadrão Carmesim (brasão, barra lateral, brilho) */
  --crimson-hi: #ff9466;   /* Realce interno de brasa no brasão e uso seguro em texto */
  --sapphire: #4b86ff;     /* Ordem Safira (brasão, barra lateral, 5.1:1 sobre --surface) */
  --sapphire-hi: #9dc2ff;  /* Realce de faceta clara no brasão */
  --emerald: #28b865;      /* Vanguarda Esmeralda (brasão, barra lateral, 7.2:1 sobre --surface) */
  --emerald-hi: #83e8ad;   /* Realce metálico/jade no brasão */
}
```

### Regras de contraste e uso de cor
- **Texto corrido e rótulos pequenos:** usar apenas `--ink` (`#f7f2ea`) ou `--muted` (`#c6b9a8`) sobre fundos escuros.
- **Dourado (`--gold`):** reservado exclusivamente à marca, ao acento do título principal, à ação primária (CTA do WhatsApp) e a marcações sutis da organização.
- **Vermelho Carmesim (`--crimson`):** adequado para elementos gráficos e barras (`>= 3:1`), mas não para texto pequeno. Em texto colorido da equipe carmesim, usar `--crimson-hi` (`#ff9466`).
- **Sem degradês roxo/azul, sem neon genérico e sem vidro fosco.**

---

## 2. Tipografia

Duas famílias no máximo, carregadas via Google Fonts (`preconnect` obrigatório). Números tabulares ativos no `body`.

```css
--font-display: "Barlow Condensed", "Arial Narrow", sans-serif; /* Pesos: 700, 800 */
--font-body: "Barlow", system-ui, -apple-system, sans-serif;    /* Pesos: 400, 500, 600, 700 */
```

---

## 3. Mascote original (dragão vulcânico)

- **Arquivo oficial aprovado:** `docs/assets/mascote-1.jpg` (proporção nativa `16:9`).
- **Identidade visual:** dragão de fogo original feito de rocha basáltica negra, chifres curvados, olhos e fendas peitorais em brasa dourada, espinhos dorsais luminosos, grandes asas abertas e cauda em forma de machado incandescente sobre uma plataforma octogonal de pedra em uma arena noturna lotada.
- **Originalidade obrigatória:** nunca substituir ou misturar com Charizard ou qualquer personagem, silhueta, logo ou Pokébola oficial da franquia Pokémon.
- **Enquadramento:** o contêiner `.hero-frame` sempre mantém `aspect-ratio: 16 / 9` para nunca cortar asas, chifres ou cauda em `360 px` ou `1280×720`.

---

## 4. Brasões SVG e marca

Todos os símbolos são originais, vetoriais, geométricos e declarados em `<symbol>` com `viewBox="0 0 64 64"`:
- `#crest-brand`: Liga da Nego (cabeça/coroa angular de dragão cornudo)
- `#crest-crimson`: Esquadrão Carmesim
- `#crest-sapphire`: Ordem Safira
- `#crest-emerald`: Vanguarda Esmeralda

---

## 5. O que é proibido

1. Hero centralizado com degradê roxo/azul, néon genérico ou vidro fosco (`backdrop-filter` decorativo).
2. Grades de 3 ou 4 cards iguais com emojis ou 3 colunas genéricas de texto no rodapé.
3. Charizard ou qualquer personagem, marca d'água, tipografia registrada ou Pokébola oficial.
4. Cortar as asas, chifres ou cauda em machado do mascote em `360 px` ou cobrir o dragão com texto/scrim escuro em `1280×720`.
5. Numerais gigantes ambíguos antes da estreia (ex.: `"4"` solto parecendo placar).
6. Subtítulos clichês de equipe (`"Fogo de frente"`, `"Estratégia fria"`, `"Força até o fim"`).
7. `transition: all` ou ignorar `prefers-reduced-motion`.
8. Qualquer alteração de lógica de pontuação, regras de negócio ou banco de dados dentro da camada visual.
