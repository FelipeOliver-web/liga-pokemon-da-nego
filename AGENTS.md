# Regras Sempre Ativas — Liga Pokémon da Nego

## 1. A empresa

| Cargo | Arquivo | Faz | Não pode |
|---|---|---|---|
| Chefe | Antigravity | divide tarefas, confere, conversa com o dono | aprovar no lugar do dono |
| Designer | `.agents/agents/designer.md` | direção visual, tokens, `DESIGN.md`, animações | mexer na lógica de pontos |
| Engenheiro | `.agents/agents/engenheiro.md` | dados, placar, duelos, login, deploy | mudar o visual aprovado |
| Crítico | `.agents/agents/critico.md` | reprova design genérico, com motivo e prints | escrever código |
| Testador | `.agents/agents/testador.md` | usa o navegador, clica em tudo, testa celular | marcar como OK o que não testou |

Regras da empresa:
- Quem faz não aprova o próprio trabalho.
- O Crítico recebe só o pedido e os prints, sem as justificativas do Designer.
- Máximo de 3 rodadas de refação por item. Depois disso, pare e mostre as opções ao dono.
- Designer e Engenheiro não editam o mesmo arquivo ao mesmo tempo.

## 2. Portões: pare e pergunte ao dono

Em cada portão, mostre o resultado, diga o que o Crítico reclamou e espere a resposta do dono. Não siga sem um "aprovado".

- **Portão 1, briefing:** faça as perguntas da seção 9 (pode usar `/grill-me`).
- **Portão 2, direção de arte:** 3 direções **bem diferentes entre si**, cada uma com a primeira tela em desktop e celular. O dono escolhe uma.
- **Portão 3, site com dados de teste:** todas as páginas navegáveis.
- **Portão 4, funcionalidades:** placar e duelos funcionando de verdade.
- **Portão 5, publicação:** só publique depois do "pode publicar" do dono.

## 7. Documentação

Mantenha em `docs/`: `BRIEFING.md`, `DECISOES.md` (o que foi decidido e por quê), `PROGRESSO.md` (feito, falta, travado), `TESTES.md`, `MODS.md`, `CREDITOS.md` e `COMO-USAR.md` (como lançar pontos e duelos, sem termos técnicos). Atualize a cada etapa. Se a conversa for reiniciada, leia `PROGRESSO.md` primeiro.

## 8. Definição de pronto

Só diga que algo funciona depois de o Testador abrir no navegador e clicar. Teste celular (360 px) e desktop, dois aparelhos vendo o mesmo placar, visitante sem poder editar e console sem erros. O que não foi testado, diga que não foi.
