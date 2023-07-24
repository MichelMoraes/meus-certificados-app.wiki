Replicado de: https://www.alura.com.br/artigos/angular-como-funciona-um-componente?gclid=Cj0KCQjwwvilBhCFARIsADvYi7LrZmwZ9f5ts8SsM2mQxE6UnHvPAeF0pR1LMEWHJgQbheiLQWNlcCQaAjrXEALw_wcB


Componente é uma parte da composição de um todo, algo que compõe ou ajuda na composição de algo, por exemplo um baterista de uma banda. Já no desenvolvimento de softwares, é descrito como uma unidade de uma aplicação que junta de outras unidades fazem parte de um sistema maior. E a construção de vários componentes é chamado de componentização.

A componentização é algo útil pois permite a reutilização de trechos de código, isolamento de contexto, diminuição de tags das páginas, melhor leitura do código e padronização do projeto. Frameworks como, React e Vue utilizam esse método na construção de aplicações. Mas hoje você verá como isso se aplica no Angular.

Segundo a documentação do Angular, o componente é o principal bloco de construção para aplicativos, e é composto por um template, um estilo e uma classe. É no template que encontraremos toda a estrutura HTML, a árvore DOM do componente. Já o estilo é onde será feita a estilização, e a classe onde é definido o comportamento e a lógica feita em Typescript.

Para configurar um componente, no arquivo TS é passado o decorador @Component, importado da lib @angular/core. Esse decorador é um método que recebe um objeto com os metadados como parâmetro. É criado um seletor, que será usado como tag HTML em outro template, o template passando o caminho do arquivo HTML, mas pode ser passado inline, e o arquivo de folha de estilo ou, assim como o template, passado inline.


<pre><code>import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'sobre-componente';
}</code></pre>




Também temos a classe onde adicionamos propriedades e comportamentos ao componente.

Para ficar mais claro, crie uma nova aplicação com o Angular CLI, ng new sobre-componente. Não precisa de App Routing e o estilo fica à sua escolha. Com o projeto criado, serão gerados vários arquivos, dentre eles uma pasta chamada app. Nesta pasta estão os arquivos do AppComponent, principal componente da aplicação. É por meio do seletor deste componente que é passado para o index.html que toda aplicação vai poder ser vista pelo usuário.



<pre><code><!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Sobre Componente</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <!-- Tag AppComponent -->
  <app-root></app-root>
</body>
</html></code></pre>



Com auxílio do Angular CLI, crie um novo componente usando o comando ng generate component botao ou usando abreviação ng g c botao, e veja o que acontece. Abaixo podemos ver o que o comando realizou. Os arquivos HTML, CSS e Typescript gerados e uma modificação no AppModule, no caso a declaração do novo componente.



<pre><code>$ ng g c components/botao
CREATE src/app/components/botao/botao.component.html (20 bytes)
CREATE src/app/components/botao/botao.component.spec.ts (619 bytes)
CREATE src/app/components/botao/botao.component.ts (271 bytes)     
CREATE src/app/components/botao/botao.component.css (0 bytes)      
UPDATE src/app/app.module.ts (553 bytes)</code></pre>


Após ser criado, o arquivo TS do BotaoComponent é bem parecido com a do AppComponent.

<pre><code>import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-botao',
  templateUrl: './botao.component.html',
  styleUrls: ['./botao.component.css']
})
export class BotaoComponent implements OnInit {

  constructor() { }

  ngOnInit(): void {
  }

}</code></pre>

Todo componente precisa ser declarado em um módulo para poder ser utilizado na aplicação.



<pre><code>import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';
import { BotaoComponent } from './botao/botao.component';

@NgModule({
  declarations: [
    AppComponent,
    BotaoComponent,
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }</code></pre>



Para utilizar o componente botão que você criou, use o seletor 'app-botao', e insira no template do AppComponent.


<pre><code><header >
  <div class="container">
   <h4>
     Component Botão - Alura
   </h4>
  </div>
</header>
<section class="container">
  <app-botao></app-botao>
</section></code></pre>


E com um pouco de estilização o resultado é esse:

![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/e47b2c87-8582-45b7-8893-02d6c6099875)


E esse componente pode ser reutilizado várias vezes.

![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/c38248e0-d884-4623-8598-e7312a5c22b1)


<pre><code><header >
  <div class="container">
   <h4>
     Componentes com Angular
   </h4>
  </div>
</header>
<section class="container">
  <app-botao></app-botao>
  <app-botao></app-botao>
  <app-botao></app-botao>
  <app-botao></app-botao>
</section></code></pre>

Quando criamos um componente, o objetivo é fazer com que ele possa ser reutilizado em outras partes do código, para isso é necessário deixar esse botão o mais flexível possível. Para isso, vamos usar o decorator @Input(), que permite a entrada de dados do componente pai.


<pre><code>export class BotaoComponent {
  @Input() btnConfigs: any;

  constructor() { }
}</code></pre>


Agora no componente pai, no caso o AppComponent, vamos criar objetos contendo um título para o botão e um estilo.



<pre><code>export class AppComponent {
  title = 'sobre-componente';

  primary = {
      titulo: 'Editar',
      styles: { backgroundColor: '#007bff' }
  };

  secondary = {
    titulo: 'Desabilitado',
    styles: { backgroundColor: '#6c757d' }
  };

  success = {
    titulo: 'Salvar',
    styles: { backgroundColor: '#28a745' },
  };

  danger = {
    titulo: 'Deletar',
    styles: { backgroundColor: '#dc3545' }
  };
}</code></pre>



Com as propriedades prontas, vamos até o template onde criamos os botões e criar um atributo property binding onde o btnConfigs vai receber o objeto que criamos no AppComponent.

<pre><code><section class="container">
  <app-botao [btnConfigs]="primary"></app-botao>
  <app-botao [btnConfigs]="secondary"></app-botao>
  <app-botao [btnConfigs]="success"></app-botao>
  <app-botao [btnConfigs]="danger"></app-botao>
</section></code></pre>



![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/f6e04d56-03d7-4f5e-ae1c-e494b7c55dc1)


Com as configurações chegando no BotaoComponent, podemos usá-las na estrutura do botão, colocando o estilo e o título. No HTML, vamos usar o property binding no ngStyle para receber o valor da propriedade que recebemos pelo @Input() e fazer uma interpolação para o título. E já vamos criar um evento de click para chamar o método alert.


<pre><code><button
  class="button"
  [ngStyle]="btnConfigs.styles"
  (click)="alert()" >
  {{btnConfigs.titulo}}
</button></code></pre>

O evento alert vai mostrar uma mensagem com o título do botão.

<pre><code>export class BotaoComponent {
  @Input() btnConfigs: any;

  constructor() { }
  alert() {
    alert(this.btnConfigs.titulo);
  }
}</code></pre>

E esse será o resultado.

![image](https://github.com/MichelMoraes/meus-certificados-app/assets/13774108/6aafb4c9-a74a-46e3-a22a-4959bce7d7be)



Conclusão
O componente é uma das partes mais importantes de uma aplicação Angular, eles são os elementos que possibilitam criar funcionalidades da view. Conhecemos como criá-los e como são estruturados. Vimos também como utilizá-los, deixando a responsabilidade de estilização e título para o componente pai, e como adicionar um evento simples. Espero que a partir daqui você consiga explorar cada vez mais o universo Angular.

Quer utilizar esse código para explorar o que aprendeu? Clica "aqui":https://github.com/alura-cursos/sobre-componente/archive/refs/heads/main.zippara baixar o projeto e mergulhar ainda mais no mundo do Angular!
