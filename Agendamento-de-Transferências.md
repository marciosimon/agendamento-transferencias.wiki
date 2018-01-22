## Sistema de Agendamento de Transferências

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

### Passos para execução do projeto
1. Efetuar a importação do projeto no Eclipse.

2. Alterar o arquivo application.properties que está localizado em src/main/resources configurando qual banco de dados será utilizado para efetuar a criação das tabelas.

3. Criar o database no banco de dados escolhido.

4. Executar a classe Application contida no pacote br.com.msf para execução do Spring boot ou efetuar um maven install para  geração do jar executável. Sendo que no momento da subida do contexto, é executado um script que popula as tabelas básicas.

5. Acessar a aplicação através da seguinte url: http://localhost/agendamento/