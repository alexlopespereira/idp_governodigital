# 7.1 · Minha primeira DAG

Baixe o [arquivo inicial](https://github.com/alexlopespereira/airflow-lab-idp/blob/main/exemplos/minha_primeira_dag.py). Você pode usar IA para entender a tarefa e completar o modelo. Preserve os imports, os parâmetros e o encadeamento. O autograder lê a estrutura do Python e produz a versão executável. Não instale operadores nem guarde chaves no arquivo.

Na função `apresentar`, substitua `pass` por um `print` com uma f-string. Use o parâmetro `nome` para produzir exatamente `Olá! Meu nome é Carlos.` quando o nome for Carlos. Informe seu apelido no CLI, nunca no arquivo. Os colegas verão a mensagem. No Airflow abra a execução, escolha **apresentar → Logs** e localize a frase.

Na lista do Airflow, a turma verá o nome de matrícula no título da DAG. Para Aluno Teste, o título é `exercicio-7.1_ALUNO_TESTE`. O arquivo público no GitHub e os links de execução usam um identificador técnico. Se você cadastrou mais de um e-mail, entre com o Gmail da aula.

No Terminal, abra a pasta onde salvou o arquivo.

```powershell
autograde login
autograde validar 7.1
autograde status 7.1
autograde notas
```

Confirme a prévia para publicar e aguarde o recibo. Confira o código pelo link do GitHub e abra o link da execução com sua conta Google. A publicação é pública e o Airflow é de leitura para a turma. Se ocorrer falha, leia o log, ajuste o arquivo e envie novamente. Uma falha não substitui a melhor nota.

São 20 execuções por aluno nesta atividade.
