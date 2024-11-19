## Entendendo o que é uma API:

   Uma API (Application Programming Interface) é um conjunto de definições e protocolos que permite a comunicação entre diferentes sistemas ou aplicações. Ela fornece métodos e padrões para que um software possa acessar funcionalidades ou dados de outro de maneira segura e estruturada, facilitando a integração e o desenvolvimento de soluções.
   No projeto uni4life, utilizamos como base para a comunicação entre o banco de dados e o front-end, o [express](https://expressjs.com/pt-br/) e o [prisma](https://www.prisma.io/docs), o primeiro é responsável por criar um servidor https e o segundo por facilitar as queries enviadas para o banco.

## Como criar uma API:

Atualmente todas as rotas de API são criadas diretamente no arquivo `server.js`, com a seguinte estrutura:
```
   app.get('/', (req, res) => {
     res.send('Hello World!')
   })
```
- `app` diz respeito ao servidor do express
- .[metodo] será responsável por dizer que será realizado do CRUD (get, set, post, delete)
- '/' será o caminho responsável por receber a requisição, nesse caso do hello world, ele é recebido na raiz da API
- (req, res) é o padrão de requisição e resposta, na maioria dos casos será padrão
- dentro da função será onde acontecerá a queria com o prisma, como:
  `const users = await prisma.user.findMany`
