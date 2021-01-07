## Versões do Projeto

Para utilizar o sistema, certifique-se de ter instalado as seguintes aplicações nas versões destacadas ou superiores:
[teste](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Diagramas%20L%C3%B3gico%20e%20Conceitual.docx)
* **Java:** 8.0
  * [Download Java](https://www.java.com/pt-BR/download/ie_manual.jsp?locale=pt_BR)
* **Spring Too Suite:** 4.5.1
  * [Download Spring](https://spring.io/tools)
* **PostgreSQL:** 10
  * [Download PostgreSQL](https://www.postgresql.org/download/)
* **PgAdmin:** 4
  * [Download PgAdmin](https://www.pgadmin.org/download/pgadmin-4-windows/)
* **GitHub:** 2.23.0
  * [Download GitHub](https://git-scm.com/downloads)

## API

Este sistema utiliza a API cuja a descrição está em [API Sistema Aereo](https://github.com/neudopb/Sistema-Aereo-Web/wiki/Descri%C3%A7%C3%A3o-dos-Servi%C3%A7os:-API-Sistema-A%C3%A9reo).

## Baixando o Projeto

Primeiramente é necessário pegar a chave SSH do repositório no GitHub, para poder clonar o projeto, este link está localizado no botão 'Code'.

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/foto_git.PNG)

Logo em seguida, é preciso abrir o Git Bash na pasta que deseja clonar o repositório e digitar o seguinte comando adicionando no fim o link copiado:

`git clone {linkDoRepositorio}`

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/git_clone.jpeg)

Após clonar o repositório, devemos importá-lo no Spring, da seguinte forma:

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/open_project.jpeg)

Então a seguinte tela será mostrada e é preciso clicar em 'Directory' e escolher o projeto na sua biblioteca e também marcar a caixa de seleção 'Add project to working sets' localizado na parte inferior da imagem, ele é necessário para conseguir executar o projeto sem fazer nenhuma configuração adicional.

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/import_project.jpeg)

Posteriormente basta ir no 'Boot Dashboard', selecionar o nome do projeto que acabou de importar e clicar no botão de executar que é o primeiro botão no dashboard.

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/project_on.jpeg) 

Por fim, com o projeto rodando no Spring, deve abrir o browser e digitar 'localhost:8080' e o sistema estará pronto para utilizar.

![](https://github.com/neudopb/Sistema-Aereo-Web/blob/master/Documentacao/Imagens/pagina_web.PNG)