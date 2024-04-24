# Rotten Potatoes

Por Eduardo Pereira Policarpo Ferreira <br>
Atividade de Engenharia de Software - UnB, 2024/01 <br>
Profa. Genaina Nunes Rodrigues

Este é um simples projeto em Ruby on Rails que visa replicar o discutido no capítulo 4 do livro *Engineering Software as a Service: An Agile Approach Using Cloud Computing, Second Edition, 2.0b7 - Armando Fox e David Patterson*, onde os autores utilizam como exemplo uma aplicação chamada "*Rotten Potatoes*", um site que lista filmes, para exemplificar o modelo de arquitetura de software MVC.

As especificações das entidades deste projeto são baseadas no livro, enquanto a implementação seguiu o exposto no [guia oficial de Rails](https://guides.rubyonrails.org/getting_started.html) para criação de um novo projeto do framework.

## MVC

Rails é um framework opinativo que utiliza uma abordagem de *convention over configuration*. Dessa forma, Rails adota um padrão de arquitetura de software chamado MVC - Model-View-Controller.

Esse padrão, de maneira simples, pensa em criar uma arquitetura onde o usuário da aplicação interage com Views, a parte visível do site, que indica a Controllers quais ações uma Model deve realizar.

Considerando que Ruby, a linguagem de programação de Rails, é orientada a objetos, podemos dizer que uma **model** é apenas uma classe que possui métodos para interagir com um banco de dados. Uma *controller* é outra classe, que, em Rails, herda de `ApplicationController`, cujos métodos resolvem as *requests* de uma rota da aplicação para um de seus métodos. Já uma *view* é um documento de marcação para renderizar informações para o usuário.

## Sobre Essa Aplicação

Desenvolvido com o padrão MVC que Rails utiliza, esse projeto de Rotten Potatoes usa operações CRUD simples para interagir com um banco de dados SQLite e apresentar informações sobre as entidades para o usuário.

A única model existente aqui é `Movie`, que possui os campos `title`, `rating`, `release_date` e `description`. Sua controller mapeia 3 páginas para ações CRUD - visualizar todas as instâncias da model, visualizar uma instância específica da model, editar/criar uma instância.