# Política de versionamento do IA-Dev

O framework usa versionamento semântico no formato `MAJOR.MINOR.PATCH`.

## Significado das versões
- **MAJOR:** mudança incompatível na metodologia, nos identificadores ou na estrutura que exija adaptação relevante de projetos que usam versões anteriores.
- **MINOR:** inclusão de fase, prompt, template, checklist ou orientação compatível com o uso existente.
- **PATCH:** correção editorial, esclarecimento ou ajuste que não altera o fluxo nem quebra compatibilidade.

## Regras
1. A versão publicada deve estar no arquivo `VERSION`.
2. Toda alteração relevante deve ter uma entrada no `CHANGELOG.md`.
3. Prompts e templates devem manter nomes e finalidade estáveis sempre que possível.
4. Mudanças incompatíveis devem explicar como migrar projetos existentes.
5. Não marque uma versão como release concluída sem revisar os arquivos e validar links e referências internas.
6. Prefira tags Git no formato `vMAJOR.MINOR.PATCH` para releases.
7. A versão de desenvolvimento pode ser identificada como próxima versão planejada no changelog, sem alterar o arquivo VERSION até a publicação.

## Processo para publicar uma versão
1. Revise alterações desde a última versão.
2. Atualize CHANGELOG.md com novidades, correções, remoções e migrações.
3. Atualize VERSION.
4. Verifique referências internas e estrutura dos diretórios.
5. Revise os prompts e templates afetados.
6. Faça uma revisão final do diff.
7. Crie a tag correspondente após a validação.
8. Registre limitações conhecidas.

## Estado inicial
A versão inicial deste framework é `1.0.0`. Ela representa a primeira organização consolidada da metodologia, prompts, templates e checklists. Evoluções posteriores devem ser registradas no changelog.
