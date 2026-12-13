# Guia de rastreabilidade de requisitos

## Finalidade
A rastreabilidade permite responder: por que esta funcionalidade existe, qual requisito atende, como foi implementada e qual evidência demonstra que funciona?

## Cadeia recomendada
`Objetivo → Requisito → Regra/Caso de uso → História/Tarefa → Teste → Implementação`

A cadeia não precisa ser estritamente linear. Um requisito pode originar várias histórias e testes; uma história pode atender mais de um requisito, desde que a relação seja explícita.

## Identificadores
Use IDs estáveis e únicos dentro do projeto:
- Objetivos: `OBJ-001`
- Requisitos funcionais: `RF-001`
- Requisitos não funcionais: `RNF-001`
- Regras de negócio: `RN-001`
- Casos de uso: `UC-001`
- Histórias: `US-001`
- Tarefas técnicas: `TASK-001`
- Casos de teste: `CT-001`
- Decisões: `ADR-001`

Ajuste os prefixos se o projeto já tiver uma convenção; consistência importa mais que o prefixo escolhido.

## Como manter
1. Ao criar requisito, associe-o ao objetivo ou necessidade de origem.
2. Ao decompor requisito, relacione regras, casos de uso e histórias.
3. Ao criar testes, indique os requisitos e critérios cobertos.
4. Ao implementar, registre issue, PR, commit ou caminho de código relacionado.
5. Ao alterar ou remover um requisito, revise todos os itens dependentes.
6. Faça uma análise de lacunas em cada release.

## Estados e evidências
- **Não iniciado:** sem execução iniciada.
- **Em andamento:** trabalho em curso.
- **Implementado:** código presente; validação ainda não necessariamente concluída.
- **Verificado:** critério verificado por teste, inspeção, análise ou demonstração, com evidência.
- **Bloqueado:** depende de decisão ou recurso.
- **Descartado:** removido por decisão registrada.

Não confunda implementação com verificação. A evidência deve indicar o método, resultado e referência (por exemplo, nome do teste, execução de CI, PR ou relatório).

## Auditoria mínima por release
- Objetivos sem requisitos.
- Requisitos sem histórias ou casos de uso quando aplicável.
- Histórias sem origem identificada.
- Requisitos sem teste ou método de verificação.
- Testes sem requisito associado.
- Implementações sem vínculo com backlog, requisito ou ADR.
- Itens marcados como verificados sem evidência.

Use o arquivo [matriz de rastreabilidade](../templates/matriz-de-rastreabilidade.md) para manter o registro.
