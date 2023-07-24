Replicado de: https://www.alura.com.br/artigos/angular-como-funciona-um-componente?gclid=Cj0KCQjwwvilBhCFARIsADvYi7LrZmwZ9f5ts8SsM2mQxE6UnHvPAeF0pR1LMEWHJgQbheiLQWNlcCQaAjrXEALw_wcB


Componentização é algo útil pois permite a reutilização de trechos de código, isolamento de contexto, diminuição de tags das páginas, melhor leitura do código e padronização do projeto. Frameworks como, [React](https://www.alura.com.br/artigos/react-js) e Vue utilizam esse método na construção de aplicações. Mas hoje você verá como isso se aplica no Angular.

Segundo a documentação do Angular, o componente é o principal bloco de construção para aplicativos, e é composto por um template, um estilo e uma classe. É no template que encontraremos toda a estrutura HTML, a árvore DOM do componente. Já o estilo é onde será feita a estilização, e a classe onde é definido o comportamento e a lógica feita em Typescript.

Para configurar um componente, no arquivo TS é passado o decorador @Component, importado da lib ‘@angular/core’. Esse decorador é um método que recebe um objeto com os metadados como parâmetro. É criado um seletor, que será usado como tag HTML em outro template, o template passando o caminho do arquivo HTML, mas pode ser passado inline, e o arquivo de folha de estilo ou, assim como o template, passado inline.


``import { Component } from '@angular/core';`

`@Component({`
  `selector: 'app-root',`
  `templateUrl: './app.component.html',`
  `styleUrls: ['./app.component.css']`
`})`
`export class AppComponent {`
  `title = 'sobre-componente';`
`}``


