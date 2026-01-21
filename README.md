Vue Advanced Search Bar (Estudo de computed)

Este projeto é um estudo em Vue 3 usando TypeScript e Vite, criado para aprender a controlar a exibição de um componente com computed e v-model. O objetivo principal é mostrar e ocultar uma barra de pesquisa avançada a partir de um botão, permitindo prática com props, emits e binding reativo.

Funcionalidades

Botão que abre a barra de pesquisa.

Barra de pesquisa com múltiplos campos de input.

Controle de exibição via v-model e computed.

Fechamento do componente via botão "X" dentro da barra.

Observação de mudanças de estado usando watch.

Tecnologias

Vue 3

TypeScript

Vite

HTML e CSS simples para layout do componente

Estrutura do Projeto
src/
 ├─ components/
 │   └─ BarraAvancada.vue    # Componente da barra de pesquisa
 ├─ App.vue                  # Componente principal
 └─ main.ts                  # Ponto de entrada do Vite

Como Rodar

Clonar o projeto

git clone https://github.com/seu-usuario/vue-advanced-search-bar.git
cd vue-advanced-search-bar


Instalar dependências

npm install


Rodar o servidor de desenvolvimento

npm run dev


Abra o navegador em http://localhost:5173 (ou a porta indicada no terminal) para ver o projeto funcionando.

Observações

Este projeto é apenas para estudo de reatividade no Vue e uso de computed.

Não possui backend nem persistência de dados.

Ideal para quem quer praticar comunicação entre componentes e manipulação de estado.

Licença

MIT License – Livre para uso e estudo.