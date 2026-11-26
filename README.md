# Baozi Store - API REST

Aluno: Victor Henrique - RU 5247518
Disciplina: Desenvolvimento Web Back-End

Tecnologias: Java 17, Spring Boot 3, Spring Data JPA, H2 (pode usar MySQL), Postman.

## Como rodar
1. Instale o JDK 17+ e abra a pasta no IntelliJ ou VS Code.
2. Rode a classe `BaoziStoreApplication` (ou `mvn spring-boot:run`).
3. A API sobe em http://localhost:8080

## Endpoints
| Metodo | URL | Descricao |
|---|---|---|
| POST | /clientes | cria cliente |
| GET | /clientes | lista clientes |
| GET | /clientes/{id} | busca cliente |
| DELETE | /clientes/{id} | apaga cliente |
| POST | /produtos | cria produto |
| GET | /produtos | lista produtos |
| GET | /produtos/{id} | busca produto |
| DELETE | /produtos/{id} | apaga produto |
| POST | /pedidos | cria pedido |
| GET | /pedidos | lista pedidos |
| GET | /pedidos/{id} | busca pedido |
| DELETE | /pedidos/{id} | apaga pedido |
