# Metodologia IA-Dev

## Propósito
Organizar o uso de IA no ciclo de vida de software, da descoberta à evolução. A profundidade do processo deve ser proporcional ao risco, à complexidade e ao custo de mudança.

## Papéis
- **Responsável pelo produto:** define problema, objetivos, usuários, regras e prioridades.
- **Engenharia:** avalia viabilidade, arquitetura, qualidade, operação e implementação.
- **IA:** estrutura informações, aponta lacunas, sugere alternativas, gera artefatos e apoia revisões.
- **Especialistas:** validam domínio, segurança, conformidade e operação.

A IA não é autoridade final sobre regras de negócio, obrigações legais ou segurança.

## Classificação da informação
Use em todos os artefatos: **Confirmado**, **Premissa**, **Proposta**, **Pendente** e **Descartado**. Registre impacto e forma de validação das premissas importantes.

## Fases

### 0. Preparação
Compreender contexto, objetivo, restrições e materiais existentes. Saída: briefing e questões em aberto.

### 1. Descoberta do produto
Investigar problema, usuários, contexto, dores, alternativas, objetivos e métricas. Saída: visão do produto, jornadas, hipóteses e riscos.

### 2. Requisitos
Definir escopo, atores, fluxos, requisitos funcionais e não funcionais, regras, integrações e restrições. Saída: especificação, glossário, casos de uso e critérios de aceite.

### 3. Auditoria e validação
Verificar completude, consistência, clareza, necessidade, viabilidade, prioridade, testabilidade, segurança, privacidade e rastreabilidade. Saída: achados e requisitos revisados.

### 4. Modelagem de domínio
Identificar linguagem ubíqua, conceitos, entidades, objetos de valor, estados, invariantes, eventos e limites de contexto. Não impor DDD tático sem necessidade. Saída: modelo e regras do domínio.

### 5. Modelagem de dados
Definir dados persistidos, relacionamentos, integridade, índices, auditoria, retenção e migrações. Saída: modelos e dicionário de dados.

### 6. Arquitetura
Definir atributos de qualidade, módulos, componentes, fluxos, contratos, segurança, disponibilidade, observabilidade e operação. Saída: visão arquitetural, riscos e ADRs.

### 7. Seleção tecnológica
Comparar alternativas por adequação, compatibilidade, maturidade, suporte, segurança, experiência da equipe, custo e operação. Consultar fontes oficiais atuais. Saída: matriz e decisões registradas.

### 8. Backlog
Decompor objetivos e requisitos em épicos, histórias, tarefas e critérios de aceite. Priorizar valor, risco e dependências. Saída: backlog e roadmap inicial.

### 9. Bootstrap
Definir repositório, convenções, ambiente local, configuração, CI, testes, observabilidade e documentação. Saída: projeto inicial reproduzível.

### 10. Implementação incremental
Implementar pequenas fatias de valor, com critérios de aceite, testes e revisão de impacto. Saída: incremento validado e documentação atualizada.

### Contínua. Qualidade e evolução
Acompanhar defeitos, riscos, métricas, dívida técnica, segurança e mudanças do ambiente. Atualizar requisitos e arquitetura quando houver novas evidências.

## Qualidade dos requisitos
Cada requisito deve ser necessário, claro, singular, viável, verificável e rastreável. Requisitos não funcionais precisam de contexto, métrica, limite e método de verificação sempre que possível.

## Rastreabilidade
Objetivo → Requisito → Regra/Caso de uso → História/Tarefa → Teste → Implementação. Use identificadores estáveis e registre dependências.

## Gestão de mudanças
Registre o que mudou, por quê, origem, artefatos impactados, efeito em custo/prazo/risco, decisão, responsável e testes/documentos afetados.

## Uso responsável da IA
Não envie segredos ou dados pessoais sem autorização. Valide conteúdo de alto impacto. Verifique licenças e dependências. Trate saídas como propostas. Exija evidência para afirmações sobre comandos, testes e deploys.

## Passagem entre fases
Avance quando houver entendimento suficiente e pendências visíveis e aceitáveis. Aumente o rigor em decisões caras ou irreversíveis.
