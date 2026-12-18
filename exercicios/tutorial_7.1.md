# 7.1 · Minha primeira DAG

## Antes de começar

Use **autograde 0.10.0 ou superior** com **Python 3.9 ou superior**. No terminal em que você fará a entrega, confira a versão instalada.

```powershell
autograde --version
```

Se a versão for anterior a `0.10.0` ou o comando não for encontrado, instale a versão atual e confira o resultado.

```powershell
python -m pip install --upgrade "https://github.com/alexlopespereira/autograde-idp/archive/refs/heads/main.zip"
autograde --version
```

Se você usa `python3` no macOS ou Linux, substitua `python` por `python3`. Se já atualizou o autograde para outro exercício desta aula, basta conferir a versão.

## Atividade

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/minha_primeira_dag.py). O modelo contém os imports e a constante `NOME_DAG`. Crie uma DAG com uma única tarefa. Na versão para envio, copie o valor de `NOME_DAG` diretamente para o argumento `dag_id` do decorador `@dag` e remova a declaração da constante.

No `dag_id`, troque apenas `MEU-NOME` pelo nome completo da matrícula em maiúsculas, sem acentos e com hifens entre as palavras. Para Ana Sá, use `exercicio-7.1-ANA-SA`. Se usar IA, faça essa substituição no seu computador depois de receber a resposta.

Crie a tarefa `apresentar(nome)` e use `print` com uma f-string. Use o parâmetro `nome` para produzir exatamente `Olá! Meu nome é Carlos.` quando o nome for Carlos. Informe seu apelido no CLI, nunca no arquivo. Os colegas verão a mensagem. No Airflow abra a execução, escolha **apresentar → Logs** e localize a frase.

Na lista do Airflow, a turma verá o nome de matrícula no título da DAG. Para Aluno Teste, o título é `exercicio-7.1-ALUNO-TESTE`. O arquivo público no GitHub e os links de execução usam um identificador técnico. Se você cadastrou mais de um e-mail, entre com o Gmail da aula.

### Prompt para copiar e colar na IA

```text
Estou realizando uma atividade acadêmica de engenharia de dados utilizando
Apache Airflow 3 e Google Cloud Composer. Use o arquivo inicial fornecido
pelo professor. Preserve os imports de airflow.sdk e use o valor de
NOME_DAG diretamente em @dag(dag_id="exercicio-7.1-MEU-NOME",
schedule=None, catchup=False). Remova a declaração de NOME_DAG.
Dentro da DAG, defina uma única função com @task chamada apresentar(nome).
Chame apresentar("{{ dag_run.conf['nome'] }}") dentro da DAG e invoque
a função da DAG uma vez ao final do arquivo.
Minha tarefa para esta DAG é escrever um print em apresentar(nome)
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
