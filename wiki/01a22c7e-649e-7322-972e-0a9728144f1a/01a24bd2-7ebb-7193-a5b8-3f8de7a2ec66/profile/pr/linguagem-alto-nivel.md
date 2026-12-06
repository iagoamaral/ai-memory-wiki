---
kind: rule
pinned: true
tier: semantic
type: Note
generated:
  by: process:ai-memory/3.6.5
  at: 2026-12-06T14:46:55Z
---
# Linguagem de alto nível em PRs e resumos de entrega

Escreva descrições de Pull Requests e resumos de conclusão em linguagem de alto nível, clara e orientada a negócio ("O que foi resolvido" e "O que falta"), evitando jargão técnico desnecessário.

## Regras
- No corpo dos PRs (Dona Poli / Governança+ / Transição), abrir com um resumo executivo/de alto nível explicando o problema resolvido e o benefício prático para o usuário ou operação.
- Manter informações operacionais obrigatórias (flag de rollback, consulta de medição pós-deploy, evidências de validação/CI) em seções organizadas e fáceis de ler, sem transformar o resumo principal em lista de nomes internos de funções.
- Ao concluir cada item, avisar o usuário resumindo em alto nível: **O que foi resolvido** e **O que falta**.
