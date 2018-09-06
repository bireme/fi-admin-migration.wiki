# Fluxo de Migração

**1. Pré-processamento:** https://github.com/bireme/fi-admin-migration/wiki/Pr%C3%A9-Processamento
* Para os registros do SciELO.org e Submission.

2. Trata Insumo:
* Analisa;
* Limpa;
* Padroniza conforme a Metodologia LILACS.
  * Tratamento por campo# 

3. Deduplicação:
* Checa a duplicidade dos registros:
  * Gera três saídas: 
    * OUT1 - Duplicação na Propria base
    * OUT2 - Duplicação da base a ser migrada com a base que esta no FI-ADMIN
    * OUT_OK - Registros que estão OK para migração
* Trata os arquivos de saida
* Marca os registros com o resultado da DeDuplicação
* Separa os arquivos

4. Checa o Fonte:
* Verifica se os registros que vão ser migrados tem fonte no FI-ADMIN para trazer o PK da fonte.

5. Particiona ISO
6. Gera o Json
7. Teste de Inclusão I
8. Concatena Json
9. Teste de Inclusão II
10. Importa na Produção
