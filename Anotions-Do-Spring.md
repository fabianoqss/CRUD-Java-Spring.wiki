## Para que Serve cada Anotation do Spring ?

- O Spring ele funciona na forma de Anotation , cada classe irá sempre ter sua Anotation específica.

@Entity -> Como minhas entidades servem para persistência de dados , minhas entidades irão ter a anotation Entity.
@Table -> Da mesma forma em minhas entidades usaremos a Table para criar nossa tabela no Banco de Dados.

@Id -> precisamos de um ID para cada registro específico no Banco de Dados.
@GeneratedValue(strategy = GenerationType.IDENTITY) -> Isso quer dizer que iremos gerar o valor automaticamente no Banco , ou Seja o banco irá cuidar de gerar o próprio ID.

## Relacionamentos 

- Nos relacionamentos , iremos ter cada tipo de Anotation específica.
- Pode ser : 
- @ManytoMany (Muitos para muitos).
- @ManyToOne (Muitos para um).
- @OneToMany (Um para muitos).

-> Além do Uso do @MappedBY( Esse MappedBY, sempre será mapeado pelo não dono da Relação, Ex: Produtos e Categorias. A Categoria não pode existir sem o produto , então quem irá usar vai ser o MappedBY irá ser o Categoria , pois ela não é dona do relacionamento). 
