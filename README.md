# Bank Secure

Sistema de gestão de seguros desenvolvido em Java 17 para simular a operação de uma corretora: cadastro de clientes, administração de produtos, emissão e renovação de apólices, cálculo de cotações e acompanhamento de vendas.

O projeto foi construído com foco em fundamentos de engenharia de software, separação de responsabilidades, persistência relacional e testes automatizados.

## Visão geral

O Bank Secure oferece uma experiência de operação via terminal com dois níveis de acesso:

- consulta pública dos seguros disponíveis;
- área autenticada para funcionários;
- cadastro e listagem de clientes;
- cadastro, edição, exclusão e consulta de seguros;
- registro de apólices relacionando cliente, seguro e funcionário;
- identificação de apólices próximas do vencimento e renovação;
- cálculo de cotação com taxa padrão, taxa de risco e bônus por idade;
- dashboard com volume de apólices e total arrecadado por seguro e funcionário;
- gráficos de barras exibidos no próprio terminal.

## Destaques técnicos

- Aplicação Java modularizada por camadas: `app`, `domain`, `service` e `infra`.
- Persistência local em banco H2 no modo arquivo, com criação automática das tabelas.
- Acesso a dados organizado em DAOs para clientes, funcionários, seguros e apólices.
- Regras de negócio concentradas em serviços, como validações, cotação e renovação.
- Testes unitários e de integração com JUnit 5 e Mockito.
- Relatório de cobertura configurado com JaCoCo.
- Uso de `BigDecimal` para valores financeiros e `LocalDate` para vigência e datas de nascimento.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Java 17 | Linguagem e runtime |
| Maven | Build e gerenciamento de dependências |
| H2 2.3 | Banco de dados relacional local |
| JUnit 5 | Testes automatizados |
| Mockito | Isolamento de dependências nos testes |
| Selenium | Suporte a testes de automação |
| JaCoCo | Relatório de cobertura |

## Arquitetura

```text
com.banksecure
├── app         # Entrada da aplicação e dashboard
├── domain      # Entidades Cliente, Funcionario, Seguro e Apolice
├── enums       # Tipos de seguro
├── exception   # Exceções de domínio e infraestrutura
├── infra
│   ├── DAO     # Operações de persistência
│   └── db      # Conexão e limpeza do banco
└── service     # Regras de negócio e validações
```

O fluxo principal começa em `App`, passa pelos serviços responsáveis pelas regras de negócio e utiliza os DAOs para persistir e consultar os dados no H2.

## Como executar

### Pré-requisitos

- JDK 17 ou superior;
- Maven 3.8 ou superior;
- terminal com suporte a UTF-8 para exibir corretamente o banner e os acentos.

### Rodar a aplicação

Na raiz do projeto, execute:

```bash
mvn clean compile
mvn exec:java -Dexec.mainClass="com.banksecure.app.App"
```

Como o `exec-maven-plugin` não faz parte do `pom.xml`, caso o segundo comando não esteja disponível no ambiente, compile e execute diretamente:

```bash
mvn clean package
java -cp "target/classes;%USERPROFILE%\.m2\repository\com\h2database\h2\2.3.232\h2-2.3.232.jar" com.banksecure.app.App
```

No Linux ou macOS, substitua `;` por `:` no classpath e ajuste o caminho do repositório Maven local.

Ao iniciar, o sistema cria o banco em `./data/banksecure` e inicializa as tabelas necessárias.

### Acesso de demonstração

Para explorar a área autenticada, utilize uma das credenciais disponíveis no ambiente de demonstração:

| Usuário | Senha |
| --- | --- |
| `diflale` | `1234` |
| `jejairoy` | `4321` |

> Essas credenciais são destinadas exclusivamente à demonstração local. Em um ambiente real, o próximo passo seria externalizar usuários e aplicar autenticação segura.

## Testes e cobertura

Execute a suíte de testes com:

```bash
mvn test
```

Para gerar o relatório de cobertura:

```bash
mvn verify
```

O relatório HTML é gerado em `target/site/jacoco/index.html`.

## Dados e manutenção

O banco H2 é criado localmente na pasta `data/`, que não precisa ser versionada. Para limpar os dados durante testes ou desenvolvimento, o projeto disponibiliza `DatabaseCleaner`, que remove os registros e reinicia os identificadores das tabelas.

## Próximas evoluções

- substituir credenciais fixas por autenticação persistida e armazenamento seguro de senhas;
- adicionar configuração externa para conexão e ambiente;
- disponibilizar uma API REST e uma interface web;
- ampliar a cobertura de testes para os fluxos completos da aplicação;
- adicionar pipeline de integração contínua e análise estática.

## Objetivo do projeto

O Bank Secure é uma referência prática de aplicação Java com persistência, regras de negócio, testes automatizados e organização em camadas. Ele também serve como base para evoluções futuras em direção a uma solução corporativa de gestão de seguros.