# IA-Dev — Framework de Engenharia de Software Assistida por IA

Framework reutilizável para conduzir projetos de software com apoio de IA, da descoberta do problema à validação dos requisitos, modelagem, arquitetura, planejamento, implementação e evolução.

## Objetivos
- Transformar ideias em requisitos claros, verificáveis e rastreáveis.
- Identificar lacunas, ambiguidades, contradições, premissas e riscos.
- Modelar domínio, dados e arquitetura antes de decisões difíceis de reverter.
- Escolher tecnologias com critérios explícitos e fontes confiáveis.
- Gerar backlog incremental e critérios de aceite testáveis.
- Permitir que uma IA retome um projeto existente sem presumir seu estado.

## Como começar um projeto
1. Leia [a metodologia](framework/metodologia.md) e o [fluxo de trabalho](framework/fluxo-de-trabalho.md).
2. Copie o [Prompt Mestre](prompts/00-prompt-mestre.md).
3. Conduza a descoberta e a especificação antes de implementar.
4. Use os [templates](templates/) e [checklists](checklists/) para registrar os resultados.
5. Mantenha IDs e relações usando a [matriz de rastreabilidade](templates/matriz-de-rastreabilidade.md).
6. Registre decisões importantes em ADRs.
7. Para retomar um projeto em andamento, use o [Prompt de Continuidade](prompts/12-continuidade-de-projeto.md).

## Etapas
Preparação → Descoberta → Requisitos → Auditoria → Domínio → Dados → Arquitetura → Tecnologia → Backlog → Bootstrap → Implementação → Revisão contínua.

## Estrutura
- `framework/`: metodologia, fluxo, estrutura e governança.
- `prompts/`: comandos reutilizáveis por fase.
- `templates/`: modelos de documentos e artefatos.
- `checklists/`: listas de verificação.
- `VERSION`: versão atual do framework.
- `CHANGELOG.md`: histórico de alterações.

## Rastreabilidade
Mantenha a cadeia:

`Objetivo → Requisito → Regra/Caso de uso → História/Tarefa → Teste → Implementação`

A matriz deve mostrar cobertura e lacunas. Um item não deve ser marcado como implementado ou testado sem evidência verificável. Consulte o [guia de rastreabilidade](framework/rastreabilidade.md).

## Versionamento
O framework segue versionamento semântico (`MAJOR.MINOR.PATCH`). Consulte [política de versões](framework/versionamento.md) e o [histórico](CHANGELOG.md).

## Princípios
1. Não começar pela tecnologia ou código antes de compreender o problema.
2. Separar fatos confirmados, premissas, propostas, pendências e decisões descartadas.
3. Não inventar regras, dados, integrações, versões ou resultados de execução.
4. Consultar fontes oficiais atuais para decisões técnicas.
5. Tornar requisitos observáveis e testáveis.
6. Rastrear objetivos, requisitos, regras, histórias, testes e implementação.
7. Fazer entregas pequenas, revisáveis e executáveis.
8. Registrar decisões, alternativas e consequências.
9. Considerar segurança, privacidade, acessibilidade, operação e manutenção.

## Status da informação
- **Confirmado**: informado pelo responsável ou comprovado por evidência.
- **Premissa**: hipótese temporária que precisa de validação.
- **Proposta**: recomendação ainda não aprovada.
- **Pendente**: informação necessária indisponível.
- **Descartado**: alternativa analisada e rejeitada, com justificativa.

A IA apoia a engenharia, mas o responsável pelo produto valida regras, escopo, prioridades e riscos. Defina uma licença antes de redistribuir ou reutilizar publicamente este material.
