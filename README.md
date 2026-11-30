# Baozi Store — API REST

Projeto acadêmico da disciplina Desenvolvimento Web Back-End.

## Tecnologias
- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database

## Como executar no VS Code
1. Instale o JDK 21.
2. Instale no VS Code as extensões **Extension Pack for Java** e **Spring Boot Extension Pack**.
3. Abra a pasta `baozi-store` no VS Code.
4. Aguarde o Maven baixar as dependências.
5. Execute a classe `BaoziStoreApplication.java` ou, no terminal, use:
   - Windows: `mvnw.cmd spring-boot:run` (se o Maven Wrapper estiver disponível) ou `mvn spring-boot:run` (com Maven instalado).

A API ficará disponível em `http://localhost:8080`.

## Endpoints

Para cada recurso (`clientes`, `produtos` e `pedidos`):
- `POST /recurso` — cadastrar
- `GET /recurso` — listar todos
- `GET /recurso/{id}` — consultar por ID
- `DELETE /recurso/{id}` — excluir

## Exemplos de JSON

### Cliente — POST /clientes
```json
{
  "nome": "SeuNome123456",
  "clienteDesde": "2026-11-29"
}
```

Substitua `SeuNome123456` pelo seu nome seguido do RU, conforme solicitado no enunciado.

### Produto — POST /produtos
```json
{
  "nome": "Baozi tradicional",
  "preco": 8.50,
  "estoque": true
}
```

### Pedido — POST /pedidos
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```

## Banco H2
Console: `http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:mem:baozidb`
- User Name: `sa`
- Password: (deixe vazio)

## Observações importantes
- O banco H2 está configurado em memória: os dados são apagados quando a aplicação é encerrada.
- O projeto implementa os endpoints obrigatórios descritos no trabalho. Os testes e capturas de tela do Postman, o diagrama UML, o PDF final e a publicação no GitHub ainda precisam ser feitos.
- O campo `clienteId` e `produtoId` do Pedido seguem o modelo simplificado do enunciado.
