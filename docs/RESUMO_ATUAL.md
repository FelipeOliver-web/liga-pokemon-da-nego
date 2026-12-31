# Resumo Atual — Liga Pokémon da Nego

Documento de acompanhamento antes da Etapa 4 (Banco de dados Supabase).

## 1. O que já foi feito
- **Etapa 0 (Empresa):** Criados `AGENTS.md`, `docs/MISSAO.md`, agentes em `.agents/agents/` (`designer.md`, `engenheiro.md`, `critico.md`, `testador.md`) e backup do antigo site em `_antigo/index.html`.
- **Etapa 1 (Briefing):** Definido formato de **3 equipes de 4 jogadores**, data de início **"Em breve"**, espaço reservado para o link do WhatsApp, edição exclusiva do dono e foco em impacto visual.
- **Etapa 2 (Direção de Arte):** Aprovada a direção **Noite de Estádio** (`DESIGN.md`), com paleta escura (`#0c0907` / `#15100d` / `#ffb224`), fontes `Barlow Condensed` + `Barlow` e brasões SVG originais para *Esquadrão Carmesim*, *Ordem Safira* e *Vanguarda Esmeralda*.
- **Etapa 3 (Site Público com Dados de Teste — `index.html`):**
  - Substituído o dragão pelas imagens oficiais enviadas pelo dono: `assets/logo-liga.jpg` (logo em destaque) e `assets/fundo-liga.jpg` (cenário de fundo).
  - **Admin removido do site público:** nenhum visitante vê ou acessa qualquer tela de login ou botão de Admin no `index.html`.
  - **7 páginas públicas navegáveis:** Início (`#inicio`), Equipes (`#equipes`), Placar (`#placar`), Duelos (`#duelos`), Pontos e Regras (`#regras`), Mods (`#mods`) e Entrar (`#entrar`).
  - Motor de pontuação e desempate (`Insígnias → Liga → Pokédex`) funcionando com dados de teste.

## 2. Próxima etapa (aguardando aprovação do dono)
- **Etapa 4 (Supabase + Admin separado):**
  - Criar um arquivo separado (ex.: `admin.html`, fora do menu público) com login real via Supabase Auth.
  - Configurar o banco no Supabase com leitura pública e escrita exclusiva do dono (Row Level Security), sem expor `service_role` no código.
