# 7.2 · Bitcoin em sete dias

Baixe [bitcoin.py](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/bitcoin.py). Implemente as três tarefas de uma DAG que produza a série diária do Bitcoin em dólares nos últimos sete dias completos em UTC e grave o resultado no BigQuery. Envie apenas `bitcoin.py`. Para visualizar a DAG localmente, coloque também [aula07.py](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/aula07.py) ao lado do arquivo.

## Identificação da entrega

Se pedir ajuda à IA, mantenha `MEU-NOME` no modelo. Depois, no seu computador, substitua `MEU-NOME` **apenas em `TABELA_DESTINO`** pelo seu nome, por exemplo `ANA-SA`. Mantenha `dag_id=TABELA_DESTINO` sem aspas. Veja como fica o início da DAG de Ana Sá.

```python
TABELA_DESTINO = "exercicio-7.2-ANA-SA"

@dag(dag_id=TABELA_DESTINO, schedule=None, catchup=False)
def pipeline():
    ...
```

Mantenha o prefixo `exercicio-7.2-` e use o mesmo nome na DAG e em `TABELA_DESTINO`. Você pode omitir sobrenomes e usar iniciais na ordem da matrícula, mantendo pelo menos um nome por extenso. Para Ana Sá, valem `ANA-SA`, `Ana_Sá` e `Ana`. O autograder aceita acentos, maiúsculas, minúsculas e espaços entre as palavras. A publicação e a tabela usam o nome completo do cadastro autenticado.

Na consulta SQL, use a tabela que aparece no feedback do autograder, por exemplo `exercicio-7_2_ANA_SA`. Logue no BigQuery com o Gmail cadastrado na turma.

## Consulta ao CoinGecko

**Requisitos da API**

