Começando a instalação 
O mais importante agora é instalar a ferramenta que o Angular disponibiliza para acelerar o processo de desenvolvimento: o Angular CLI. 

Para instalar o Angular CLI é bem simples, basta abrir um prompt de comando (CMD) e executar o comando abaixo:

`npm install -g @angular/cli`

Após alguns minutos a ferramenta de linha de comando do Angular estará pronta para ser usada.

O comando mais importante do Angular CLI

` ng new hello-world`

Por que esse comando é tão importante? É por ele que tudo começa! 

Qualquer projeto que usa Angular como base de um jeito ou de outro, usará esse comando. E o melhor é que podemos fazer várias coisas com esse comando principal.




Comandos matadores com o Angular CLI
Agora vamos ver comandos matadores para usar com o ng new hello-world no Angular CLI.

–routing
`ng new hello-world --routing`
Esse comando “parametrozinho” a mais que você coloca na linha de comando, já cria um arquivo de rotas. Dá pra ter uma ideia de como padronizar a nomenclatura e estrutura de arquivos de rotas que você irá desenvolver para a sua aplicação.

–prefix
`ng new hello-world --prefix lib`
Todo projeto Angular tem como prefixo padrão a palavra ‘app’. Se você criar qualquer coisa no Angular na mão e não configurar o prefixo, o validador de códigos irá dizer que você não está seguindo o padrão de codificação. 

O comando acima é muito interessante quando você está trabalhando em alguma biblioteca. Utilizar o prefixo padrão ‘app’ em uma biblioteca, deixa tudo muito genérico, e pra quem utiliza fica confuso a mistura de funcionalidade com biblioteca.

–style
`ng new hello-world --style scss`
Uma das grandes vantagens do Angular é poder escolher como você vai usar o CSS. Pode usar ele puro e com outros preprocessadores. A ideia do parâmetro –style é poder configurar já na criação do projeto qual “tipo” de CSS você vai poder utilizar. Alguém aí gosta de trabalhar com SCSS? Deixa nos comentários! 

–skip-git
`ng new hello-world --skip-git=true`
Se por motivos de necessidade (ou insanidade) o projeto não utilizar GIT para controle de fontes, é possível pular a inicialização do repositório GIT:) Aí é um arquivo a menos pra você pensar na cagada que está fazendo escolhendo outra ferramenta pra controle de fontes.

–skip-install
`ng new hello-world --skip-install=true`
Uma sugestão muito prática pra testar todos esses comandos de criação é utilizar o comando “–skip-install”. Com isso, é possível testar vários comandos, ver estrutura dos projetos em menos tempo, pois a máquina só vai se encarregar de criar os arquivos do projeto e não vai instalar todos aqueles pacotes pesados de JavaScript que o Angular precisa pra funcionar.‍

–verbose
`ng new hello-world --verbose=true`
Mas se por algum motivo um comando simplesmente dá um erro maluco (bastante raro), o comando –verbose ajuda a enxergar onde está o projeto, ou seja, dar um log mais detalhado da criação do projeto.

–minimal
`ng new hello-world --minimal=true`
Algumas vezes a intenção é testar alguma super hiper mini MINI implementação. Por padrão a criação de um projeto Angular, cria e instala um monte de script relacionado a testes, que não é necessário para essas provas de conceitos rápidos. O papel desse comando é agilizar a criação do projeto.‍ Simples assim!


# Como colocar um projeto Angular no GitHub Pages

No seu terminal digite:
`$npm run build`

esse comando irá criar uma pasta "docs".

Agora precisamos subir as alterações com os seguintes comandos no terminal:
`$git add .`
`$git commit -m "colocando o projeto no GitPages"`
`$git push`

Últimos passos.

entre no seu projeto no GitHub.
entre em configurações

![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/c55da248-0ab0-4fcb-8085-17a71791d969)

vá em pages

![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/a87a7ef5-795b-4a65-b65e-23085fd98fe4)

vá em select folder > docs

![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/a4b35310-b178-4e4a-94f2-5ace4d73b25f)

o código para buildar será esse:

`$ng build --base-href /nome-do-seu-projeto`/



