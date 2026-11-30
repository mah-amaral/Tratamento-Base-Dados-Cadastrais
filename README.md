# Tratamento de base de dados cadastrais

Notebook com as funções em pandas e expressões regulares que usei para limpar uma base de clientes de grande volume: nomes, telefones, datas de aniversário e registros duplicados.

## Contexto

A base reunia cadastros de clientes vindos de várias fontes, sem padrão. Havia nomes com números e símbolos, telefones em formatos diferentes, datas de aniversário misturadas com outras anotações e a mesma pessoa cadastrada várias vezes. O objetivo era entregar uma base limpa para uso em BI.

## O que o notebook faz

- **Leitura:** exemplos de leitura em CSV, Excel e Parquet.
- **Seleção de colunas:** renomeia os campos para um padrão (`nome_cliente`, `telefone_cliente`, `email_cliente`, `data_nascimento_cliente`), remove colunas que não seriam usadas e descarta linhas sem nome ou sem telefone.
- **Nomes:** remove números e caracteres especiais, junta espaços, separa o primeiro nome e aplica iniciais maiúsculas, mantendo preposições ("da", "de", "dos") em minúsculas.
- **Telefones:** mantém só os dígitos, acrescenta o +55, formata como `+55 (DDD) 9XXXX-XXXX` e confere o DDD contra a lista de DDDs válidos da Anatel.
- **Datas:** extrai datas de aniversário de um campo de anotações com uma expressão regular (formatos `dd/mm/aa`, `dd.mm.aaaa`, `dd/mm` e "dd de mês") e padroniza o formato.
- **Duplicados:** três abordagens, de nome mais telefone e e-mail até uma regra que agrupa por prefixo do nome e mantém o registro mais completo.
- **Exportação:** grava a base tratada em CSV com codificação compatível com o Excel.

## Tecnologias

Python, pandas e expressões regulares (`re`).

## Como executar

A base original tem dados pessoais de clientes e não está no repositório. O notebook funciona como referência de funções: para usar, troque o caminho em `pd.read_csv("caminho_arquivo/nome_arquivo.csv")` por uma base sua, com as colunas descritas acima, e execute as células que fizerem sentido para ela.

## Limitações

- O notebook não é um pipeline de ponta a ponta: algumas células são alternativas entre si (por exemplo, as três formas de remover duplicados) e não devem ser executadas todas em sequência.
- Sem a base original, não há saídas nem exemplos de antes e depois. O próximo passo é gerar uma base fictícia de clientes e mostrar o resultado de cada etapa.
