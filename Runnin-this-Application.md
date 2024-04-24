## Pré-Requisitos

Para rodar este projeto localmente, é necessário ter o seguinte:
- Ruby versão 2.7 ou maior;
- SQLite 3;
- Rails

Instruções para instalação dessas ferramentas podem ser lidas [no guia oficial Rails](https://guides.rubyonrails.org/getting_started.html#creating-a-new-rails-project-installing-rails).

## Clonando o Repositório

[Clone este repositório](https://docs.github.com/pt/repositories/creating-and-managing-repositories/cloning-a-repository) no seu computador:

```bash
git clone https://github.com/EdPPF/EdPPF-Rotten-Potatoes.git
```

## Configurando o Projeto

Com o repositório instalado localmente, rode o comando `bundle install` para instalar as dependências necessárias.

Depois, rode `rails db:seed` para popular o banco de dados com alguns filmes, de forma que a aplicação não esteja vazia.

## Rodando o Projeto

Para colocar a aplicação para funcionar, rode `rails server` e acesse [http://localhost:3000]. Se tudo estiver certo, você já poderá interagir com Rotten Potatoes!