# Cadastro de usuários · React

Aplicação de estudo para cadastrar, consultar, editar e excluir usuários. O formulário trabalha com nome e e-mail e faz chamadas HTTP com Axios.

| Rota | Tela |
| --- | --- |
| `/` | Página inicial |
| `/cadastro` | Novo cadastro |
| `/users` | Consulta e manutenção de usuários |

## Ambiente local

Use um ambiente isolado compatível com as versões do [frontend](./package.json) e do [JSON Server](./backend/package.json). A API local expõe a coleção `/user` na porta 3001.

1. Crie uma cópia de trabalho sem dados reais. Nessa cópia, inicialize `backend/bd.json` com `{"user":[]}`.
2. Na pasta `backend`, instale as dependências com `npm install` e rode `npm start`.
3. Na raiz, instale as dependências do frontend e rode `npm start`. O endereço padrão da coleção é `http://localhost:3001/user`. Para alterar, defina `REACT_APP_USERS_URL` antes de iniciar o frontend.

## Conferência manual

Cadastre Ana com `ana@example.com`, confira a inclusão em `/users`, altere o nome e recarregue a página. Exclua o cadastro fictício e confirme que ele saiu da lista.

A interface usa React Router e Bootstrap. As rotas estão em [Routes.jsx](./src/main/Routes.jsx).
