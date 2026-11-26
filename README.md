 # Teste prático MERX Energia - TI 2026

## **Proposta**

A proposta desse teste é consumir a [PokéAPI](https://pokeapi.co/docs/v2) e construir um website que permita a visualização dos Pokémon retornados por ela.

## **Descrição**

- No link acima você terá acesso à documentação da API. Ela é pública e não exige cadastro nem chave de acesso.
- Utilize somente a API REST da PokéAPI (não utilize a API GraphQL).
- Através disso, será possível avaliar a sua capacidade em manipular o DOM e consumir dados de uma API externa, esse é um desafio exclusivamente de Frontend.
- O foco da avaliação do teste será em **construir uma interface simples e intuitiva para o usuário** com as funcionalidades solicitadas bem implementadas.
- Tenha atenção aos **mínimos detalhes** que possam ser implementados.
- Garanta que as funcionalidades solicitadas foram entregues por completo.
- Os itens que serão avaliados serão **UI/UX**, consumo da API, tratamento de dados, **implementação das funcionalidades**, qualidade de código e **documentação**.

## **Funcionalidades**

- Criar uma página que liste os Pokémon com, no mínimo, imagem, nome, número e tipos, com paginação.
- Criar uma página ou modal que mostre os detalhes de cada Pokémon selecionado, incluindo a descrição da espécie e a cadeia de evolução.
- Implementar um search input que permita a busca por nome ou número.
- Implementar um filtro por tipo, que funcione em conjunto com a busca e a paginação (ex.: buscar "pikachu" com o filtro "fire" ativo não deve retornar resultado).
- Tratar os estados de carregamento, nenhum resultado encontrado e erro.
- A interface deve ser utilizável em celular e desktop.

## **Diferenciais (opcionais)**

- Busca parcial por nome (ex.: "char" encontra Charmander, Charmeleon e Charizard).
- Debounce na busca.
- Busca, filtro e página mantidos na URL.
- Lista de favoritos persistida no navegador.
- Filtro por geração.
- Testes automatizados.
- Cuidados de acessibilidade.
- Histórico de commits organizado.

## **Tecnologias**

- Typescript;
- React (é recomendado utilizar NextJS, mas pode ser outro framework React de sua preferência);
- Qualquer framework/biblioteca de estilização que você preferir.

## **Requisitos**

- É fundamental que seja feito deploy do projeto final, **a não realização do deploy implicará na imediata desclassificação do candidato**.
- Também é obrigatório a entrega da documentação do projeto. Faça um README organizado com os principais pontos abaixo:
  1.  Tecnologias utilizadas,
  2.  Passo a passo para instalação e execução do projeto em uma máquina local,
  3.  Explicação/apresentação das funcionalidades implementadas,
  4.  Decisões que você tomou e dificuldades que encontrou,
  5.  Link do deploy do projeto.
- **A entrega deverá ser apenas o link do repositório público no Github** (você pode manter ele privado durante a vigência do prazo e mudar a visibilidade para público próximo do final do prazo).
- O teste deve ser entregue por email, respondendo o email de envio do teste.
- Após enviar o link do repositório, é possível realizar commits até o final do prazo de entrega. Commits realizados após o prazo serão desconsiderados.
- Você pode usar qualquer material de consulta, inclusive ferramentas de IA, mas precisa entender e saber explicar todo o código entregue.

### **Prazo limite para envio do repositório - 30/11/2026 às 23:59h. Boa Sorte!**
