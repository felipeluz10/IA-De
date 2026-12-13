# IA-Dev — Framework de Engenharia de Software Assistida por IA

Framework reutilizável para conduzir projetos de software com apoio de IA, da descoberta do problema à validação dos requisitos, modelagem, arquitetura, planejamento, implementação e evolução.

## Objetivos
- Transformar ideias em requisitos claros, verificáveis e rastreáveis.
- Identificar lacunas, ambiguidades, contradições, premissas e riscos.
- Modelar domínio, dados e arquitetura antes de decisões difíceis de reverter.
- Escolher tecnologias com critérios explícitos e fontes confiáveis.
- Gerar backlog incremental e critérios de aceite testáveis.

## Como usar
1. Leia a metodologia em `framework/metodologia.md`.
2. Copie o Prompt Mestre em `prompts/00-prompt-mestre.md`.
3. Siga o fluxo em `framework/fluxo-de-trabalho.md`.
4. Salve os resultados usando os modelos em `templates/` e `checklists/`.

## Etapas
Preparação → Descoberta → Requisitos → Auditoria → Domínio → Dados → Arquitetura → Tecnologia → Backlog → Bootstrap → Implementação → Revisão contínua.

## Estrutura
- `framework/`: metodologia, fluxo e estrutura sugerida.
- `prompts/`: comandos reutilizáveis por fase.
- `templates/`: modelos de documentos e artefatos.
- `checklists/`: listas de verificação.

## Princípios
1. Não começar pela tecnologia ou código antes de compreender o problema.
2. Separar fatos confirmados, premissas, propostas, pendências e decisões descartadas.
3. Não inventar regras, dados, integrações, versões ou resultados de execução.
4. Consultar fontes oficiais atuais para decisões técnicas.
5. Tornar requisitos observáveis e testáveis.
6. Rastrear objetivos → requisitos → regras/casos de uso → histórias → testes → implementação.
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
