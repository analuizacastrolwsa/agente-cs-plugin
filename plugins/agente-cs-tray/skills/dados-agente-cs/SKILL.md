---
name: dados-agente-cs
description: Use para qualquer pergunta sobre o Agente de CS da Tray — templates de WhatsApp enviados (gatilhos), quem respondeu, funil de mensagens, conversas do agente com lojistas, ligações de boas-vindas da LigueLead, leads trial, origem do lead (conhecimento) ou desempenho do agente por período. Ensina a usar as ferramentas do conector agente-cs-tray e as regras de negócio para não errar os números.
---

# Dados do Agente de CS da Tray

O conector `agente-cs-tray` (instalado junto com este plugin) lê os dados de produção do
agente. É só leitura. Na primeira vez, o Claude Code pede login Google — use a conta
@bagy.com.br. Se as ferramentas não aparecerem ou derem erro de autenticação, peça para a
pessoa rodar `/mcp` e entrar de novo no `agente-cs-tray`.

## Qual ferramenta usar

| Pergunta | Ferramenta |
|---|---|
| Visão geral, totais | `resumo_geral` |
| Quantos responderam, taxa de resposta, funil | `funil_mensagens` (agrupar por `gatilho`, `conhecimento`, `dia` ou total) |
| Quais lojas receberam um template | `listar_notificacoes` |
| Quais conversas existem / mais recentes | `listar_conversas` |
| O que a loja falou com o agente | `ler_conversa` (thread_id = loja_id) |
| Ligações de boas-vindas | `listar_ligacoes` |
| Estrutura das tabelas | `descrever_tabelas` |
| Qualquer outra coisa | `consultar_sql` (SELECT, até 500 linhas) |

Prefira as ferramentas prontas. Use `consultar_sql` só quando nenhuma cobrir a pergunta.

## Regras de negócio (siga sempre)

- **Trial** = conhecimento `site-campanha-trial`, `site-campanha-trial-recorrente` ou `Trial`.
  Nas ferramentas, passe `conhecimento='trial'` que já expande para os três.
- **Respondeu** = a loja mandou mensagem pro agente depois do envio e antes do próximo
  envio para a mesma loja. Uma resposta conta só para o último gatilho recebido.
- **Conversão não tem definição oficial.** Não calcule nem estime; diga que ainda não está
  definida.
- **Carga inicial:** envios antes de 03/12/2026 16h24 (Brasília) foram o backlog da
  ativação. Avise quando o período pedido incluir essa data.
- **Taxa de atendimento das ligações:** tire o status `sent` (ainda sem retorno) do
  denominador. Status possíveis: `answer`, `no_answer`, `invalid_number`, `failed`,
  `insufficient_credits`, `suspended`, `sent`.
- **Horários** voltam no fuso de Brasília.
- Conversa com `thread_id` com letras é teste — ignore em números de produção.
- `data_entrada` = data de criação da loja; `conhecimento` = origem do lead.

## Como apresentar

- Comece pela resposta (o número), depois o detalhe.
- Em taxas, mostre sempre numerador e denominador: "48 de 322 (15%)".
- Diga o período e os filtros usados.
- Tabelas para comparar gatilhos ou origens; no máximo umas 15 linhas — agrupe o resto.
- Os dados têm telefones de lojistas. Não repita telefones na resposta a menos que a
  pessoa peça explicitamente; prefira loja_id.
- Se uma ferramenta der erro ou vier vazia, diga isso — não invente números.
