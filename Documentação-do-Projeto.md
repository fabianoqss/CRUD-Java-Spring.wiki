# 📘 Explicação dos Componentes do Projeto

Este documento tem como objetivo descrever **por que** e **como** cada componente, anotação e entidade foi utilizada no projeto.

## 🧩 Entidades

Nesse Projeto Irei ter 2 Entidades , que irão servir para a minha persitência dos meus Dados.
- Classe Produto.
- Classe MovimentoEstoque.


## Relacionamentos das duas Classes

- Eu Tenho uma relação Muitos para muitos entre Produto e MovimentoEstoque.
- A partir disso , eu preciso criar uma classe de Associação entre as 2 tabelas, pois elas tem dados adicionais como : Quantidade Movimentada, Valor Unitário no Movimento, Data da movimentação e o Tipo de sua movimentação, desta forma Ligamos Produto e MovimentoEstoque que guarda os dados adicionais.
- Também preciso criar a classe ItemMovimentoPK , porque ela é a chave primária Composta da Entidade ItemMovimento, e a partir disso eu preciso do ID do produto e do ID do MovimentoEstoque.

### O que são esses Dados Adicionais ?
- Basicamente dados em que , não pertecem a uma entidade específica , por exemplo o valor da Venda do Produto , que também  pertence a minha movimentação.