O [histórico de preços do CoinGecko](https://docs.coingecko.com/demo/reference/coins-id-market-chart) usa o identificador da moeda na URL e exige `vs_currency` e `days` na consulta. O parâmetro `precision` é opcional na API. Com oito dias e sem `interval`, a API retorna cotações horárias. Use a última cotação de cada um dos sete dias completos em UTC e descarte o dia em andamento.

**Regras do exercício 7.2**

Dentro de `extrair()`, faça um único GET para `https://api.coingecko.com/api/v3/coins/bitcoin/market_chart` com exatamente `vs_currency=usd`, `days=8` e `precision=6`. Se usar uma variável como `URL_API`, declare-a **dentro de `extrair()`**, junto com os parâmetros. A única variável global permitida é `TABELA_DESTINO`.

**Por que limitar a espera?**

Cada tarefa tem 60 segundos para terminar. Uma espera longa pode deixar a tarefa sem tempo para outra tentativa. Use `timeout=5` como argumento de `requests.get()`, fora de `params`. O autograder aceita **inteiros de 1 a 5 segundos** e aplica **5 segundos** se você omitir o argumento. Ele recusa `timeout=30` antes da publicação. O CoinGecko não exige esse prazo.

A [biblioteca Requests](https://requests.readthedocs.io/en/stable/user/advanced/#timeouts) aplica esse valor à conexão e aos períodos sem receber dados. A chamada inteira pode levar mais tempo. Fora do autograder, o Requests pode esperar indefinidamente se você omitir o argumento.

**O que fazer se aparecer HTTP 429?**

O [limite de chamadas do CoinGecko](https://docs.coingecko.com/docs/errors-and-rate-limits) foi atingido. Na aula, usamos acesso sem chave. Quem usa o mesmo IP de saída compartilha o limite, e até as respostas de erro entram na contagem. Aguarde e consulte `autograde status 7.2` antes de reenviar. Aumentar o `timeout` não libera novas chamadas.

## Como transformar as cotações

Em `transformar(dados)`, use `fim_utc()` como limite exclusivo e subtraia `timedelta(days=7)` para obter o início do período. O autograder aceita um conjunto limitado de operações Python. Para obter a última cotação de cada dia, siga estes passos.

1. Percorra os pares de instante e preço em `sorted(dados["prices"])`. Converta cada instante de milissegundos para segundos antes de obter a data em UTC.
2. Use `if inicio <= dia < fim:` e guarde o preço em um dicionário com a chave `dia.isoformat()`. Como os pares estão em ordem cronológica, a última cotação substitui as anteriores do mesmo dia.
3. Percorra os itens do dicionário em ordem de data e devolva uma lista de sete registros com `dia` e `preco_usd`.

Não use `continue`, `set()`, `raise`, `round()` e `float()` nessa tarefa. O validador rejeita essas operações. O laboratório já confere a série de sete dias e a precisão dos preços.

## Prompt para copiar e colar na IA

Preencha `<MINHA TAREFA>` na última linha. Envie o prompt e o arquivo inicial `bitcoin.py` à IA.

````text
Estou realizando uma atividade acadêmica de engenharia de dados
utilizando Apache Airflow 3, Google Cloud Composer e Google BigQuery.

Preciso que você me ajude a desenvolver uma DAG em Python compatível
com a infraestrutura disponibilizada pelo professor.

REQUISITOS DE AUTENTICAÇÃO E INFRAESTRUTURA

- O Airflow está hospedado no Google Cloud Composer.
- A autenticação no BigQuery já está configurada na infraestrutura,
  utilizando a conta de serviço do ambiente de execução.
- Preserve o import no topo do arquivo e crie o cliente dentro da função publicar
  usando o código abaixo.
```python
from google.cloud import bigquery

client = bigquery.Client(
    project="idp-airflow-lab-2026",
    location="us-central1"
)
```

- Mantenha TABELA_DESTINO = "exercicio-7.2-MEU-NOME" como única variável
  global. Vou substituir MEU-NOME pelo meu nome ou uma forma abreviada.
- O nome da coluna da cotação na tabela do BigQuery deve ser preco_usd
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
- Use Airflow 3 com airflow.sdk. Preserve o decorador do modelo
  @dag(dag_id=TABELA_DESTINO, schedule=None, catchup=False) e as três
  funções @task dentro de pipeline(). No fim do arquivo, chame pipeline()
  uma única vez, sem atribuir o resultado a uma variável.
- Dentro de extrair(), defina a URL e os parâmetros localmente. Faça um único
  requests.get para https://api.coingecko.com/api/v3/coins/bitcoin/market_chart
  com params={"vs_currency": "usd", "days": 8, "precision": 6} e timeout=5
  fora de params. Retorne o JSON da resposta. Não use chave, parâmetros extras
  nem laços de repetição para tentar a consulta novamente.
- Em transformar(dados), use fim_utc() e timedelta(days=7). Percorra
  sorted(dados["prices"]), converta os instantes de milissegundos para
  datas UTC e filtre com if inicio <= dia < fim. Use dia.isoformat() como
  chave de um dicionário e guarde o último preço de cada dia.
  Devolva sete registros em ordem de data, com dia e preco_usd.
  Não use continue, set(), raise, round() nem float().
- Em publicar(linhas), crie o client com o código acima e uma configuração com
  bigquery.LoadJobConfig(write_disposition="WRITE_TRUNCATE").
  Escreva as linhas com client.load_table_from_json usando TABELA_DESTINO
  como segundo argumento e job_config para passar a configuração.
  Aguarde a conclusão com job.result(). Não crie tabelas nem execute SQL.

Gere o arquivo Python completo, respeitando rigorosamente essas restrições.

Minha tarefa para esta DAG é <MINHA TAREFA>.
````

## Como a correção funciona

O autograder testa a transformação com exemplos antes da publicação. Na execução, confere se a carga substituiu o conteúdo da sua tabela com sete datas distintas e se cada `preco_usd` corresponde à resposta da API. Uma entrega recusada antes da execução não consome cota. A nota depende da execução bem-sucedida e da verificação dos dados.

## Como enviar a DAG

No Terminal, abra a pasta onde salvou o arquivo.

```powershell
autograde login
autograde validar 7.2
autograde status 7.2
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

### Se aparecer a mensagem “Use @dag(...) e chame a DAG uma vez”

Essa mensagem também pode indicar uma declaração extra no arquivo. Confira o `bitcoin.py` salvo na pasta em que executou o comando. Se usou o modelo do exercício, após os imports devem restar apenas três elementos no nível principal do arquivo.

1. A atribuição de `TABELA_DESTINO`. Mova `URL_API` e os parâmetros da consulta para dentro de `extrair()`.
2. A função `pipeline()` com `@dag(dag_id=TABELA_DESTINO, schedule=None, catchup=False)`. Mantenha as três tarefas e o encadeamento dentro dela.
3. Uma única chamada `pipeline()` no fim do arquivo, sem recuo e sem atribuição como `dag = pipeline()`.

Salve o arquivo e rode `autograde validar 7.2` de novo. Se salvou a correção com outro nome, indique o caminho, por exemplo `autograde validar 7.2 --arquivo ./bitcoin_corrigido.py`.

## Como conferir o resultado

**Primeiro acesso ao Airflow.** Abra o link do recibo em uma janela anônima e entre com o Gmail cadastrado na turma. Se aparecer `403` ou a lista vier vazia, aguarde cerca de um minuto e recarregue a página. Se o erro continuar, informe o horário e o protocolo ao professor. A consulta pelo terminal continua funcionando e você não precisa reenviar o arquivo.

Repita `autograde status 7.2` até a correção terminar. Consultar o status não consome uma execução. Use **Execução** e **Logs** para acompanhar a DAG no Airflow. Quando o resultado for `sucesso`, o comprovante também mostrará sua tabela e dois links pessoais.

1. Abra **BigQuery**, escolha o Gmail cadastrado na turma e confira as sete datas em **Prévia** (*Preview*).
2. Volte ao feedback do autograder e abra o link **Data Studio** com o mesmo Gmail. A consulta da sua tabela já estará preenchida. Se aparecer **Review data access**, confira o projeto `idp-airflow-lab-2026` e sua tabela antes de clicar em **Acknowledge**.
3. Selecione o gráfico de série temporal ou adicione um. Defina `dia` como dimensão, em ordem crescente, e `preco_usd` como métrica com agregação **Média**. Remova `Record Count` se aparecer. Confira os sete dias e mantenha o relatório privado.

Se aparecer `Data source was not created` ou `bigquery.jobs.create`, copie o link completo do comprovante para uma janela privativa e entre só com o Gmail da turma. Se o erro persistir, avise o professor com o número do protocolo. Guarde os links pessoais para você.

### Alternativa manual para criar o dashboard no Data Studio

No Data Studio, escolha **BigQuery → Consulta personalizada** e use `idp-airflow-lab-2026` como projeto de faturamento. Substitua o identificador completo entre crases pelo valor de **Tabela** no seu comprovante.

```sql
SELECT dia, preco_usd
FROM `idp-airflow-lab-2026.aula07.exercicio-7_2_ALUNO_TESTE`
ORDER BY dia
```

## Limites e agendamento

Você tem 20 execuções nesta atividade. O laboratório permite até sete chamadas externas por execução, contando as tentativas.

Para o CoinGecko, o laboratório reutiliza a resposta do dia em UTC quando disponível. Se precisar consultar a API, faz até três tentativas no total, com 12 segundos de espera entre elas em caso de falha transitória.

Para reservar uma execução adicional, use `--agendar 2026-12-19T15:00:00-03:00` com um horário futuro da janela. Cada reserva consome uma execução.
