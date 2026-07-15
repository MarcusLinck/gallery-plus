# Gallery Plus

O Gallery Plus é um projeto fullstack para gerenciar uma galeria de fotos com organização por álbuns. A aplicação permite criar álbuns, adicionar fotos, fazer upload de imagens, buscar conteúdos e associar fotos a diferentes categorias.

## Para que serve este projeto

Este projeto foi criado para demonstrar um fluxo completo de desenvolvimento com:

- Frontend em React + Vite
- Backend em Fastify
- Upload de arquivos de imagem
- Persistência local de dados e imagens
- Organização de conteúdo por álbuns e busca de fotos

Ele funciona como uma pequena aplicação de galeria digital, útil para catalogar imagens e mantê-las organizadas de forma simples.

## Estrutura principal

- Frontend: aplicação React para visualização e interação com a galeria
- Backend: API REST para gerenciar álbuns, fotos e uploads
- Armazenamento: dados em data/db.json e imagens em data/images

## Como executar

1. Instale as dependências:

```bash
pnpm install
```

2. Inicie o backend em um terminal:

```bash
pnpm dev-server
```

3. Inicie o frontend em outro terminal:

```bash
pnpm dev
```

Depois disso, a aplicação frontend fica disponível no navegador e o backend roda na porta 5799.

## Rotas do backend

Base URL do backend:

```text
http://localhost:5799
```

### Saúde da API

- GET /health: verifica se o servidor está funcionando

### Álbuns

- GET /albums: lista todos os álbuns
- GET /albums/:id: busca um álbum pelo ID
- POST /albums: cria um novo álbum
- DELETE /albums/:id: remove um álbum

### Fotos

- GET /photos: lista fotos, com suporte opcional para filtro por álbum e busca por texto
- GET /photos/:id: busca uma foto pelo ID
- POST /photos: cria uma nova foto
- POST /photos/:id/image: faz upload de imagem para uma foto existente
- PATCH /photos/:id: atualiza os dados de uma foto
- DELETE /photos/:id: remove uma foto
- PUT /photos/:id/albums: adiciona ou remove associações de álbuns para uma foto

### Arquivos estáticos

- GET /images/:filename: serve imagens armazenadas localmente

## Observações

O backend usa o Fastify para expor uma API simples e o frontend consome essas rotas para realizar operações de cadastro, edição, upload e navegação na galeria.
