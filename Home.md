RottenPotatoes é uma aplicação que permite que o usuário veja filmes cadastrados no banco de dados, adicione filmes novos, verifique suas informações, edite elas e apague filmes. A seguir temos uma foto da página inicial do RottenPotatoes.

![image](https://github.com/PedroABeneveli/RottenPotatoes-ES/assets/113529653/9fd63d1e-5466-4a2c-ab58-4d0d92c5a9ab)

Essa aplicação foi desenvolvida pelo aluno Pedro Avila Beneveli, de matrícula 221001972, que está cursando o curso de Bacharelado em Ciência da Computação. A framework utilizada é _Ruby on Rails_ (versão 7.1.3.2), utilizando como linguagem o Ruby 2.7.8. Além disso, foi utilizada a IDE RubyMine para auxiliar na implementação do código.

Durante o desenvolvimento, foi utilizado recursos do RubyMine para executar a aplicação em ambiente de desenvolvimento, facilitando e acelerando a visualização de mudanças feitas no código.

Como guia para o desenvolvimento dessa aplicação, seguiu-se os slides disponibilizados no Aprender3 e o capítulo 4 do seguinte livro, escrito por Armando Fox e David Patterson:

```Engineering Software as a Service: An Agile Approach Using Cloud Computing Second Edition, 2.0b7```

Infelizmente, nem todas as funcionalidades dos filmes está funcionando:
* A primeira funcionalidade com problema é a de deletar um filme do banco de dados. O motivo do problema não foi identificado até agora, mas acredito que o motivo está na forma que está feita a chamada dos métodos _helper_, algum problema obscuro de roteamento, ou algum problema na própria implementação do método _helper_, já que quando apertamos no botão de deletar a aplicação simplesmente te leva de volta a tela de dados do filme, sem fazer nenhuma alteração no banco de dados.
* A segunda funcionalidade com problema é a de atualização de dados de filmes. O problema tem como base o fato de que, na versão de rails utilizada, o método ```update_attributes(hash)``` está depreciado. Foram feitas diversas tentativas para achar alternativas para esse método, como tentar utilizar o método ```update_attribute(attribute, value)``` com cada elemento da hash enviada pela view, mas, infelizmente, não funcionou, como outras alternativas.

Fora isso, aparentemente as outras funcionalidades estão funcionando corretamente, então divirta-se!
