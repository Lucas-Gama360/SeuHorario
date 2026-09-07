# ADR 001 – Padrões de commit

## Status

Definido

## Contexto

O sistema precisa seguir um padrão rígido de commit para facilitar rastreabilidade e revisão.

## Decisão

Padrão de commits:

- chore - Criou estrutura
- feat - Criou algo funcional
- fix - Corrigiu erro
- refactor - Refatorou
- docs - Apenas docs
- test - Testes no geral

- mensagens de commit devem ser escritas em inglês, ser generalizadas e usar letras minúsculas (exceto siglas e nomes próprios)
- o escopo é obrigatório e deve identificar a área afetada pelo commit

Formato: `tipo(escopo): mensagem`

Fluxo:
1- git add
2- git commit -m "feat(escopo): mensagem"
3- git push

## Consequências

- Padrão de versionamento
- Facilidade na localização e identificação de alterações no repositório
- Boas práticas
- Diffs de review limpos, sem ruído de formatação automática