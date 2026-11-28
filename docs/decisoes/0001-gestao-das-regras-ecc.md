# 0001 — Gestão das regras genéricas (ECC) em `.claude/rules/ecc/`

- Data: 2026-11-28
- Estado: aceita

## Contexto
A pasta `.claude/rules/ecc/` veio do pacote ECC, com regras para ~20 linguagens. As
regras de linguagem só carregam quando o Claude mexe em arquivo do tipo certo (têm
`paths:`), mas as de `common/` e o `README.md` carregam **em toda sessão**. Várias
contradiziam o `CLAUDE.md` (agentes chamados sem eu pedir, pesquisa obrigatória
antes de implementar, padrões de API que não usamos) ou eram irrelevantes
(seleção de modelo, hooks, instalação do ECC).

## Decisão
1. **Mantidas** só as linguagens que o projeto usa (ver `.claude/rules/ecc/`).
2. **Tiradas do carregamento automático** e movidas para `.claude/ecc-referencia/`
   (continuam no repositório, só não são lidas toda sessão): `README.md`,
   `common/agents.md`, `common/development-workflow.md`, `common/hooks.md`,
   `common/patterns.md`, `common/performance.md`.
3. **Mantidas em `common/`:** `coding-style`, `security`, `testing`, `code-review`,
   `git-workflow`.
4. **Em conflito, o `CLAUDE.md` do projeto vale mais** que qualquer regra do ECC.

## Alternativas descartadas
- Apagar tudo: perderia a segurança/estilo genéricos.
- Editar os arquivos do ECC no lugar: dificulta atualizar o pacote depois.

## Consequências
- Contexto inicial menor em toda sessão.
- Para voltar uma regra ao carregamento automático, mova o arquivo de
  `.claude/ecc-referencia/` de volta para `.claude/rules/ecc/`.
- `common/testing.md` ainda exige TDD e 80% de cobertura; está em aberto se isso vale
  para este projeto (decisão do dono do projeto).
