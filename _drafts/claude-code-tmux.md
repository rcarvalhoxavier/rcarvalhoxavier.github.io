---
title: "Claude Code + tmux: várias sessões abertas, e nenhuma perdida no reboot"
description: "Como uso o tmux para manter várias sessões do Claude Code lado a lado, e o claude-ws, uma ferramenta que salva essas sessões e reabre todas depois de desligar o computador."
---

Hoje eu trabalho com várias sessões do [Claude Code](https://docs.claude.com/en/docs/claude-code) abertas ao mesmo tempo, uma por projeto: a automação da casa, o homelab, este blog. Cada sessão carrega um contexto que levou tempo para montar. Perder isso porque fechei a aba errada, ou porque o computador reiniciou, é frustrante.

Este post conta como resolvi isso em duas partes: o **tmux**, que já resolve boa parte do problema, e o **[claude-ws](https://github.com/rcarvalhoxavier/claude-ws)**, uma ferramenta pequena que escrevi para cobrir o que o tmux não cobre.

## Por que rodar o Claude Code no tmux

O [tmux](https://github.com/tmux/tmux) é um multiplexador de terminal: ele roda num servidor próprio, e o terminal que você vê é só uma janela para ele. Isso traz três vantagens para quem usa o Claude Code.

**1. Várias sessões, uma por janela.** Cada projeto fica numa janela do tmux, e eu alterno entre elas pelo teclado, sem procurar aba.

**2. A sessão não morre com o terminal.** Fechar o terminal ou perder a conexão SSH não encerra o Claude: ele continua rodando dentro do tmux. Para voltar, basta reconectar.

**3. Tela dividida.** O Claude num painel e um shell, um editor ou os logs no outro.

O básico para começar (o prefixo padrão do tmux é `Ctrl+b`):

```bash
# cria uma sessão do tmux chamada "claude"
tmux new -s claude
# roda o Claude Code dentro dela
claude
```

| Atalho | O que faz |
|---|---|
| `Ctrl+b` `c` | nova janela |
| `Ctrl+b` `n` / `p` | próxima / anterior |
| `Ctrl+b` `w` | lista de janelas para escolher |
| `Ctrl+b` `%` / `"` | divide a tela lado a lado / em cima e embaixo |
| `Ctrl+b` `d` | desconecta, deixando tudo rodando |

E para voltar depois:

```bash
tmux attach -t claude
```

### Um atalho para abrir sessões: `cw`

Abrir uma janela, entrar no diretório certo, renomear a janela e só então rodar o `claude` cansa. O `cw` faz isso num comando:

```bash
# janela nova no diretório atual
cw
# janela nova "meu-app", nesse diretório
cw ~/projetos/meu-app
# argumentos extras vão para o claude
cw . --model sonnet
```

Dentro do tmux, ele cria a janela na sessão atual. Fora do tmux, usa uma sessão chamada `claude` (criando-a se preciso) e entra nela. Um detalhe que faz diferença: o `claude` roda dentro do shell da janela, então sair do Claude não fecha a janela.

## O que o tmux não resolve: desligar o computador

O tmux guarda tudo na memória do servidor dele. Quando o computador desliga, o servidor morre e as sessões vão junto. Ao ligar de novo, sobra uma lista de conversas no histórico do Claude, e eu teria que lembrar qual estava em qual diretório e reabrir uma por uma com `claude --resume <id>`.

O `claude-ws` automatiza exatamente isso.

## claude-ws: salvar e restaurar as sessões

A ideia é simples: manter, o tempo todo, um registro de quais sessões do Claude estão abertas, em qual diretório e em qual janela do tmux. Depois do boot, um comando reabre tudo:

```bash
claude-ws restore
```

Ele recria as sessões e janelas do tmux na ordem em que estavam, refaz as divisões de tela e roda `claude --resume <id>` em cada uma, no diretório certo. Sessões que já estão abertas são puladas.

Outros comandos úteis:

| Comando | O que faz |
|---|---|
| `claude-ws status` | sessões abertas agora e onde estão no tmux |
| `claude-ws restore --dry-run` | só mostra o que seria aberto |
| `claude-ws save <nome>` | salva as sessões abertas com um nome |
| `claude-ws restore <nome>` | reabre um workspace salvo com nome |
| `claude-ws restore --history N` | reabre um dos snapshots automáticos anteriores |

### Como funciona

#### Hooks do Claude Code

O Claude Code permite registrar [hooks](https://docs.claude.com/en/docs/claude-code/hooks): comandos que ele roda em certos eventos. O `install.sh` registra três deles no `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [{ "hooks": [{
      "type": "command",
      "command": "~/.local/bin/claude-ws hook start",
      "async": true, "timeout": 10
    }] }],
    "UserPromptSubmit": [{ "hooks": [{
      "type": "command",
      "command": "~/.local/bin/claude-ws hook prompt",
      "async": true, "timeout": 10
    }] }],
    "SessionEnd": [{ "hooks": [{
      "type": "command",
      "command": "~/.local/bin/claude-ws hook end",
      "timeout": 5
    }] }]
  }
}
```

- **`SessionStart`** registra a sessão: o ID dela, o diretório e o painel do tmux onde está. Também pega o `/clear`, que gera um ID novo.
- **`UserPromptSubmit`** mantém o snapshot atualizado, no máximo uma vez a cada 30 segundos.
- **`SessionEnd`** tira a sessão do workspace, mas só quando a saída é explícita (`/exit` ou `Ctrl+D`).

Os dois primeiros rodam em segundo plano (`async`), então o Claude não espera por eles. E qualquer erro num hook vai para um arquivo de log, nunca para a tela: um hook não deve atrapalhar o Claude.

#### Desligar não salva nada, de propósito

Quando o computador desliga ou uma aba é fechada, o Claude recebe um sinal e não uma saída explícita. Nesse caso o `claude-ws` não mexe em nada, e o último snapshot fica exatamente como estava, com todas as sessões que estavam abertas. Além disso, um snapshot vazio nunca sobrescreve o anterior.

#### Saber que o computador reiniciou

O Linux gera um identificador novo a cada boot, em `/proc/sys/kernel/random/boot_id`. O `claude-ws` grava esse identificador em cada snapshot.

No primeiro salvamento depois de ligar o computador, ele percebe que o boot mudou e guarda o estado anterior como `boot-anterior`. É esse que o `restore` reabre. Assim, se eu abrir um Claude novo antes de restaurar, o estado de antes do desligamento continua a salvo.

#### Não confundir processos

O registro é feito por processo: cada `claude` aberto tem um arquivo com o número do processo (PID). Só que, depois de um reboot, o mesmo número pode pertencer a outro programa. Por isso o registro guarda também o momento em que o processo começou (lido de `/proc/<pid>/stat`) e o boot. Uma sessão só conta como viva se os três baterem.

## Instalação

```bash
git clone https://github.com/rcarvalhoxavier/claude-ws.git
cd claude-ws
# links em ~/.local/bin e hooks no ~/.claude/settings.json
./install.sh
# opcional: registra as sessões que já estavam abertas
claude-ws adopt
```

O `install.sh` faz backup do `settings.json` antes de mexer, pode rodar de novo sem duplicar nada e tem um `--uninstall`. Ele cria links para os scripts, então o clone deve ficar onde está; para atualizar, basta `git pull`.

Os requisitos são poucos: Linux, tmux, Python 3 (só a biblioteca padrão) e o `jq`, usado apenas na instalação.

## Limitações

- **Só Linux.** O `claude-ws` lê informações dos processos no `/proc`, que não existe no macOS.
- **Só o tmux é restaurado.** Abas do emulador de terminal viram janelas do tmux.
- **O `adopt` depende de um arquivo interno do Claude Code** (`~/.claude/sessions/<pid>.json`), que pode mudar entre versões. O fluxo normal, pelos hooks, usa só a interface documentada.

## Conclusão

O tmux resolve o dia a dia: várias sessões do Claude organizadas, que sobrevivem a um terminal fechado ou a uma conexão caída. O `claude-ws` fecha a lacuna que sobra, o reboot, com um registro mantido pelos próprios hooks do Claude Code.

O código está no GitHub, com licença MIT: **[rcarvalhoxavier/claude-ws](https://github.com/rcarvalhoxavier/claude-ws)**. Sugestões e issues são bem-vindas.
