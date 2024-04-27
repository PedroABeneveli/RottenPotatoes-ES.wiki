Outra particularidade dessa aplicação se comparada com o guia do livro está no roteamento. Tanto no livro quanto nos slides, existem _helper methods_ de mesmo nome, porém com funções REST diferentes, como _show_ e _create_ (_get_ e _post_, respectivamente). 

Porém, ao tentar implementar as rotas dessa forma, no processo de inicialização  da aplicação era levantada uma exceção, que reclamava que não podia ter duas rotas com mesmo valor para o atributo :as, como por exemplo:

```
post '/movies' => 'movies#create', :as => 'movie'
get '/movies/:id' => 'movies#show', :as => 'movie'
```

Portanto, para selecionar esse problema, foi criado uma assinatura do _helper method_ distinta para cada rota:

![image](https://github.com/PedroABeneveli/RottenPotatoes-ES/assets/113529653/58784922-551e-4f05-9e49-5558ff0b7ed5)

Aparentemente isso não trouxe nenhum outro problema colateral, mas talvez isso seja a origem do erro por trás do Delete.