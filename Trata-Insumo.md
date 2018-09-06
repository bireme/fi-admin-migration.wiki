* Limpa;
* Analisa;
* Padroniza conforme a Metodologia LILACS.
  * Tratamento por campo#

**00_trata_insumo.sh**
1. O Scripts Principal que inicia processo

**clean_all.sh**
1. Cria o Master;
2. Limpa a base com o mxcp;
3. Desbloqueia os registros com retag unlock

**initial_analyze.sh**
1. Gera o relatório dos campos com mxf0
2. Gera os arquivos dos campos da metodologia, processamente e Não LILACS;
3. Gera alguns relatórios de conteudo

**cread_scripts.sh** 
1. Conforme os campos da base cria os scripts que padronização dos campos conforme a tabela de configuração

**clean_fields.sh**
1. Limpa os campos utilizados no processamento movendos para o campo de Nota [61];

**stand_fields.sh**
1. Executa os scripts do campos pré-selecionados
* **fields_scritp001.sh**	
  * 	cpo002

* **fields_scritp002.sh**
  *	cpo001
  *	cpo004
  *	cpo005
  *	cpo010
  *	cpo014
  *	cpo016
  *	cpo023
  *	cpo038
  *	cpo040
  *	cpo057
  *	cpo067
  *	cpo071
  *	cpo083
  *	cpo085
  *	cpo087
  *	cpo091
  *	cpo111
  *	cpo112
  *	cpo114
  *	cpo115
  *	cpo700

* **fields_scritp003.sh**	
  *	cpo006
  *	cpo008
  *	cpo012
  *	cpo013
  *	cpo018
  *	cpo019
  *	cpo025
  *	cpo065
  *	cpo088

* **fields_scritp004.sh**
  *	cpo009
  *	cpo030
  *	cpo113

* **fields_scritp005.sh**
  *	cpo110

**cread_master.sh**
1. Cria o master

**index_master**
1. Inverte a base

**join_fields.sh**
1. Join dos campos alterardos

**file_out.sh**
1. Apaga os campos que foram alterados

**end_analyze**
1. Analise final
2. Gera Relatórios