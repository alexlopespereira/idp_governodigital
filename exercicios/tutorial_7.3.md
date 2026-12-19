# 7.3 · Sete dias de notificações na openFDA

Baixe [openfda.py](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/openfda.py). Implemente as três tarefas de uma DAG que conte as notificações diárias da openFDA de 6 a 12 de janeiro de 2025 e grave o resultado no BigQuery. Envie apenas `openfda.py`.

## Identificação da entrega

Use o modelo com `MEU-NOME` se pedir ajuda à IA. Depois, no seu computador, substitua **as duas ocorrências** pelo seu nome, por exemplo `ANA-SA`. Para Ana Sá, o resultado deve ficar assim.

```python
TABELA_DESTINO = "exercicio-7.3-ANA-SA"

@dag(dag_id="exercicio-7.3-ANA-SA", schedule=None, catchup=False)
```

Mantenha o prefixo `exercicio-7.3-` e use o mesmo nome na DAG e em `TABELA_DESTINO`. Você pode omitir sobrenomes e usar iniciais na ordem da matrícula, mantendo pelo menos um nome por extenso. Para Ana Sá, valem `ANA-SA`, `Ana_Sá` e `Ana`. O autograder aceita acentos, maiúsculas, minúsculas e espaços entre as palavras. A publicação e a tabela usam o nome completo do cadastro autenticado.

No BigQuery, use a tabela que aparece no feedback do autograder, por exemplo `exercicio-7_3_ANA_SA`.

### Prompt para copiar e colar na IA

Anexe o modelo inicial à conversa ou cole seu conteúdo junto com o texto abaixo.

````text
Estou realizando uma atividade acadêmica de engenharia de dados
utilizando Apache Airflow 3, Google Cloud Composer e Google BigQuery.

Preciso que você me ajude a desenvolver uma DAG em Python compatível
com a infraestrutura disponibilizada pelo professor.

REQUISITOS DE AUTENTICAÇÃO E INFRAESTRUTURA

- O Airflow está hospedado no Google Cloud Composer.
- A autenticação no BigQuery já está configurada na infraestrutura,
  utilizando a conta de serviço do ambiente de execução.
- Preserve o import no topo do arquivo e crie o cliente dentro de publicar
  usando o código abaixo.

```python
from google.cloud import bigquery

client = bigquery.Client(
    project="idp-airflow-lab-2026",
    location="us-central1"
)
```

- O nome da DAG e o nome da tabela devem seguir exercicio-7.x-MEU-NOME.
  Nesta atividade use "exercicio-7.3-MEU-NOME" em dag_id e TABELA_DESTINO.
  Vou substituir MEU-NOME pelo meu nome ou uma forma abreviada.
- Os imports estão fixos e já preenchidos no topo do arquivo.
  O autograder descarta todos os imports enviados e usa apenas os do
  laboratório. Preserve os originais e não acrescente outros.
- Não implemente nenhum mecanismo de autenticação no código.

Não utilize arquivos JSON de credenciais, chaves de contas de serviço,
tokens, senhas, variáveis de ambiente de autenticação, OAuth, gcloud,
comandos de login, google.auth, BigQueryHook, BigQueryOperator ou
conexões do Airflow. Não defina outro projeto, dataset ou ID físico
de tabela. O uso de google.cloud.bigquery é permitido.

REQUISITOS DE IMPLEMENTAÇÃO

- Utilize o arquivo Python inicial fornecido pelo professor.
- Use a sintaxe do Airflow 3 com airflow.sdk. Preserve @dag, @task,
  schedule=None, catchup=False e as três assinaturas do arquivo.
- O nome da coluna da tabela do OpenFDA que guarda a quantidade de eventos deve ser quantidade
- Na função publicar(linhas), crie o client acima e uma configuração com
  bigquery.LoadJobConfig(write_disposition="WRITE_TRUNCATE").
  Escreva as linhas com client.load_table_from_json usando TABELA_DESTINO
  como segundo argumento e job_config para passar a configuração.
  Aguarde a conclusão com job.result(). Não crie tabelas nem execute SQL.
- Utilize XCOM para comunicar dados entre a função de Extract, Transform e Lead 

Gere o arquivo Python completo, respeitando rigorosamente essas restrições.

Meu nome é XXXX_MEU_NOME_XXX, e minha tarefa para esta DAG é: <MINHA TAREFA>

````

## Como a correção funciona

O autograder testa a transformação com exemplos antes da publicação. Na execução, confere se a carga substituiu o conteúdo da sua tabela com sete datas distintas e se cada `quantidade` corresponde à resposta da API. Uma entrega recusada antes da execução não consome cota. A nota depende da execução bem-sucedida e da verificação dos dados.

## Como enviar a DAG

No Terminal, abra a pasta onde salvou o arquivo.

```powershell
autograde login
autograde validar 7.3
autograde status 7.3
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link do Airflow (para ver a execução) com sua conta Google. O código fica público mas o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. As falhas intermediárias não afetam a sua nota.

## Como conferir o resultado

**Primeiro acesso ao Airflow.** Abra o link do recibo em uma janela anônima e entre com o Gmail cadastrado na turma. Se aparecer `403` ou a lista vier vazia, aguarde cerca de um minuto e recarregue a página. Se o erro continuar, informe o horário e o protocolo ao professor. A consulta pelo terminal continua funcionando e você não precisa reenviar o arquivo.

Repita `autograde status 7.3` até a correção terminar. Consultar o status não consome uma execução. Use **Execução** e **Logs** para acompanhar a DAG no Airflow. Quando o resultado for `sucesso`, o comprovante também mostrará sua tabela e dois links pessoais.

1. Abra **BigQuery**, escolha o Gmail cadastrado na turma e confira as sete datas em **Prévia** (*Preview*).
2. Volte ao comprovante e abra **Data Studio** com o mesmo Gmail. A consulta da sua tabela já estará preenchida. Se aparecer **Review data access**, confira o projeto `idp-airflow-lab-2026` e sua tabela antes de clicar em **Acknowledge**.
3. Selecione o gráfico de série temporal ou adicione um. Defina `dia` como dimensão, em ordem crescente, e `quantidade` como métrica com agregação **Soma**. Remova `Record Count` se aparecer. Confira os sete dias e mantenha o relatório privado.

Se aparecer `Data source was not created` ou `bigquery.jobs.create`, copie o link completo do comprovante para uma janela privativa e entre só com o Gmail da turma. Se o erro persistir, avise o professor com o número do protocolo. Guarde os links pessoais para você.

### Alternativa manual

No Data Studio, escolha **BigQuery → Consulta personalizada** e use `idp-airflow-lab-2026` como projeto de faturamento. Substitua o identificador completo entre crases pelo valor de **Tabela** no seu comprovante.

```sql
SELECT dia, quantidade
FROM `idp-airflow-lab-2026.aula07.exercicio-7_3_ALUNO_TESTE`
ORDER BY dia
```

## Limites e agendamento

São 20 execuções por aluno nesta atividade. Cada execução admite até sete chamadas externas, incluindo tentativas. Para reservar uma execução adicional use `--agendar 2026-12-19T15:00:00-03:00` com um horário futuro da janela. Cada reserva consome uma execução.
