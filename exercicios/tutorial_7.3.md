# 7.3 · Sete dias de notificações na openFDA

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/openfda.py). Você pode usar IA para entender a tarefa e completar o modelo. Preserve os imports, os parâmetros e o encadeamento. O autograder lê a estrutura do Python e produz a versão executável. Não instale operadores nem guarde chaves no arquivo.

Ajuste o parâmetro `dias` da função `extrair` para sete. Aplique `contar_por_dia(dados)` à coleta e passe a série obtida para `validar`. Depois de validar, chame `publicar` passando as linhas validadas. A openFDA fornece as contagens diárias de notificações de eventos adversos de medicamentos por `receivedate` de 06 a 12/01/2025. A tabela traz `dia` e `quantidade`. Confira sete datas distintas no BigQuery, no conjunto `aula07`, na tabela indicada no comprovante individual. Para a matrícula fictícia Aluno Teste, o identificador SQL é `exercicio-7_3_ALUNO_TESTE` e o nome de exibição é `exercicio-7.3_ALUNO_TESTE`.

Na lista do Airflow, a turma verá o nome de matrícula no título da DAG. Para Aluno Teste, o título é `exercicio-7.3_ALUNO_TESTE`. O arquivo público no GitHub e os links de execução usam um identificador técnico. Se você cadastrou mais de um e-mail, entre com o Gmail da aula.

No Data Studio, selecione a conta Gmail da aula e escolha **BigQuery → Consulta personalizada**. Use o projeto `idp-airflow-lab-2026` para faturamento. Substitua a tabela de exemplo pelo identificador do seu comprovante.

```sql
SELECT dia, quantidade
FROM `idp-airflow-lab-2026.aula07.exercicio-7_3_ALUNO_TESTE`
ORDER BY dia
```

Monte uma série temporal com `dia` como dimensão e `quantidade` como métrica. Mantenha o relatório privado.

Você pode usar variáveis intermediárias ou encadear as funções. O módulo [aula07.py](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/aula07.py) permite visualizar as dependências localmente com Airflow 3. Para enviar, basta o arquivo da atividade.

No Terminal, abra a pasta onde salvou o arquivo.

```powershell
autograde login
autograde validar 7.3
autograde status 7.3
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

São 20 execuções por aluno nesta atividade. Cada execução admite até sete chamadas externas, incluindo tentativas. Para reservar uma execução adicional use `--agendar 2026-12-19T15:00:00-03:00` com um horário futuro da janela. Cada reserva consome uma execução.
