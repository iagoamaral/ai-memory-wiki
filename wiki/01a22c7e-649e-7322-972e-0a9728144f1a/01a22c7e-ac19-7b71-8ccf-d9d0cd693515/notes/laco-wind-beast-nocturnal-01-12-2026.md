---
kind: fact
entities:
- wind beast
- routines day
- buy-energy
- nocturnal
tier: episodic
type: Fact
generated:
  by: process:ai-memory/3.6.5
  at: 2026-12-01T21:03:28Z
---
# Laço da Wind Beast no Nocturnal, 01/12/2026

Pedido do usuário: iniciar o laço, **aprovar o plano antes** (aprovado), monitorar e corrigir o que aparecesse. Ele mandou parar às 17:35.

## Comando (sem runas)
`routines day --serial 127.0.0.1:16384 --replay 60 --dungeon "Rift Dungeon" --stage "Wind Beast" --no-rival --buy-energy --run-dir %APPDATA%\RuneBot\routines\windbeast-20261126`
Ciclo: Replay x60 → coleta → Arena Match-up → Rift → Replay. Parar: arquivo `STOP` (~2 s). Nunca acrescentar `--replay-runes` sem pedido.

## Resultado
- 09:50–12:40 (código antigo, log.6): 2 voltas, Replay parou cedo duas vezes (ver [[gotchas/replay-avisos-de-rede-e-carregamento]]).
- 12:40–17:35 (código corrigido, log.7, PID 1868): 7 voltas com Replay 60/60 quase sempre (1 derrota, a do aviso de rede), Arena só vitórias salvo 1 derrota por volta, Rift 2–5 lutas por volta (cristais), 3 compras de energia (270 cristais), 0 erros. Resumo final: Arenas 5, coletas 5.

## Estado ao parar
`STOP` ficou na pasta. Para retomar: apagar `STOP` e relançar o mesmo comando (log.8), de preferência entre corridas.

## Git
Commit `f053665` (correções) e commit de documentação; `lau-rotina-diaria` mergeada em `main` e enviada ao remoto. Ficaram fora, por serem anteriores à sessão: `runebot/builds/deck_ui.py`, `tests/unit/test_deck_ui.py`, `tests/fixtures/lausummon-9.4.1/`.
