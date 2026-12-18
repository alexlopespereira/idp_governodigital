# 7.2 · Bitcoin em sete dias

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/bitcoin.py). Você pode usar IA para entender a tarefa e completar o modelo. Preserve os imports, os parâmetros e o encadeamento. O autograder lê a estrutura do Python e produz a versão executável. Não instale operadores nem guarde chaves no arquivo.

Ajuste o parâmetro `dias` da função `extrair` para sete. Aplique `ultimo_preco_diario(dados)` à coleta e passe a série obtida para `validar`. Depois de validar, chame `publicar` passando as linhas validadas. A CoinGecko fornece a última cotação BTC/USD disponível por dia nos sete dias completos anteriores ao início da execução em UTC. A tabela traz `dia` e `preco_usd`. Confira sete datas distintas no BigQuery, no conjunto `aula07`, na tabela indicada no comprovante individual. Para a matrícula fictícia Aluno Teste, o identificador SQL é `exercicio-7_2_ALUNO_TESTE` e o nome de exibição é `exercicio-7.2_ALUNO_TESTE`.

Na lista do Airflow, a turma verá o nome de matrícula no título da DAG. Para Aluno Teste, o título é `exercicio-7.2_ALUNO_TESTE`. O arquivo público no GitHub e os links de execução usam um identificador técnico. Se você cadastrou mais de um e-mail, entre com o Gmail da aula.

Você pode usar variáveis intermediárias ou encadear as funções. O módulo [aula07.py](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/aula07.py) permite visualizar as dependências localmente com Airflow 3. Para enviar, basta o arquivo da atividade. A [referência de ETL](https://github.com/alexlopespereira/astro-dags-template/blob/main/dags/bitcoin_etl_coingecko.py) ilustra a coleta em lote e a seleção da última observação em UTC. Aqui o laboratório cuida da conexão e da carga em BigQuery. Não copie o agendamento mensal, o acesso ao Postgres nem chamadas HTTP diretas.

## Como enviar a DAG

No Terminal, abra a pasta onde salvou o arquivo.

```powershell
autograde login
autograde validar 7.2
autograde status 7.2
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

## Como conferir o resultado

Repita `autograde status 7.2` até a correção terminar. Consultar o status não consome uma execução. Use **Execução** e **Logs** para acompanhar a DAG no Airflow. Quando o resultado for `sucesso`, o comprovante também mostrará sua tabela e dois links pessoais.

1. Abra **BigQuery**, escolha o Gmail cadastrado na turma e confira as sete datas em **Prévia** (*Preview*).
2. Volte ao comprovante e abra **Data Studio** com o mesmo Gmail. A consulta da sua tabela já estará preenchida. Se aparecer **Review data access**, confira o projeto `idp-airflow-lab-2026` e sua tabela antes de clicar em **Acknowledge**.
3. Selecione o gráfico de série temporal ou adicione um. Defina `dia` como dimensão, em ordem crescente, e `preco_usd` como métrica com agregação **Média**. Remova `Record Count` se aparecer. Confira os sete dias e mantenha o relatório privado.

Se aparecer `Data source was not created` ou `bigquery.jobs.create`, copie o link completo do comprovante para uma janela privativa e entre só com o Gmail da turma. Se o erro persistir, avise o professor com o número do protocolo. Guarde os links pessoais para você.

### Alternativa manual

No Data Studio, escolha **BigQuery → Consulta personalizada** e use `idp-airflow-lab-2026` como projeto de faturamento. Substitua o identificador completo entre crases pelo valor de **Tabela** no seu comprovante.

```sql
SELECT dia, preco_usd
FROM `idp-airflow-lab-2026.aula07.exercicio-7_2_ALUNO_TESTE`
ORDER BY dia
```

## Limites e agendamento

São 20 execuções por aluno nesta atividade. Cada execução admite até sete chamadas externas, incluindo tentativas. Para reservar uma execução adicional use `--agendar 2026-12-19T15:00:00-03:00` com um horário futuro da janela. Cada reserva consome uma execução.
