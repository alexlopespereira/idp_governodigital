# 7.1 · Minha primeira DAG

## Antes de começar

Use **autograde 0.10.1 ou superior** para ver a nota no próprio terminal após o envio. O mínimo para enviar é **0.10.0** com **Python 3.9 ou superior**. No terminal em que você fará a entrega, confira a versão instalada.

```powershell
autograde --version
```

Se a versão for anterior a `0.10.1` ou o comando não for encontrado, instale a versão atual e confira o resultado.

```powershell
python -m pip install --upgrade "https://github.com/alexlopespereira/autograde-idp/archive/refs/heads/main.zip"
autograde --version
```

Se você usa `python3` no macOS ou Linux, substitua `python` por `python3`. Se já atualizou o autograde para outro exercício desta aula, basta conferir a versão.

## Atividade

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/minha_primeira_dag.py) e preserve os imports e a variável `NOME_DAG`.

### Como definir o `dag_id`

Mantenha o prefixo `exercicio-7.1-`. Você pode usar só o primeiro nome, omitir sobrenomes ou abreviar parte do nome com iniciais. Mantenha a ordem da matrícula e pelo menos um nome por extenso. O autograder aceita acentos, maiúsculas, minúsculas, hífen (`-`), sublinhado (`_`) e espaço entre as palavras.

Veja alguns exemplos para **Ana Maria de Sá**.

| Resultado | Linha no arquivo Python |
| --- | --- |
| Aceito | `NOME_DAG = "exercicio-7.1-ANA-SA"` |
| Aceito | `NOME_DAG = "exercicio-7.1-Ana_Sá"` |
| Aceito | `NOME_DAG = "exercicio-7.1-ANA-M-SA"` |
| Aceito | `NOME_DAG = "exercicio-7.1-Ana"` |
| Rejeitado | `NOME_DAG = "exercicio-7.1-MEU-NOME"` |

O nome da DAG publicada e a nota continuam vinculados à matrícula da conta autenticada. No código, mantenha o sublinhado da variável `NOME_DAG`.

```python
from airflow.sdk import dag, task

NOME_DAG = "exercicio-7.1-MEU-NOME"

@dag(dag_id=NOME_DAG, schedule=None, catchup=False)
def minha_primeira_dag():
    ...
```

1. Troque `MEU-NOME` pelo seu nome, seguindo os exemplos acima. Se usar IA, faça essa troca no seu computador depois de receber a resposta.
2. Mantenha `dag_id=NOME_DAG` sem aspas. Assim, o Airflow usa o valor definido no início do arquivo.
3. Preserve `schedule=None` e `catchup=False`. O autograder exige os três argumentos do exemplo e rejeita parâmetros extras em `@dag`.
4. Substitua `...` pela definição e pela chamada da tarefa `apresentar()`. No final do arquivo, fora da função, chame `minha_primeira_dag()` uma vez.

### O que imprimir no log

Crie uma única tarefa, `apresentar()`, sem parâmetros. Nela, escreva `print("Olá! Meu nome é Alex.")`. Substitua `Alex` por um primeiro nome ou apelido de 1 a 30 letras, sem espaços. Preserve a pontuação. Escolha um apelido que possa compartilhar com a turma.

### Como conferir o resultado

**Primeiro acesso ao Airflow.** Abra o link do recibo em uma janela anônima e entre com o Gmail cadastrado na turma. Se aparecer `403` ou a lista vier vazia, aguarde cerca de um minuto e recarregue a página. Se o erro continuar, informe o horário e o protocolo ao professor. A consulta pelo terminal continua funcionando e você não precisa reenviar o arquivo.

No Airflow, abra a DAG com o nome da sua matrícula, selecione a execução e vá até **apresentar → Logs**. Procure a frase completa com seu apelido. Se cadastrou mais de um e-mail, entre com o Gmail da aula. O autograder publica seu nome completo de matrícula no nome do arquivo no GitHub. Para Ana Sá, o arquivo fica em `dags/exercicio-7.1_ANA_SA.py`. Mantenha o nome original do arquivo no seu computador. O código público usa a palavra `Aluno` na mensagem. O autograder coloca seu apelido na cópia privada enviada ao Composer.

### Prompt para copiar e colar na IA

```text
Estou realizando uma atividade acadêmica de engenharia de dados utilizando
Apache Airflow 3 e Google Cloud Composer. Use o arquivo inicial do professor.
Preserve os imports de airflow.sdk e a linha NOME_DAG = "exercicio-7.1-MEU-NOME".
Preserve o sublinhado da variável NOME_DAG. Ao personalizar MEU-NOME,
posso separar as palavras com hífen ou sublinhado e omitir sobrenomes.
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

Substitua `XXXX` por um primeiro nome ou apelido de até 30 letras. Se for composto, escreva sem espaços, como `AnaClara`.

Abra o terminal na pasta do arquivo. Use em `--nome` o mesmo apelido do `print`. Essa opção evita que o terminal pergunte o apelido.

```powershell
autograde login
autograde validar 7.1 --nome Alex
autograde status 7.1
autograde notas
```

**Digite `s` para confirmar a publicação.** A prévia sozinha não gera nota. A correção pode levar vários minutos enquanto o Airflow importa a DAG, executa a tarefa e o autograder confere a mensagem no log.

A partir da versão 0.10.1, o terminal acompanha o protocolo por até 10 minutos. Você pode interromper a consulta com `Ctrl+C`. A entrega continua. Se estiver na versão 0.10.0 ou sair antes da conclusão, use `autograde status 7.1` até aparecer o resultado. Consultar o status não gasta tentativas. Quando aparecer `sucesso`, confira a nota com `autograde notas`.

Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

São 20 execuções por aluno nesta atividade.
