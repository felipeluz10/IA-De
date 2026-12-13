# Matriz de rastreabilidade

A matriz conecta a intenção do produto à evidência de que o sistema atende ao que foi solicitado. Mantenha os identificadores estáveis mesmo quando descrições forem revisadas.

## Matriz principal

| Objetivo | Requisito | Regra/Caso de uso | História/Tarefa | Teste | Implementação (arquivo/PR) | Status/Evidência |
|---|---|---|---|---|---|---|

## Regras de preenchimento
- **Objetivo:** identificador e resultado de negócio esperado (OBJ-001).
- **Requisito:** RF, RNF ou restrição relacionada.
- **Regra/Caso de uso:** RN ou UC que define comportamento ou condição.
- **História/Tarefa:** item do backlog que entrega o requisito.
- **Teste:** identificador do teste ou cenário que verifica o comportamento.
- **Implementação:** caminho do código, commit ou pull request; não basta citar um módulo genericamente.
- **Status/Evidência:** estado atual e referência verificável.

## Estados recomendados
- **Não iniciado:** ainda não há trabalho iniciado.
- **Em andamento:** implementação ou validação em curso.
- **Implementado:** código existe, mas a validação pode estar pendente.
- **Verificado:** critério validado por teste, inspeção ou demonstração com evidência.
- **Bloqueado:** depende de decisão, recurso ou item externo.
- **Descartado:** requisito removido por decisão registrada.

Não use "concluído" como sinônimo automático de "testado". Registre o tipo de verificação e sua evidência.

## Análises periódicas
1. Objetivos sem requisitos associados.
2. Requisitos sem regra, caso de uso ou história quando aplicável.
3. Histórias sem requisito ou objetivo de origem.
4. Requisitos sem testes ou método de verificação.
5. Testes sem requisito associado.
6. Itens marcados como verificados sem evidência.
7. Código alterado sem requisito, história ou decisão relacionada.

## Exemplo ilustrativo

| Objetivo | Requisito | Regra/Caso de uso | História/Tarefa | Teste | Implementação | Status/Evidência |
|---|---|---|---|---|---|---|
| OBJ-001 — Usuário acompanha seus estudos | RF-004 — Consultar histórico | UC-003 — Consultar sessões | US-012 — Exibir histórico | CT-021 — Histórico ordenado | `StudyHistoryController`, PR #42 | Verificado — CI #118 |

O exemplo é fictício; substitua IDs e referências pelos artefatos reais do projeto.
