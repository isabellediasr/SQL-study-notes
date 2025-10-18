## Anotações sobre SQL

Estudos baseados na ordem do [roadmap.sh](https://roadmap.sh/sql) de SQL

### Conceitos

**🧮 1. Estrutura do Banco de Dados Relacional**

| Elemento             | Descrição                                         |
| -------------------- | ------------------------------------------------- |
| **Tabela**           | Armazena dados em linhas e colunas.               |
| **Linha (Registro)** | Representa uma entrada (ex: um cliente).          |
| **Coluna (Campo)**   | Define o tipo e o nome do dado (ex: nome, idade). |
| **Esquema (Schema)** | Agrupa tabelas e objetos relacionados.            |

**🔑 2. Chaves (Keys)**

| Tipo                 | Função                           | Exemplo                   |
| -------------------- | -------------------------------- | ------------------------- |
| **Primary Key (PK)** | Identifica unicamente cada linha | `id_cliente`              |
| **Foreign Key (FK)** | Liga tabelas                     | `id_cliente` em `pedidos` |
| **Unique Key**       | Garante valores únicos           | `email`                   |
| **Composite Key**    | PK formada por múltiplas colunas | `(id_pedido, id_produto)` |

**🔗 3. Relacionamentos**

| Tipo                         | Explicação                                     | Exemplo                                    |
| ---------------------------- | ---------------------------------------------- | ------------------------------------------ |
| **1:1 (Um para Um)**         | Um registro se relaciona com um único registro | Pessoa ↔ CPF                               |
| **1:N (Um para Muitos)**     | Um registro se relaciona com vários            | Cliente → Pedidos                          |
| **N:N (Muitos para Muitos)** | Muitos registros se relacionam com muitos      | Alunos ↔ Cursos (com tabela intermediária) |

**🔒 4. Integridade dos Dados**

| Tipo            | Garante que...                           | Exemplo                        |
| --------------- | ---------------------------------------- | ------------------------------ |
| **Entidade**    | Cada registro é único                    | PK definida                    |
| **Referencial** | Relações entre tabelas são válidas       | FK correta                     |
| **Domínio**     | Valores estão dentro dos tipos esperados | `idade INT CHECK (idade >= 0)` |

**🧱 5. Normalização**

| Forma Normal | Objetivo                         | Exemplo                                   |
| ------------ | -------------------------------- | ----------------------------------------- |
| **1ª FN**    | Remover grupos repetidos         | Cada campo contém um valor atômico        |
| **2ª FN**    | Eliminar dependências parciais   | Cada coluna depende da PK                 |
| **3ª FN**    | Remover dependências transitivas | Nenhuma coluna depende de outra não-chave |

**🧮 6. Tipos de Comandos SQL**

| Categoria | Nome                         | Exemplos                               | Função                 |
| --------- | ---------------------------- | -------------------------------------- | ---------------------- |
| **DDL**   | Data Definition Language     | `CREATE`, `ALTER`, `DROP`              | Define a estrutura     |
| **DML**   | Data Manipulation Language   | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Manipula dados         |
| **DCL**   | Data Control Language        | `GRANT`, `REVOKE`                      | Permissões             |
| **TCL**   | Transaction Control Language | `COMMIT`, `ROLLBACK`                   | Controle de transações |

**🧩 7. Tipos de Dados (Resumo)**

| Categoria     | Exemplos              | Descrição                                     |
| ------------- | --------------------- | --------------------------------------------- |
| **Numéricos** | INT, DECIMAL, FLOAT   | Armazenam números.                            |
| **Texto**     | CHAR, VARCHAR, TEXT   | Armazenam caracteres.                         |
| **Data/Hora** | DATE, TIME, TIMESTAMP | Armazenam datas e horários.                   |
| **Booleanos** | BOOLEAN               | Verdadeiro/Falso.                             |
| **Binários**  | BLOB, VARBINARY       | Armazenam dados binários (imagens, arquivos). |
| **Especiais** | JSON, UUID, ENUM      | Tipos avançados.                              |

### Introdução

SQL, é uma sigla para Structured Query Language (Linguagem de Consulta Estruturada), é uma linguagem de programação usada para se comunicar com bancos de dados e gerenciá-los. O SQL é uma linguagem padrão para manipular dados armazenados em sistemas de gerenciamento de bancos de dados relacionais (SGBDR) ou para processamento de fluxo em um sistema de gerenciamento de fluxo de dados relacionais (SGBDR). Foi desenvolvido pela primeira vez na década de 1970 pela IBM.

O SQL consiste em vários componentes, cada um com sua finalidade específica na comunicação com bancos de dados:

* **Queries:** este é o componente que permite recuperar dados de um banco de dados. A instrução **`SELECT`** é a mais comumente usada para essa finalidade.
* **Data Definition Language (DDL):** permite criar, alterar ou excluir bancos de dados e seus objetos relacionados, como tabelas, visualizações, etc. Os comandos incluem **`CREATE`, `ALTER`, `DROP` e `TRUNCATE`**.
* **Data Manipulation Language (DML):** permite gerenciar dados dentro de objetos de banco de dados. Esses comandos incluem **`SELECT`, `INSERT`, UPDATE e DELETE**.
* **Data Control Language (DCL):** inclui comandos como **GRANT e REVOKE**, que lidam principalmente com direitos, permissões e outras tarefas de gerenciamento em nível de controle para o sistema de banco de dados.
  
> Os bancos de dados SQL vêm em várias formas, como Oracle Database, Microsoft SQL Server e MySQL. Apesar de suas muitas diferenças, todos os bancos de dados SQL utilizam os mesmos comandos de linguagem - SQL.

### O que são banco de dados relacionais?

Banco de dados relacionais são um tipo de **database management system (DBMS)** / **sistema gerenciador de banco de dados (SGBD)** que armazena e fornece acesso a pontos de dados que são relacionados entre si. Baseado no modelo relacional introduzido por E.F. Codd em 1970, eles usam uma estrutura que permite que os dados sejam organizados em tabelas que contém linhas e colunas, onde cada linha representa um registro individual e cada coluna representa atributos que contém valores. Inclui:

- Uso de SQL (Structured Query Language) para consultar e manipular dados.
- Suporte para transações ACID (Atomicidade, Consistência, Isolamento e Durabilidade).
- Aplicação da integridade dos dados por meio de constraints (ex: chaves primárias, chaves estrangeiras).
- Capacidade de estabelecer relações entre tabelas, permitindo consultas complexas e recuperação de dados.
- Escalabilidade e suporte apara ambientes multiusuário.

> Exemplos populares de sistemas de bancos de dados relacionais incluem MySQL, PostgreSQL, Oracle e Microsoft SQL Server.

### Benefícios e Limitações de um SGBDR / RDBMS

➡️ Alguns benefícios do uso de um SGBDR:

* **Dados Estruturados:** SGBDR permitem o armazenamento de dados de forma estruturada, usando colunas e linhas em uma tabela. Isso facilita a manipulação dos dados usando SQL (Structured Query Language), garantindo um uso eficiente e flexível.
* **Propriedades ACID:** ACID significa Atomicidade, Consistência, Isolamento e Durabilidade. Essas propriedades garantem manipulação confiável e segura dos dados em um SGBDR, o tornando adequado para aplicações de missão crítica.
* **Normalização:** SGBDR suporta a normalização de dados, um processo que organiza dados de forma que reduza a redundância e melhore a integridade dos dados.
* **Escalabilidade:** SGBDRs geralmente oferecem boas opções de escalabilidade, permitindo a adição de mais recursos de armazenamento ou computacionais à medida que os dados e a carga de trabalho aumentam.
* **Integridade dos Dados:** SGBDR oferece mecanismos tipo restrições/constraints, chaves primárias/primary keys, e chaves estrangeiras/foreign keys para garantir a integridade e consistência dos dados, garantindo que os dados sejam precisos e confiáveis.
* **Segurança:** SGBDRs oferecem vários  recursos de segurança, como autenticação de usuário, controle de acesso e criptografia de dados para proteger dados confidenciais.
  
➡️ Algumas limitações do uso de um SGBDR:

* **Complexidade:** configurar e gerenciar um SGBDR pode ser complexo, especialmente para aplicativos grandes. É necessário conhecimento técnico e habilidades para gerenciar, ajustar e otimizar o banco de dados.
* **Custo:** SGBDRs podem ser caros, tanto em termos de taxas de licenciamento quanto dos recursos que exigem.
* **Esquema Fixo:** SGBDRs seguem um esquema rígido para organização dos dados, o que significa que qualquer mudança no esquema podem ser demoradas e complicadas.
* **Tratamento de dados não estruturados:** SGBDRs não são adequados para lidar com dados não estruturados tipo arquivos multimídia, publicações em redes sociais, e dados de sensores, pois sua estrutura relacional é otimizada para dados estruturados.
* **Escalabilidade horizontal:** SGBDRs não são tão facilmente escaláveis horizontalmente quanto os bancos de dados NoSQL. A escalabilidade horizontal, que envolve a adição de mais máquinas ao sistema, pode ser desafiadora em termos de custo e complexidade.

### SQL vs NoSQL 

| **SQL (relational)** | **NoSQL (non-relational)**                                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   Usa esquemas estruturados e tabelas, enfatizando integridade dos dados e consultas complexas através de *joins*.    |        Oferece mais flexibilidade nas estruturas de dados, muitas vezes sacrificando parte da consistência para obter escalabilidade e desempenho.

> **Critérios de Escolha**: A escolha entre SQL e NoSQL depende de fatores como estrutura dos dados, necessidades de escalabilidade, requisitos de consistência e a natureza da aplicação.

### Sintaxe básica SQL

A sintaxe básica do SQL consiste em comandos simples que permitem aos usuários interagir com um banco de dados relacional. Os comandos principais incluem **`SELECT`** para consultar dados, **`INSERT INTO`** para adicionar novos registros, **`UPDATE`** para modificar dados existentes e **`DELETE`** para remover registros. As consultas podem ser filtradas usando **`WHERE`**, classificadas com **`ORDER BY`** e os dados de várias tabelas podem ser combinados usando **`JOIN`**. Esses comandos formam a base do SQL, permitindo a manipulação e recuperação eficientes de dados dentro de um banco de dados.

### Palavras-chave SQL

**Palavras-chave SQL** são palavras reservadas que têm significados especiais nas instruções SQL. Elas incluem comandos **(como `SELECT`, `INSERT`, `UPDATE`)**, cláusulas **(como `WHERE`, `GROUP BY`, `HAVING`)** e outros elementos sintáticos que formam a estrutura das consultas SQL. Compreender as **palavras-chave SQL** é fundamental para escrever consultas de banco de dados corretas e eficazes. As palavras-chave normalmente não diferenciam maiúsculas de minúsculas, mas são frequentemente escritas em maiúsculas por convenção, para facilitar a leitura.

### Tipos de Dados

Os tipos de dados SQL definem o tipo de valores que podem ser armazenados em uma coluna e determinam como os dados são armazenados, processados e recuperados. Os tipos de dados comuns incluem:
* Tipos numéricos: **INTEGER, DECIMAL**
* Tipos de caracteres: **CHAR, VARCHAR**
* Tipos de data e hora: **DATE, TIMESTAMP**
* Tipos binários: **BLOB**
* Tipos booleanos

Cada sistema de gerenciamento de banco de dados pode ter seu próprio conjunto específico de tipos de dados, com pequenas variações. Escolher o tipo de dados apropriado para cada coluna é crucial para otimizar o armazenamento, garantir a integridade dos dados e melhorar o desempenho das consultas.

### Operadores

Os operadores SQL são símbolos ou palavras-chave usados para realizar operações em dados dentro de um banco de dados. Eles são essenciais para construir consultas que filtram, comparam e manipulam dados. Os tipos comuns de operadores incluem:
* operadores aritméticos (por exemplo, +, -, *, /), que realizam cálculos matemáticos
* operadores de comparação (por exemplo, =, !=, <, >), usados para comparar valores
* operadores lógicos (por exemplo, AND, OR, NOT), que combinam várias condições em uma consulta
* operadores de conjunto (por exemplo, UNION, INTERSECT, EXCEPT), que combinam resultados de várias consultas.
  
Esses operadores permitem um controle preciso sobre a recuperação e modificação de dados.

### Declarações

| Comando    | Função                                       | Sintaxe Básica                                                                 | Exemplo                                                                            | Resultado                                              |
| ---------- | -------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **SELECT** | Consulta (lê) dados de uma ou mais tabelas.  | `SELECT colunas FROM tabela [WHERE condição]; `                            | `SELECT nome, idade FROM clientes WHERE cidade = 'Recife'; `                   | Retorna os nomes e idades dos clientes que moram em Recife. |
| **INSERT** | Insere (adiciona) novos registros na tabela. | `INSERT INTO tabela (colunas) VALUES (valores); `                          | `INSERT INTO clientes (nome, idade, cidade) VALUES ('Ana', 25, 'São Paulo'); ` | Adiciona um novo cliente com os dados informados.           |
| **UPDATE** | Atualiza valores existentes em uma tabela.   | `UPDATE tabela SET coluna = valor [, coluna2 = valor2] [WHERE condição]; ` | `UPDATE clientes SET cidade = 'Recife' WHERE id = 3; `                         | Altera a cidade do cliente com `id = 3` para “Recife”.      |
| **DELETE** | Exclui registros de uma tabela.              | `DELETE FROM tabela [WHERE condição]; `                                    | `DELETE FROM clientes WHERE cidade = 'Rio de Janeiro'; `                       | Remove todos os clientes que moram no Rio de Janeiro.       |

Em resumo:

| Operação   | Ação sobre os dados | Palavra-chave mental |
| ---------- | ------------------- | -------------------- |
| **SELECT** | Lê dados            | “Consultar”          |
| **INSERT** | Adiciona dados      | “Cadastrar”          |
| **UPDATE** | Modifica dados      | “Editar”             |
| **DELETE** | Remove dados        | “Excluir”            |

### Data Definition Language (DDL)

A Data Definition Language (DDL) é um subconjunto do SQL usado para definir e gerenciar a estrutura dos objetos do banco de dados. Os comandos DDL incluem **`CREATE`, `ALTER`, `DROP` e `TRUNCATE`**, que são usados para **criar, modificar, excluir e esvaziar** estruturas de banco de dados, como **tabelas, índices, visualizações e esquemas**. Esses comandos permitem que os administradores e desenvolvedores de banco de dados definam o esquema do banco de dados, configurem relações entre tabelas e gerenciem a estrutura geral do banco de dados. As instruções DDL normalmente resultam em alterações imediatas na estrutura do banco de dados e podem afetar os dados existentes.

| Comando            | Função Principal                                              | Sintaxe Básica                                              | Exemplo                                                                            | Resultado                                                |
| ------------------ | ------------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **CREATE TABLE**   | Cria uma nova tabela (estrutura).                             | `CREATE TABLE nome_tabela (coluna tipo [restrições]); ` | `CREATE TABLE clientes ( id INT PRIMARY KEY, nome VARCHAR(100), idade INT ); ` | Cria a tabela `clientes` com as colunas definidas.            |
| **ALTER TABLE**    | Altera a estrutura de uma tabela existente.                   | `ALTER TABLE nome_tabela ação; `                        | `ALTER TABLE clientes ADD cidade VARCHAR(50); `                                | Adiciona uma nova coluna `cidade` na tabela `clientes`.       |
| **DROP TABLE**     | Exclui completamente a tabela e seus dados.                   | `DROP TABLE nome_tabela; `                              | `DROP TABLE clientes; `                                                        | Remove a tabela `clientes` do banco (não há como recuperar).  |
| **TRUNCATE TABLE** | Apaga **todos os dados** da tabela, mas mantém sua estrutura. | `TRUNCATE TABLE nome_tabela; `                          | `TRUNCATE TABLE clientes; `                                                    | Remove todos os registros rapidamente, mas mantém as colunas. |
