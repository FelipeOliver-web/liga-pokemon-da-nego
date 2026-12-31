# Resumo do Projeto — Liga Pokémon da Nego (Cobbleverse 1.8.1)

Documento de referência com tudo o que foi implementado até agora no arquivo `index.html` (aplicação web estática, arquivo único HTML + CSS + JavaScript, sem backend e sem dependências externas).

---

## 1. Visão Geral & Configurações
- **Nome do Evento:** Liga Pokémon da Nego (`CONFIG.NOME_DO_EVENTO`)
- **Versões:**
  - Minecraft: `1.21.1`
  - Loader: `Fabric`
  - Modpack: `Cobbleverse 1.8.1`
  - Base: `Cobblemon 1.8.1`
- **Data de Início (Contagem Regressiva):** Configurável em `CONFIG.DATA_INICIO` (`2027-01-15T20:00:00`).

---

## 2. Estrutura de Navegação (Multi-página / Abas)
O site funciona como uma SPA (Single-Page Application) com transição animada entre 5 páginas:
1. **Início (`#page-home`):**
   - Pokébola flutuante interativa (abre modal ao clicar).
   - Título **Liga Pokémon da Nego**, badge de versão e contagem regressiva em tempo real.
   - 4 cards interativos de pilares com Pokémon (Mega Charizard X — Pokédex, Bulbasaur — Ginásios, Squirtle — Liga Pokémon, Pikachu — Duelos X1) que abrem modais explicativos ao clicar.
2. **Equipes & Placar (`#page-equipes`):**
   - Seletor dinâmico para **3 equipes (3 duelos)** ou **4 equipes (6 duelos)**.
   - 4 equipes sem restrição de tipo Pokémon: **Esquadrão Carmesim**, **Ordem Safira**, **Vanguarda Esmeralda** e **Tropa Dourada**.
   - Tabela de classificação ordenada automaticamente por **Total** e critérios de desempate (`Insígnias → Liga → Pokédex`).
3. **Duelos (`#page-duelos`):**
   - Calendário **round-robin** gerado automaticamente.
   - Registro de resultado por confronto (`Pendente`, `Vitória Equipe A`, `Vitória Equipe B`, `Empate`, `Cancelado`) com persistência em `localStorage` (`cobble_duels`) e atualização imediata no placar.
4. **Pontos & Regras (`#page-pontos`):**
   - Tabela de pontuação com barras de peso por categoria (máximo padrão: **410 pontos**):
     - Pokédex: 1 pt até 100 espécies; 0,5 pt de 101 a 200 (teto `150`)
     - Ginásios: 15 pts por insígnia, 1x por equipe (teto `120`)
     - Liga — Conselho (Elite Four): `20` pts (alternativa: `10` pts)
     - Liga — Campeão: `60` pts (alternativa: `40` pts)
     - Duelo X1: `15` pts por vitória (alternativa: `20` pts), teto `60`
   - Checkboxes interativos para simular as duas regras alternativas em tempo real.
   - Resumo das regras básicas (Sem Grief, Trocas Justas, Level Cap).
5. **Mods & Aprovação (`#page-mods`):**
   - Lista de mods candidatos agrupados (Cobblemon & QoL, Storage & Decoração) com aviso de compatibilidade para MC `1.21.1` + `Fabric` e alerta sobre mods já inclusos no Cobbleverse (`Pokenav`, `Raid Dens`, `Mega Showdown`, `PlayerXP`).
   - Checklist interativo de aprovação com campo de texto para anotar quem aprovou, salvo em `localStorage` (`cobble_approvals`).

---

## 3. Arquivos no Workspace
- `c:\projetos\index.html` — Site completo pronto para abrir no navegador.
- `c:\projetos\RESUMO_PROJETO.md` — Este resumo em Markdown.
