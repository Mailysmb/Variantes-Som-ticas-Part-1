# Variantes Somáticas 1
___
### Objetivo: 
#### 1. Fazer a filtragem de variantes de câncer somáticas do VCF até o CGI (Cancer Genome Interpreter), para difenciar variantes drivers ou passengers de câncer do seu VCF   
#### 2. Analisar as amostras WP048, WP017, WP019, WP058 e WP068.
#### 3. Montar uma tabela geral que reúne informações das 5 amostras analisadas.
___
#### 1. Clonar o github IMABRASIL-HG38
```
!git clone https://github.com/renatopuga/lmabrasil-hg38.git 
```
#### Output gerado
```
Cloning into 'lmabrasil-hg38'...
remote: Enumerating objects: 226, done.
remote: Counting objects: 100% (168/168), done.
remote: Compressing objects: 100% (108/108), done.
remote: Total 226 (delta 90), reused 114 (delta 56), pack-reused 58 (from 1)
Receiving objects: 100% (226/226), 8.63 MiB | 12.89 MiB/s, done.
Resolving deltas: 100% (106/106), done.
```
___
#### 2. Vá até o github lmabrasil-hg38 na sessão Usando CGI via API Rest no Google Colab.
> Vai cortar pelas colunas de 1 a 4 e criar um novo arquivo chamado df_WP048-cgi.txt e listar as 10 primeiras linhas \
> Coluna 1: CHROM (converte para CHR) - formato que o CGI gosta \
> Coluna 2: POS \
> Coluna 3: REF \
> Coluna 4: ALT
```
%%bash
cut -f1-4 /content/lmabrasil-hg38/vep_output/liftOver_WP048_hg19ToHg38.vep.filter.tsv | sed -e "s/CHROM/CHR/g"  > df_WP048-cgi.txt

#Listar as 10 primeiras linhas (se tiver 10)
head df_WP048-cgi.txt
```
#### Ouput gerado
```
CHR	POS	REF	ALT
chr1	114716123	C	T
chr9	5073770	G	T
```
___
#### 3. Crie uma conta no CGI para gerar o seu TOKEN
> (https://www.cancergenomeinterpreter.org/rest_api)
___
#### 4. Enviar JOB para o CGI API
> Não esqueça de alterar o seu e-mail e seu TOKEN
```
import requests
headers = {'Authorization': 'mailysmb@gmail.com {SEU_TOKEN}'}
payload = {'cancer_type': 'HEMATO', 'title': 'Somatic MF WP048', 'reference': 'hg38'}
r = requests.post('https://www.cancergenomeinterpreter.org/api/v1',
                headers=headers,
                files={
                        'mutations': open('/content/df_WP048-cgi.txt', 'rb')
                        },
                data=payload)
r.json()
```
#### Output gerado
```
 '9e078c95efb397138091'
```
___
#### Verificando o status do JobID
> Status possíveis são: Running, Error ou Done.\
> Utilise o código de letras e número gerado anteriomente no JOB
```
import requests
job_id ="9e078c95efb397138091"

headers = {'Authorization': 'mailysmb@gmail.com {SEU_TOKEN}'}
r = requests.get('https://www.cancergenomeinterpreter.org/api/v1/%s' % job_id, headers=headers)
r.json()
```
#### Output gerado
```
{'status': 'Done',
 'metadata': {'id': '76f95072cb1a8ce6c53e',
  'user': 'mailysmb@gmail.com',
  'title': 'Somatic MF WP048',
  'cancertype': 'HEMATO',
  'reference': 'hg38',
  'dataset': 'input.tsv',
  'date': '2025-12-13 13:48:43'}}
```
___
#### 5. Verificar o Log Completo do JobID
>  Verifica o status em cada etapa do CGI.
```
import requests
job_id ="9e078c95efb397138091"

headers = {'Authorization': 'mailysmb@gmail.com {SEU_TOKEN}'}
payload={'action':'logs'}
r = requests.get('https://www.cancergenomeinterpreter.org/api/v1/%s' % job_id, headers=headers, params=payload)
r.json()
```
#### Output gerado
```
{'status': 'Done',
 'logs': ['# cgi analyze input.tsv -c HEMATO -g hg38',
  '2025-12-13 14:48:46,880 INFO     Parsing input01.tsv\n',
  '2025-12-13 14:48:50,417 INFO     Running VEP\n',
  '2025-12-13 14:48:51,471 INFO     Check cancer genes and consensus roles\n',
  '2025-12-13 14:48:51,549 INFO     Annotate BoostDM mutations\n',
  '2025-12-13 14:48:51,596 INFO     Annotate OncodriveMUT mutations\n',
  '2025-12-13 14:48:53,798 INFO     Annotate validated oncogenic mutations\n',
  '2025-12-13 14:48:53,941 INFO     Check oncogenic classification\n',
  '2025-12-13 14:48:54,000 INFO     Matching biomarkers\n',
  '2025-12-13 14:48:54,090 INFO     Prescription finished\n',
  '2025-12-13 14:48:54,102 INFO     Aggregate metrics\n',
  '2025-12-13 14:48:57,284 INFO     Compress output files\n',
  '2025-12-13 14:48:57,316 INFO     Analysis done\n']}
```
___
#### 6. Dar a definição dos 4 arquivo abaixo com base no site do CGI

alterations.tsv: Arquivo gerado de análise de alterações que contém as anotações de todas as variantes
biomarkers.tsv: Arquivo gerado que contém os biomarcadores putativos de resposta ao medicamento encontrados no tumor, organizados de acordo com diferentes níveis de relevância clínica
input01.tsv: Arquivo de entrada padronizado do (CGI)para conferência de integridade, permitindo identificar variantes ignoradas ou inconsistências de interpretação."
summary.txt: Arquivo de texto com o sumário estatístico detalhado para cada amostra processada na análise.
___
#### 7. Criar o diretorio com o ID da amostra dentro de results
```
%%bash
mkdir -p results/WP048
```
___
#### 8. Download do arquivo .zip
```
import requests
job_id ="76f95072cb1a8ce6c53e"

headers = {'Authorization': 'mailysmb@gmail.com {SEU_TOKEN}'}
payload={'action':'download'}
r = requests.get('https://www.cancergenomeinterpreter.org/api/v1/%s' % job_id, headers=headers, params=payload)
with open('/content/results/WP048/WP048-cgi.zip', 'wb') as fd:
    fd.write(r._content)
```
___
#### 9. Abra o arquivo .zip
```
!unzip /content/results/WP048/WP048-cgi.zip -d /content/results/WP048/

#### Output gerado
```
Archive:  /content/results/WP048/WP048-cgi.zip
  inflating: /content/results/WP048/alterations.tsv  
  inflating: /content/results/WP048/biomarkers.tsv  
  inflating: /content/results/WP048/input01.tsv  
  inflating: /content/results/WP048/summary.txt  
```
___
#### 10. Instalar lib pandas
```
!pip install pandas
```
#### Output gerado
```
Requirement already satisfied: pandas in /usr/local/lib/python3.12/dist-packages (2.2.2)
Requirement already satisfied: numpy>=1.26.0 in /usr/local/lib/python3.12/dist-packages (from pandas) (2.0.2)
Requirement already satisfied: python-dateutil>=2.8.2 in /usr/local/lib/python3.12/dist-packages (from pandas) (2.9.0.post0)
Requirement already satisfied: pytz>=2020.1 in /usr/local/lib/python3.12/dist-packages (from pandas) (2025.2)
Requirement already satisfied: tzdata>=2022.7 in /usr/local/lib/python3.12/dist-packages (from pandas) (2025.3)
Requirement already satisfied: six>=1.5 in /usr/local/lib/python3.12/dist-packages (from python-dateutil>=2.8.2->pandas) (1.17.0)
```
___
#### 11. Visulizar a tabela alteretions.tsv
```
import pandas as pd
pd.read_csv('/content/results/WP048/alterations.tsv',sep='\t',index_col=False, engine= 'python')
```
#### Output gerado
[{"index":0,"Input ID":"input01_1","CHROMOSOME":1,"POSITION":114716123,"REF":"C","ALT":"T","CHR":"chr1","POS":114716123,"ALT_TYPE":"snp","STRAND":"+","CGI-Sample ID":"input01","CGI-Gene":"NRAS","CGI-Protein Change":"G13D","CGI-Oncogenic Summary":"oncogenic (predicted and annotated)","CGI-Oncogenic Prediction":"driver (boostDM: non-tissue-specific model)","CGI-External oncogenic annotation":"cgi,oncokb,clinvar:13901","CGI-Mutation":"chr1:114716123 C>T","CGI-Consequence":"missense_variant","CGI-Transcript":"ENST00000369535","CGI-STRAND":"+","CGI-Type":"SNV"},{"index":1,"Input ID":"input01_2","CHROMOSOME":9,"POSITION":5073770,"REF":"G","ALT":"T","CHR":"chr9","POS":5073770,"ALT_TYPE":"snp","STRAND":"+","CGI-Sample ID":"input01","CGI-Gene":"JAK2","CGI-Protein Change":"V617F","CGI-Oncogenic Summary":"oncogenic (annotated)","CGI-Oncogenic Prediction":"passenger (oncodriveMUT)","CGI-External oncogenic annotation":"cgi,oncokb,clinvar:14662","CGI-Mutation":"chr9:5073770 G>T","CGI-Consequence":"missense_variant","CGI-Transcript":"ENST00000381652","CGI-STRAND":"+","CGI-Type":"SNV"}]
___

{content: |index|Input ID  |CHROMOSOME|POSITION |REF|ALT|CHR |POS      |ALT\_TYPE|STRAND|CGI-Sample ID|CGI-Gene|CGI-Protein Change|CGI-Oncogenic Summary                |CGI-Oncogenic Prediction                          |CGI-External oncogenic annotation|CGI-Mutation        |CGI-Consequence  |CGI-Transcript |CGI-STRAND|CGI-Type| \
 |-----|----------|----------|---------|---|---|----|---------|---------|------|-------------|--------|------------------|-------------------------------------------|---------------------------------------------|---------------------------------|------------------------------|-----------------|---------------|----------|--------| \
 |0    |input01\_1|1         |114716123|C  |T  |chr1|114716123|snp      |+     |input01      |NRAS    |G13D              |oncogenic \(predicted and annotated\)|driver \(boostDM: non-tissue-specific model\)|cgi,oncokb,clinvar:13901         |chr1:114716123 C\>T |missense\_variant|ENST00000369535|+         |SNV     | \
 |1    |input01\_2|9         |5073770|G    |T  |chr9|5073770  |snp      |+     |input01      |JAK2    |V617F             |oncogenic \(annotated\)              |passenger \(oncodriveMUT\)                        |cgi,oncokb,clinvar:14662         |chr9:5073770 G\>T   |missense\_variant|ENST00000381652|+         |SNV     |}
___

