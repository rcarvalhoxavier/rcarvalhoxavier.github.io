---
title: "Claude Code no tmux (e como trago as sessões de volta depois do reboot)"
description: "Como organizo várias sessões do Claude Code no tmux e o claude-ws, um script que reabre todas elas depois que o computador desliga."
---

Hoje eu deixo várias sessões do [Claude Code](https://code.claude.com/docs/en/overview) abertas ao mesmo tempo, uma por projeto: a automação da casa, o homelab, este blog. Cada uma tem um contexto que deu trabalho para montar, e perder isso porque fechei a aba errada ou porque o computador reiniciou irrita.

> **TODO (Rodrigo):** uma ou duas frases sobre a vez em que isso aconteceu de verdade: o que você estava fazendo e quantas sessões foram embora.

O tmux resolve metade disso. A outra metade virou o [claude-ws](https://github.com/rcarvalhoxavier/claude-ws), um script que escrevi para reabrir tudo depois do reboot.

## O Claude Code mora no tmux

O [tmux](https://github.com/tmux/tmux) é um multiplexador de terminal. Ele roda como um servidor separado, e o terminal que eu vejo é só um cliente conectado nele. Para o Claude Code, isso quer dizer três coisas na prática: cada projeto fica numa janela e eu troco entre elas pelo teclado, em vez de caçar aba; fechar o terminal ou cair o SSH não mata o Claude, ele continua lá e é só reconectar; e dá para dividir a tela, com o Claude de um lado e um shell ou um `tail -f` do outro.

Para quem nunca usou, o começo é este:

```bash
tmux new -s claude    # cria a sessão "claude"
claude
```

E a colinha dos atalhos que mais uso (o prefixo padrão é `Ctrl+b`):

| Atalho | O que faz |
|---|---|
| `Ctrl+b` `c` | nova janela |
| `Ctrl+b` `n` / `p` | próxima / anterior |
| `Ctrl+b` `w` | escolher a janela numa lista |
| `Ctrl+b` `%` / `"` | dividir lado a lado / em cima e embaixo |
| `Ctrl+b` `d` | sair do tmux deixando tudo rodando |

Para voltar depois, `tmux attach -t claude`.

### `cw`: uma janela nova com o Claude dentro

Abrir janela, entrar no diretório, renomear a janela e só então rodar o `claude` é chato o bastante para virar script. Virou o `cw`:

```bash
cw                      # no diretório atual
cw ~/projetos/meu-app   # janela "meu-app", já nesse diretório
cw . --model sonnet     # o resto vai para o claude
```

Dentro do tmux, ele abre a janela na sessão atual. Fora, usa (ou cria) uma sessão chamada `claude` e entra nela. O `claude` é digitado no shell da janela em vez de ser o processo dela, então quando eu saio do Claude a janela continua lá, com o shell no diretório do projeto.

## O problema: o reboot

O tmux guarda tudo em memória. Desligou o computador, o servidor morre e leva as sessões junto. As conversas continuam salvas pelo próprio Claude, mas eu teria que lembrar qual estava em qual diretório e reabrir uma por uma com `claude --resume <id>`. O `claude --continue` não ajuda muito: ele pega só a conversa mais recente do diretório.

Quem usa tmux há tempo vai lembrar do [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect) com o continuum. Ele salva janelas, painéis e diretórios, e até religa alguns programas, mas só conhece a linha de comando do processo. Para o Claude, isso é `claude`, sem o ID da conversa, que ainda por cima muda a cada `/clear`. Quem sabe qual conversa está em qual painel é o próprio Claude, e ele conta isso pelos hooks.

## claude-ws

O `claude-ws` mantém, o tempo todo, uma lista de quais sessões do Claude estão abertas, em qual diretório e em qual painel do tmux. Depois do boot, eu rodo:

```
$ claude-ws restore --dry-run
```

> **TODO (Rodrigo):** colar aqui a saída real da sua máquina, depois de um reboot.

Tirando o `--dry-run`, ele recria as janelas na ordem em que estavam e roda `claude --resume <id>` em cada uma, no diretório certo. O que já está aberto ele pula. Uma sessão que nunca recebeu mensagem não tem conversa para retomar, então volta como um `claude` novo no mesmo diretório. Também dá para salvar um conjunto com nome (`claude-ws save trabalho`) e reabrir depois (`claude-ws restore trabalho`). O `claude-ws status` mostra o que está registrado agora.

Uma coisa para saber: só o Claude volta. Se eu tinha o Claude de um lado e um shell do outro, a janela volta só com o Claude. Dois Claudes na mesma janela voltam com a divisão de antes.

Para instalar:

```bash
git clone https://github.com/rcarvalhoxavier/claude-ws.git
cd claude-ws
./install.sh       # links em ~/.local/bin e hooks no settings.json
claude-ws adopt    # opcional: registra as sessões já abertas
```

O `install.sh` cria links simbólicos para os scripts, então o clone fica onde está e atualizar é um `git pull`. Ele faz uma cópia do `~/.claude/settings.json` antes de mexer, pode rodar de novo sem duplicar nada e tem `--uninstall`. Precisa de Linux, tmux, Python 3 (só a biblioteca padrão) e jq (só na instalação), e do `~/.local/bin` no PATH.

## Como funciona

### Os hooks

O Claude Code roda [hooks](https://code.claude.com/docs/en/hooks) em certos eventos, e o `install.sh` registra três no `~/.claude/settings.json`:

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

O `SessionStart` roda quando uma sessão começa e de novo depois de um `/clear`, que troca o ID da conversa. O hook sobe a árvore de processos até achar o `claude` que o chamou, anota o ID, o diretório e o painel do tmux, e atualiza o snapshot. Execuções com `claude -p` são ignoradas.

O `UserPromptSubmit` existe porque o tmux muda sem o Claude saber: janela renomeada, painel dividido, janela movida. Como ele roda a cada prompt, a gravação do snapshot fica limitada a uma a cada 30 segundos.

O `SessionEnd` tira a sessão da lista, mas só quando eu saio de propósito, com `/exit` ou `Ctrl+D`. Qualquer outro motivo é ignorado, e é isso que faz a próxima parte funcionar.

Os dois primeiros são `async`, então o Claude não espera por eles. O `SessionEnd` é síncrono e ganhou `timeout` de 5 s porque o limite padrão desse evento é bem curto. Erros do script vão para `~/.local/state/claude-ws/hook.log`, nunca para a tela do Claude.

O `claude-ws` não guarda conversa nenhuma: só ID, diretório e posição no tmux. As conversas continuam nos arquivos do próprio Claude, em `~/.claude/projects/`.

### Desligar, reiniciar, e o PID que volta

Quando o computador desliga, o Claude morre por sinal, não por `/exit`, e o claude-ws não toca em nada. O último snapshot fica com todas as sessões que estavam abertas, que é justamente o que eu quero reabrir. E um snapshot vazio nunca sobrescreve o anterior.

Isso vale para o desligamento, quando tudo morre junto. Se eu matar só uma janela e continuar trabalhando nas outras, o próximo salvamento já não tem aquela sessão. Para esse caso existe o histórico: os últimos 30 snapshots diferentes ficam guardados, e `claude-ws restore --history N` reabre qualquer um (o 1 é o mais recente).

O Linux gera um ID novo a cada boot (`/proc/sys/kernel/random/boot_id`), e cada snapshot guarda esse ID. No primeiro salvamento depois de ligar o computador, o claude-ws vê que o boot mudou e renomeia o snapshot antigo para `boot-anterior` antes de gravar o novo. Se eu abrir um Claude antes de lembrar de restaurar, o estado de antes do desligamento continua lá, e é ele que o `restore` abre. E se o tmux cair sem reboot, o `restore` vê que as sessões do último snapshot não estão abertas e reabre essas.

O registro é um arquivo por processo, com o PID no nome. PID sozinho não basta, porque o número é reaproveitado. Então o registro guarda também o starttime do processo (campo 22 de `/proc/<pid>/stat`). Só que o starttime é contado em ticks desde o boot, e de um boot para o outro um processo pode repetir PID e starttime. Por isso entra o `boot_id`: a sessão só conta como viva se os três baterem.

## Limitações

- Só Linux: depende do `/proc`, que o macOS não tem.
- Só o Claude volta, como contei acima. Sessões que estavam fora do tmux viram janelas na sessão `claude`.
- O `adopt` lê `~/.claude/sessions/<pid>.json`, um arquivo interno do Claude Code que pode mudar a qualquer versão. O resto usa só os hooks, que são documentados.
- Testei com tmux 3.4 e Claude Code 2.1.x.

O código está no GitHub, MIT: [rcarvalhoxavier/claude-ws](https://github.com/rcarvalhoxavier/claude-ws). Se quebrar com alguma versão nova do Claude Code, abre uma issue.
