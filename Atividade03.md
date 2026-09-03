PESQUISA I
A)
 - O que significa garantir a integridade dos dados em um banco de dados?
 Significa ter certeza que todos os elementos de entidades no banco aderem todos os requisitos para utilização integral, no sentido de evitar casos inadequados, como variáveis necassárias não
poderem ser vazias ou certos elementos inteiros não aceitar valores irreais como métricas negativas. Ou seja, significa evitar entrar, tratar e entregar dados que são lixo.


B)
 - O que ela procura garantir?
 Que todas as entidades sejam únicas e acessáveis sempre.

 - Qual é a relação entre integridade de entidade e chave primária (PK)?
A integridade garante que todas as entidades possuam uma PK única e não vazia.

 - Uma chave primária pode possuir valores repetidos?
Não, pois a PK representa uma entidade em sua unicidade, caso representasse uma repetição todas as entidades repetidas seriam acessadas sempre.

 - Uma chave primária pode ser nula?
Não, pois uma entidade com PK nula torna-se inacessível.

 - O que poderia acontecer se essas regras não fossem respeitadas?
As entidades estariam num caos de inacessibilidade, tanto por encontrar várias de uma vez ou não encontrar nenhuma.

C)
 - O que ela procura garantir?
 - Qual é sua relação com a chave estrangeira (FK)?
 - Uma FK pode referenciar um registro inexistente?
 - O que significa um registro órfão?
 - O que pode acontecer ao excluir um registro que está sendo referenciado por outra tabela?
