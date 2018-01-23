## Sistema de Agendamento de Transferências

### Passos para execução do projeto
1. Efetuar a importação do projeto no Eclipse.

2. Alterar o arquivo application.properties que está localizado em src/main/resources configurando qual banco de dados será utilizado para efetuar a criação das tabelas.

3. Criar o database no banco de dados escolhido.

4. Executar a classe Application contida no pacote br.com.msf para execução do Spring boot ou efetuar um maven install para  geração do jar executável. Sendo que no momento da subida do contexto, é executado um script que popula as tabelas básicas.

5. Acessar a aplicação através da seguinte url: http://localhost/agendamento/

### Tecnologias Utilizadas
* Java: 1.8.0
* Maven: 3.5.2
* Spring Boot (Spring Data + Spring MVC): 1.5.9
* Tomcat Embarcado: 8.5.23
* Hibernate Core: 5.0.12
* Junit: 4
* Mockito: 2.13.0
* JSTL: 1.2
* Bootstrap: 4.0

### Escolhas de Arquitetura
Construída com base no Spring, que dispõe para o programador diversas tecnologias, que simplificam o desenvolvimento de código de infraestrutura. Nesta iniciativa encontraremos projetos que atendem desde a arquitetura da aplicação até sua implantação.

* Spring Boot para efetuar a subida da aplicação com uma versão de Tomcat embarcada.

* Spring MVC para construção das controllers.

* Spring Data para fazer a parte de acesso a banco de dados utilizando o JPA.

* Maven para gerenciamento das dependências do projeto, como também fazer a geração do jar executável da aplicação.

* JUnit e Mockito para testes unitários, sendo que efetuei o teste unitário somente da classe AgendamentoServiceImpl, já que é a única classe de serviço que tem lógica de negócio (cálculo da taxa de agendamento). Como nos outros casos, a camada de serviço servia simplesmente para chamadas das classes de acesso a banco (repositórios ou dao´s), não existia necessidade do mesmo.

* As páginas JSP utilizam taglibs do Spring MVC e JSTL, e algumas classes de estilo do bootstrap.

### Pacotes do Projeto
**br.com.msf:** Contém a classe que efetua a execução do Spring boot.

**br.com.msf.controller:** Classes de controller utilizando o Spring mvc.

**br.com.msf.converter:** Contém a classe de conversão do LocalDate.

**br.com.msf.exception:** Contém a classe de exceção quando ocorre um erro no momento do cálculo da taxa de agendamento.

**br.com.msf.model:** Classes das entidades do banco de dados utilizando Spring Data.

**br.com.msf.repository:** Classes de repositório que centralizam acesso ao banco de dados.

**br.com.msf.service:** Interfaces da camada de serviço.

**br.com.msf.service.impl:** Classes da camada de serviço.

**br.com.msf.util:** Contém as classes CalculoTaxaAgendamento (lógica de cálculo de taxa de agendamento) e DateUtil (classe utilitária de operações com datas.

**br.com.msf.validator:** Classes de validação dos formulário construídos via Spring MVC

### Sugestões de melhorias para uma próxima versão
* Troca da camada de apresentação para o uso de Angular ou Thymeleaf. Já que acabei utilizando essa definição atual por conta de prazo.

* Implementação de DAO´s genéricos.

* Melhoria na parte visual do sistema (layouts de forms, tabelas e inserção de componente de calendário).

* Uso do Ajax para cálculo da taxa de agendamento de acordo com que o usuário efetua a mudança no valor da data de agendamento.