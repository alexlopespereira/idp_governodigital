# 7.1 · Minha primeira DAG

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/minha_primeira_dag.py). Você pode usar IA para entender a tarefa e completar o modelo. Preserve os imports, os parâmetros e o encadeamento. O autograder lê a estrutura do Python e produz a versão executável. Não instale operadores nem guarde chaves no arquivo.

No `dag_id`, troque apenas `MEU-NOME` pelo nome completo da matrícula em maiúsculas, sem acentos e com hifens entre as palavras. Para Ana Sá, use `exercicio-7.1-ANA-SA`. Se usar IA, faça essa substituição no seu computador depois de receber a resposta.

Na função `apresentar`, substitua `pass` por um `print` com uma f-string. Use o parâmetro `nome` para produzir exatamente `Olá! Meu nome é Carlos.` quando o nome for Carlos. Informe seu apelido no CLI, nunca no arquivo. Os colegas verão a mensagem. No Airflow abra a execução, escolha **apresentar → Logs** e localize a frase.

Na lista do Airflow, a turma verá o nome de matrícula no título da DAG. Para Aluno Teste, o título é `exercicio-7.1-ALUNO-TESTE`. O arquivo público no GitHub e os links de execução usam um identificador técnico. Se você cadastrou mais de um e-mail, entre com o Gmail da aula.

### Prompt para copiar e colar na IA

```text
Estou realizando uma atividade acadêmica de engenharia de dados utilizando
Apache Airflow 3 e Google Cloud Composer. Use o arquivo inicial fornecido
pelo professor. Preserve os imports de airflow.sdk, o dag_id de exemplo,
a configuração da DAG, o parâmetro nome e a chamada da tarefa.
Minha tarefa para esta DAG é completar apresentar(nome) com um print
usando uma f-string para que o log mostre exatamente "Olá! Meu nome é Carlos."
quando nome for Carlos. Use o valor recebido para qualquer nome.
Gere o arquivo Python completo. A tarefa não usa BigQuery nem APIs.
```

No Terminal, abra a pasta onde salvou o arquivo.

```powershell
autograde login
autograde validar 7.1
autograde status 7.1
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

São 20 execuções por aluno nesta atividade.
