# Sistema de Biblioteca — Banco de Dados MySQL

![Biblioteca: Modelagem relacional de acervo e empréstimos; diagrama ilustrativo do fluxo](docs/cover.svg)

[![MySQL Validation](https://github.com/Liken77/Banco-de-Dados-Projeto/actions/workflows/mysql-validation.yml/badge.svg)](https://github.com/Liken77/Banco-de-Dados-Projeto/actions/workflows/mysql-validation.yml)

> **Portfólio | SQL · MySQL · Modelagem relacional**

## Tour técnico rápido

| Para avaliar | Onde começar |
|---|---|
| Entidades, chaves e constraints | [schema.sql](database/schema.sql) |
| Dados de demonstração | [seed.sql](database/seed.sql) |
| Consultas de negócio | [queries.sql](database/queries.sql) |
| Evolução acadêmica | [Entrega original](legacy/original-submission.sql) |

**Escopo:** 11 consultas demonstrativas, incluindo disponibilidade de acervo, empréstimos atrasados e totais de multas.

Projeto acadêmico desenvolvido na disciplina de **Banco de Dados I** do curso de **Análise e Desenvolvimento de Sistemas no IFRS Erechim**.

O repositório apresenta a evolução de um primeiro modelo relacional para uma versão revisada de um sistema de biblioteca, contemplando catálogo, autores, assuntos, usuários, endereços, exemplares físicos e empréstimos.

## O que este projeto demonstra

- modelagem de entidades e relacionamentos;
- normalização e separação de responsabilidades;
- relacionamentos 1:N e N:N;
- chaves primárias, estrangeiras e compostas;
- constraints de domínio e integridade referencial;
- dados de demonstração idempotentes;
- consultas com `JOIN`, agregações, `GROUP BY` e `CASE`;
- validação automática dos scripts com MySQL no GitHub Actions.

## Modelo atual

```mermaid
erDiagram
    CIDADE ||--o{ ENDERECO : possui
    ENDERECO ||--o{ USUARIO : vincula
    EDITORA ||--o{ LIVRO : publica
    LIVRO }o--o{ AUTOR : escrito_por
    LIVRO }o--o{ ASSUNTO : classificado_em
    LIVRO ||--o{ EXEMPLAR : possui
    USUARIO ||--o{ EMPRESTIMO : realiza
    EMPRESTIMO }o--o{ EXEMPLAR : inclui
```

## Principais correções da evolução

| Problema da primeira versão | Solução atual |
|---|---|
| CEP associado à cidade | CEP pertence ao endereço |
| Empréstimo ligado ao título por quantidade | Empréstimo referencia exemplares físicos identificados por tombo |
| Nomes e tipos inconsistentes | Convenção única em `snake_case` e tipos adequados |
| Poucas regras de integridade | Chaves únicas, `CHECK`, ações de FK e datas coerentes |
| Script único e difícil de testar | Estrutura, dados e consultas separados |

## Estrutura

```text
.
├── .github/workflows/
│   └── mysql-validation.yml
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── queries.sql
├── legacy/
│   └── original-submission.sql
├── .env.example
└── compose.yml
```

O arquivo em `legacy/` é a entrega original da disciplina. Ele foi mantido para que a evolução da modelagem possa ser comparada, mas não deve ser usado para criar o banco atual.

## Executando com Docker

> Ambiente de demonstração local: o MySQL é publicado apenas em `127.0.0.1`. As configurações de exemplo não são credenciais para produção.

```bash
git clone https://github.com/Liken77/Banco-de-Dados-Projeto.git
cd Banco-de-Dados-Projeto
cp .env.example .env
docker compose up -d
```

Na primeira execução, o MySQL aplica automaticamente `schema.sql` e `seed.sql`.

Para executar as consultas:

```bash
docker compose exec -T database sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' \
  < database/queries.sql
```

Para reiniciar o banco do zero:

```bash
docker compose down -v
docker compose up -d
```

O comando com `-v` remove os dados locais do container e deve ser usado apenas quando a intenção for recriar o banco.

## Executando com MySQL instalado

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql
mysql -u root -p < database/queries.sql
```

## Validação automática

O workflow `MySQL Validation` sobe uma instância limpa do MySQL 8.4 e executa os três scripts em cada pull request. Erros de sintaxe, constraints inválidas ou consultas quebradas impedem a validação.

## Limitações e próximos passos

O repositório demonstra a camada de dados, não uma aplicação completa de biblioteca. O CI executa os scripts em um banco limpo, mas não compara automaticamente todos os resultados esperados. Uma evolução útil seria adicionar testes explícitos de constraints, transações concorrentes e regras de empréstimo.


## Autor

**Pedro Henrique Andrade**  
Análise e Desenvolvimento de Sistemas — IFRS Erechim

