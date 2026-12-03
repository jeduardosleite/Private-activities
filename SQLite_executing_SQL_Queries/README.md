# Consultas SQL com SQLite: banco de dados escolar

Práticas do curso [**SQLite Online: executando consultas SQL**](https://cursos.alura.com.br/course/sqlite-online-executando-consultas-sql), da **Alura**.

O repositório traz um banco de dados **SQLite** de uma escola e cinco consultas SQL que respondem a perguntas sobre alunos, notas e disciplinas.

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)

---

## Modelo de dados

As consultas usam três tabelas:

| Tabela | Colunas principais | Conteúdo |
|---|---|---|
| **Alunos** | `ID_Aluno`, `Nome_Aluno`, `Data_Nascimento` | Cadastro dos alunos |
| **Disciplinas** | `ID_Disciplina`, `Nome_Disciplina` | Disciplinas oferecidas |
| **Notas** | `ID_Nota`, `ID_Aluno`, `ID_Disciplina`, `Nota` | Cada nota de um aluno em uma disciplina |

---

## Como executar

**Opção 1: no navegador**

1. Acesse [sqliteonline.com](https://sqliteonline.com/).
2. Abra o arquivo `escola.db` em **File → Open DB**.
3. Cole uma consulta de `consultas.sql` e clique em **Run**.

**Opção 2: no computador**

1. Instale o [DB Browser for SQLite](https://sqlitebrowser.org/) ou a [ferramenta de linha de comando do SQLite](https://sqlite.org/download.html).
2. Abra o arquivo `escola.db`.
3. Execute as consultas na aba **Execute SQL** ou no terminal:

```bash
sqlite3 escola.db < consultas.sql
```

---

## Consultas

### Consulta 1: média de notas em História

Retorna a média de cada aluno em História e quantas avaliações ele fez.

```sql
SELECT
    a.ID_Aluno,
    a.Nome_Aluno,
    ROUND(AVG(n.Nota), 2) AS Media_Historia,
    COUNT(n.ID_Nota) AS Qtd_Avaliacoes
FROM Notas n
INNER JOIN Alunos a
    ON a.ID_Aluno = n.ID_Aluno
INNER JOIN Disciplinas d
    ON d.ID_Disciplina = n.ID_Disciplina
WHERE d.Nome_Disciplina = 'História'
GROUP BY a.ID_Aluno, a.Nome_Aluno
ORDER BY Media_Historia DESC;
```

| Recurso | O que faz |
|---|---|
| `INNER JOIN` | Junta as três tabelas. Cada nota é ligada ao seu aluno e à sua disciplina. |
| `WHERE` | Mantém só as notas de História. |
| `AVG()` | Calcula a média das notas de cada aluno. |
| `ROUND(valor, 2)` | Arredonda a média para duas casas decimais. |
| `COUNT()` | Conta quantas notas (avaliações) cada aluno tem. |
| `GROUP BY` | Agrupa as notas por aluno, para que `AVG` e `COUNT` sejam calculados por aluno. |
| `ORDER BY ... DESC` | Ordena da maior média para a menor. |

### Consulta 2: alunos cujo nome começa com "A"

```sql
SELECT
    Nome_Aluno
FROM Alunos
WHERE Nome_Aluno LIKE 'A%';
```

| Recurso | O que faz |
|---|---|
| `LIKE` | Compara um texto com um padrão. |
| `%` | Curinga que representa qualquer sequência de caracteres. `'A%'` significa "começa com A". |

No SQLite, o `LIKE` não diferencia maiúsculas de minúsculas para letras sem acento, então `'A%'` também encontra nomes que começam com "a".

### Consulta 3: aniversariantes de fevereiro

```sql
SELECT
    Nome_Aluno,
    strftime('%m', Data_Nascimento) AS Aniversario
FROM Alunos
WHERE Aniversario = '02';
```

| Recurso | O que faz |
|---|---|
| `strftime('%m', data)` | Extrai o mês de uma data, como texto com dois dígitos (`'01'` a `'12'`). |
| `WHERE ... = '02'` | Mantém só quem nasceu em fevereiro. |

O `strftime` devolve **texto**, por isso a comparação é com `'02'` e não com o número `2`.

### Consulta 4: idade dos alunos

```sql
SELECT
    Nome_Aluno AS Aluno,
    strftime('%Y', Data_Nascimento) AS Ano_Nascimento,
    strftime('%Y', 'now') - strftime('%Y', Data_Nascimento) AS Idade
FROM Alunos;
```

| Recurso | O que faz |
|---|---|
| `strftime('%Y', data)` | Extrai o ano de uma data. |
| `'now'` | Representa a data e a hora atuais (em UTC). |
| `-` | Subtrai o ano de nascimento do ano atual. O SQLite converte os textos em números automaticamente. |

Esta versão considera **apenas o ano**. Quem ainda não fez aniversário no ano atual aparece com um ano a mais. Para a idade exata, basta descontar 1 quando o aniversário ainda não chegou:

```sql
SELECT
    Nome_Aluno AS Aluno,
    (strftime('%Y', 'now') - strftime('%Y', Data_Nascimento))
  - (strftime('%m-%d', 'now') < strftime('%m-%d', Data_Nascimento)) AS Idade
FROM Alunos;
```

A comparação `<` vale `1` quando é verdadeira e `0` quando é falsa, por isso pode ser subtraída diretamente.

### Consulta 5: situação do aluno (aprovado ou reprovado)

O aluno está aprovado se a média das notas for **igual ou maior que 6**.

```sql
SELECT
    a.Nome_Aluno AS Aluno,
    ROUND(AVG(n.Nota), 2) AS Media_Nota,
    CASE
        WHEN AVG(n.Nota) >= 6 THEN 'Aprovado'
        ELSE 'Reprovado'
    END AS Situacao
FROM Alunos a
INNER JOIN Notas n
    ON a.ID_Aluno = n.ID_Aluno
GROUP BY a.ID_Aluno, a.Nome_Aluno;
```

| Recurso | O que faz |
|---|---|
| `CASE WHEN ... THEN ... ELSE ... END` | Cria uma coluna cujo valor depende de uma condição, como um "se/senão". |
| `>= 6` | Inclui quem tirou exatamente 6, como o enunciado pede. |
| `GROUP BY a.ID_Aluno, a.Nome_Aluno` | Agrupa pelo id para que dois alunos com o mesmo nome não sejam misturados. |

---

## Aprendizados

- **Relacionar tabelas com `JOIN`:** a condição do `ON` precisa ligar a chave estrangeira à chave primária certa (`Notas.ID_Aluno = Alunos.ID_Aluno`).
- **Agregar com `GROUP BY`:** funções como `AVG` e `COUNT` resumem várias linhas em uma. O `GROUP BY` define o que cada linha do resultado representa.
- **Filtrar texto com `LIKE`:** o curinga `%` permite buscar por prefixo, sufixo ou trecho.
- **Trabalhar com datas no SQLite:** o SQLite não tem um tipo próprio de data. As datas ficam como texto no formato `AAAA-MM-DD`, e o `strftime` extrai partes delas (ano, mês, dia).
- **Criar lógica condicional com `CASE`:** é possível transformar números em categorias ("Aprovado"/"Reprovado") direto na consulta.
- **Escrever consultas legíveis:** aliases de tabela (`a`, `n`, `d`) e de coluna (`AS Media_Nota`) deixam o resultado e o código mais claros.

## Dificuldades

- **Condição do `JOIN`:** no começo eu liguei `Alunos.ID_Aluno` a `Notas.ID_Nota`. A consulta rodava sem erro, mas as médias saíam erradas. Aprendi que um `JOIN` errado nem sempre gera erro, então é preciso conferir o resultado.
- **Sintaxe do `CASE`:** coloquei o `CASE` fora do `SELECT` e sem `WHEN`, `THEN` e `END`. Entendi que o `CASE` é uma expressão e fica no lugar de uma coluna.
- **Alias dentro do mesmo `SELECT`:** tentei usar `Media_Nota` dentro do `CASE` e recebi `no such column`. Um alias só existe depois que o `SELECT` termina, então é preciso repetir a expressão (`AVG(n.Nota)`) ou usar uma subconsulta.
- **Ordem das funções de agregação:** escrevi `AVG(ROUND(n.Nota), 2)` em vez de `ROUND(AVG(n.Nota), 2)`. A ordem importa: primeiro calcula a média, depois arredonda.
- **Datas e o `strftime`:** usei `strftime(now)` sem o formato e sem aspas. O certo é `strftime('%Y', 'now')`. Também percebi que subtrair só os anos não dá a idade exata.
- **Texto ou número:** `'6'` e `6` são coisas diferentes. Comparar notas com texto pode dar resultados inesperados.

---

## Sobre o curso

- **Curso:** [SQLite Online: executando consultas SQL](https://cursos.alura.com.br/course/sqlite-online-executando-consultas-sql)
- **Plataforma:** [Alura](https://www.alura.com.br/)
- **Tecnologia:** [SQLite](https://sqlite.org/)
