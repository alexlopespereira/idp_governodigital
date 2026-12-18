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

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/minha_primeira_dag.py) e preserve os imports e a variável `NOME_DAG`.

### Como definir o `dag_id`

Use **`dag_id=NOME_DAG`**, sem aspas em torno da variável. 

```python
from airflow.sdk import dag, task

NOME_DAG = "exercicio-7.1-MEU-NOME"

@dag(dag_id=NOME_DAG)
def minha_primeira_dag():
    ...
```

1. Na linha que começa com `NOME_DAG =`, troque apenas `MEU-NOME` pelo nome completo da matrícula, em maiúsculas, sem acentos e com hifens entre as palavras. Para Ana Sá, a linha fica `NOME_DAG = "exercicio-7.1-ANA-SA"`. Se usar IA, faça essa troca no seu computador depois de receber a resposta.
2. Mantenha `dag_id=NOME_DAG` no decorador `@dag`. Assim, o Airflow usa o valor que você definiu no início do arquivo.
3. Configure o restante dos parâmetros da DAG que julgar necessários.
4. Substitua `...` pela definição e pela chamada da tarefa `apresentar()`. No final do arquivo, fora da função, chame `minha_primeira_dag()` uma vez.

### O que imprimir no log

Crie uma única tarefa, `apresentar()`, sem parâmetros. Nela, escreva `print("Olá! Meu nome é Alex.")`. Substitua `Alex` por um primeiro nome ou apelido de 1 a 30 letras, sem espaços. Preserve a pontuação. Escolha um apelido que possa compartilhar com a turma.

### Como conferir o resultado

No Airflow, abra a DAG com o nome da sua matrícula, selecione a execução e vá até **apresentar → Logs**. Procure a frase completa com seu apelido. Se cadastrou mais de um e-mail, entre com o Gmail da aula. O autograder publica seu nome completo de matrícula no nome do arquivo no GitHub. Para Ana Sá, o arquivo fica em `dags/exercicio-7.1_ANA_SA.py`. Mantenha o nome original do arquivo no seu computador. O código público usa a palavra `Aluno` na mensagem. O autograder coloca seu apelido na cópia privada enviada ao Composer.

### Prompt para copiar e colar na IA

```text
Estou realizando uma atividade acadêmica de engenharia de dados utilizando
Apache Airflow 3 e Google Cloud Composer. Use o arquivo inicial do professor.
Preserve os imports de airflow.sdk e a linha NOME_DAG = "exercicio-7.1-MEU-NOME".
Na função minha_primeira_dag(), use exatamente o decorador
@dag(dag_id=NOME_DAG, schedule=None, catchup=False).
Não coloque aspas em NOME_DAG no decorador nem copie o texto da variável
para o dag_id. Vou personalizar o valor de NOME_DAG após receber o código.
Dentro da função, defina uma única tarefa com @task,
chamada apresentar(), sem parâmetros. O corpo deve conter apenas
print("Olá! Meu nome é XXXX."). Chame apresentar() uma vez dentro da DAG
e minha_primeira_dag() uma vez no final do arquivo.
A execução deve funcionar com a configuração vazia. Dispense templates,
BigQuery e APIs. Gere o arquivo Python completo.
```

Mude XXXX para o seu nome.

Abra o terminal na pasta do arquivo. Use em `--nome` o mesmo apelido do `print`. No autograde 0.10.0, essa opção evita que o terminal pergunte o apelido.

```powershell
autograde login
autograde validar 7.1 --nome Alex
autograde status 7.1
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

São 20 execuções por aluno nesta atividade.
