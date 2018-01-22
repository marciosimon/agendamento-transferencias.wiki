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


### Passos para execução do projeto
1. Efetuar a importação do projeto no Eclipse.

2. Alterar o arquivo application.properties que está localizado em src/main/resources configurando qual banco de dados será utilizado para efetuar a criação das tabelas.

3. Criar o database no banco de dados escolhido.

4. Executar a classe Application contida no pacote br.com.msf para execução do Spring boot ou efetuar um maven install para  geração do jar executável. Sendo que no momento da subida do contexto, é executado um script que popula as tabelas básicas.

5. Acessar a aplicação através da seguinte url: http://localhost/agendamento/

4. 
