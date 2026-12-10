# Plugin Agente CS Tray (Claude Code)

Plugin do Claude Code que dá ao time acesso aos dados do Agente de CS da Tray:
templates de WhatsApp enviados, quem respondeu, conversas do agente e ligações de
boas-vindas. Só leitura. O acesso é feito com login Google, e só contas @bagy.com.br entram.

O plugin traz duas coisas:
- o conector `agente-cs-tray` (servidor MCP no Cloud Run, serviço `mcp-conversas`);
- a skill `dados-agente-cs`, que ensina ao Claude as regras de negócio (o que é trial, o
  que conta como "respondeu", que conversão ainda não tem definição, etc.).

## Instalar (uma vez por pessoa)

### No app desktop do Claude (aba Code)

O comando `/plugin` não abre no app desktop. Cole esta mensagem numa conversa da aba Code:

> Adicione ao meu arquivo ~/.claude/settings.json (sem apagar o que já existe) o
> marketplace "bagy-tray" com source github, repo "analuizacastrolwsa/agente-cs-plugin",
> em extraKnownMarketplaces, e habilite o plugin "agente-cs-tray@bagy-tray" em enabledPlugins.

Depois feche e abra o app. Para fazer o login: vá em **Configurações → Conectores**,
procure por `agente-cs-tray`, clique em conectar e entre com sua conta Google @bagy.com.br.
Deve aparecer **Conectado**. O plugin aparece como "Desenvolvedor desconhecido" — é normal,
é um plugin interno.

### No Claude Code pelo terminal

Digite os dois comandos abaixo, um de cada vez:

```
/plugin marketplace add analuizacastrolwsa/agente-cs-plugin
```

```
/plugin install agente-cs-tray@bagy-tray
```

Depois feche e abra o Claude Code (ou comece uma conversa nova) e digite:

```
/mcp
```

Escolha `agente-cs-tray` e faça login com sua conta Google @bagy.com.br. Pronto.

## Testar

Pergunte ao Claude, por exemplo:
- "Quantas lojas responderam aos templates do Agente CS, por gatilho?"
- "Qual a taxa de resposta dos leads trial na última semana?"
- "Me mostra a última conversa de uma loja trial com o agente."
- "Qual a taxa de atendimento das ligações de boas-vindas?"

## Atualizar

Quando houver versão nova, cada pessoa roda:

```
/plugin marketplace update bagy-tray
```

## Problemas comuns

| Problema | O que fazer |
|---|---|
| O Claude não encontra as ferramentas | Rode `/mcp` e entre de novo no `agente-cs-tray` |
| "needs authentication" / pede login de novo | Normal depois de uma atualização do servidor: rode `/mcp` e faça login |
| Login recusado | Use a conta @bagy.com.br, não a pessoal |

Dúvidas: Ana Castro.

## Para quem mantém

- Servidor: `../agente-cs-tray/mcp-conversas` (deploy separado do agente de produção).
- Ao mudar a skill ou o conector, suba a `version` em
  `plugins/agente-cs-tray/.claude-plugin/plugin.json` e em `.claude-plugin/marketplace.json`.
