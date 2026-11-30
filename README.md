# API de tarefas · Node.js

Desafio de CRUD em Node.js usando o servidor HTTP nativo e armazenamento em arquivo. O código atual expõe as operações de cadastro e listagem.

| Rota implementada | Uso |
| --- | --- |
| `GET /tasks` | Lista tarefas. |
| `POST /tasks` | Recebe `title` e `description` em JSON. |

Edição, exclusão, alternância de conclusão e importação do CSV fazem parte do escopo original do desafio. [data.csv](data.csv) é a amostra de dados.

## Executar localmente

```bash
npm ci
npm run dev
```

Em outro terminal:

```bash
curl -X POST http://localhost:3333/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Revisar documentação","description":"Conferir exemplos da API"}'
curl http://localhost:3333/tasks
```

[Servidor](src/server.js) · [Rotas](src/routes.js) · [Persistência](src/database.js)
