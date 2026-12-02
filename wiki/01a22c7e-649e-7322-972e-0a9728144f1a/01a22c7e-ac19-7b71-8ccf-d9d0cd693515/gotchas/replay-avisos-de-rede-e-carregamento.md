---
kind: gotcha
abstract: Replay do RuneBot acabava cedo por carregamento >16 s do Rift Dungeon e por aviso 'Network connection delayed'; corrigido em f053665 (espera ~40 s, Yes no aviso). Falta tratar o aviso dentro de finish_battle.
entities:
- replay
- network_delayed
- finish_battle
- rift dungeon
source_files:
- path: runebot/routines/flows.py
  commit: f053665
- path: runebot/routines/sprites.py
  commit: f053665
tier: semantic
type: Gotcha
generated:
  by: process:ai-memory/3.6.5
  at: 2026-12-01T21:03:26Z
---
# Replay: avisos de rede e carregamento longo (Nocturnal 9.4.0)

Achados em 01/12/2026 no laço da Wind Beast (`routines day --replay 60 --stage "Wind Beast"`), commit `f053665`.

## Sintomas e causas
- **Replay acabava em "tela inesperada (unknown)"** (corridas 10 e 43): o carregamento do Rift Dungeon passou de 16 s, que era a espera máxima por tela desconhecida (`replay_loop`, 8 tentativas de 2 s). Agora são 20 tentativas (~40 s).
- **"Network connection delayed. Resend Battle Results? (If Battle Results are not sent, the battle will count as a loss.)"** era tela desconhecida: a luta contava derrota e o Replay parava com "menu de Replay não apareceu". É diferente do "Unstable network connection. Resend the battle info?" (`NETWORK_RESEND`), que já era tratado.

## Correção
- `Screen.NETWORK_DELAYED` (recorte `runebot/routines/data/network_delayed_text.png`, fixture `tests/fixtures/nocturnal-9.3.9/routines/network_delayed.png`): `look()` toca Yes em (527, 478), o mesmo ponto do Scout pause, e soma em `resends`. O Yes é grátis.
- Validado ao vivo às 13:25: o bot reenviou e o laço seguiu.

## Pendência
Quando o aviso chega no fim da luta, `finish_battle` pode ler a corrida como `loss` antes do `look()` tocar Yes (placar do bot, corrida 41). Não foi confirmado se o jogo contou vitória. Se repetir, tratar o aviso dentro de `finish_battle`. Item em `BACKLOG.md`.

## Como apontar
Sem `adb` no PATH do PowerShell, usar `routines`/`capture`. Argumentos com espaço no `Start-Process` precisam de aspas embutidas (`'"Rift Dungeon"'`), senão o argparse quebra.
