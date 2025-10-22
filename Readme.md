# Projeto 3 (Sprint 4, 5 e 6) 

Avaliação das quarta, quinta e sexta sprints do Scholarship Compass UOL para formação em Inteligência Artificial para AWS.

## Projeto: Análise de Dados de ELA 

Este projeto de três sprints tem como objetivo principal desenvolver um pipeline de dados completo para pré-processar e analisar o conjunto de dados da ELA (ALS), utilizando uma arquitetura baseada em AWS. O foco é na preparação e análise exploratória de dados para identificar tendências e padrões. 

A arquitetura geral do projeto será a seguinte: 

  - Armazenamento: AWS S3
  - Catálogo de Dados: AWS Glue Data Catalog 
  - Consulta: AWS Athena
  - Análise e ETL: AWS Glue com PySpark (Python)
  - Visualização: AWS QuickSight

Arquivos disponíveis: [CSV](./assets/trilha_ela_dataset.csv) | [Dicionário](./assets/DicionarioDados_ELA.xlsx)

## Especificações

1. Fazer o upload do arquivo CSV do dataset `trilha_ela_dataset.csv` para um bucket do Amazon S3. Deve utilizar um código local, com Python, a biblioteca boto3 e boas práticas relacionadas às credenciais. O bucket deve ser nomeado de forma clara e seguir as melhores práticas.

    - É importante manter a organização do bucket . Criar uma camada para construção do datalake, utilizando *Raw*.

2. Configurar e executar um AWS Glue Crawler sobre o bucket S3 que contém o CSV. Este crawler deve inferir o esquema dos dados e criar uma tabela no AWS Glue Data Catalog. 

3. Usar o AWS Athena para executar uma consulta SQL básica para verificar se os dados estão acessíveis e o esquema foi criado corretamente. 

4. Criar um script Python (PySpark) que será executado como um AWS Glue Job. Este script deve: 

   - Ler o arquivo CSV do S3.
   - Tratar o dataset, limpeza, padronizar.
   - Salvar o dataset limpo em uma nova pasta no S3 (no mesmo bucket do projeto), no formato Parquet, em uma nova camada, *Trusted*.

5. Análise Exploratória de Dados (EDA): Usar o dataset Parquet limpo para realizar análises. Contendo:

    - Distribuição de idade de início da doença.
    - Distribuição da pontuação ALSFRS-R ao longo do tempo para um grupo de pacientes.
    - Gráficos que mostrem a frequência de diferentes locais de início da doença.
    - Análise de sobrevivência para mostrar a taxa de sobrevivência ao longo do tempo, que pode ser segmentada por fatores . 
 
Arquitetura Básica

![](./assets/Biologia.png)

## O que será avaliado?

  - Uso de Python/Spark no projeto;
  - Projeto em produção na cloud AWS;
  - Uso do CloudWatch para gravar os logs dos resultados;
  - Seguir as atividades na ordem proposta;
  - Subir códigos no git ao longo do desenvolvimento;
  - Organização geral do código fonte:
    - Estrutura de pastas;
    - Estrutura da lógica de negócio;
    - Divisão de responsabilidades em arquivos/pastas distintos;
    - Otimização do código fonte (evitar duplicações de código);
  - Objetividade do README.md;
  - Modelo de organização do squad para o desenvolvimento do projeto.
  
## Entrega

  - **O trabalho será feito em squad;**
  - Criar uma branch no repositório com o formato squad-número (exemplo: squad-1);
  - Subir o trabalho na branch do squad com um README.md:
    - documentar detalhes sobre todo o processo, desde a criação do bucket S3 até a entrega do dashboard, incluindo insights retirados;
    - relatar dificuldades conhecidas;
  - 🔨 Disponibilizar o código fonte desenvolvido (observar estruturas de pastas);
  - O prazo e o repositório de entrega estão descritos no Learning.