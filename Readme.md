## 💻 Tecnologias Utilizadas
* **Linguagem:** Java 17+
* **Automação/Build:** Maven
* **Especificação:** Jakarta EE (JAX-WS / SOAP)

## 📁 Estrutura do Repositório

O projeto está dividido em três aplicações principais:

1. **WinerySys (Publisher):** O servidor provedor dos serviços. Disponibiliza o `WineStockService` (consulta de menu e realização de pedidos) na porta `8085` e o `WineWarningService` (aviso de estoque) na porta `8086`.
2. **WineStockClient (Consumer):** Cliente gerado via `jaxws-maven-plugin` que consome apenas o serviço de consulta de estoque do servidor.
3. **WineOrderClient (Consumer):** Cliente que consome simultaneamente o serviço de pedidos de vinho e o serviço de verificação de alertas de estoque.

## 🚀 Como Executar

1. Importe os projetos em sua IDE (recomendado: IntelliJ IDEA) como projetos Maven.
2. Certifique-se de estar utilizando o JDK 17 ou superior.
3. Execute primeiramente a classe `Loader.java` dentro do projeto **WinerySys** para subir o servidor e publicar os serviços.
4. Com o servidor rodando, execute a classe `ApplicationClient1.java` em **WineStockClient** ou a classe `ApplicationClient2.java` em **WineOrderClient** para observar o consumo dos serviços no console.

## 👥 Integrantes da Equipe
* Andrey Nagata - Rm555339
* Henrique Soubhia - Rm554493
* Oliver Trindade - Rm554954
* Pedro Gutierre - Rm555445
* William Feng - Rm555132
