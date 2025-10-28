# FlixDIO - Catálogo de Filmes com Azure Functions
Microsserviço Serverless desenvolvido durante o [bootcamp AZ-204](https://web.dio.me/track/microsoft-certification-challenge-4-az-204) da DIO.me para gerenciamento de um catálogo de filmes usando Azure Functions.

## 📋 Sobre o Projeto

API REST desenvolvida com Azure Functions que permite gerenciar um catálogo de filmes na nuvem, incluindo o armazenamento de metadados no Cosmos DB e arquivos de mídia (miniaturas e vídeos) no Azure Storage.

## 🛠️ Tecnologias Utilizadas

- .NET 8.0
- Azure Functions v4
- C#
- Azure Cosmos DB
- Azure Blob Storage
- Azure Functions Core Tools

## ☁️ Recursos Azure Necessários

1. Azure Cosmos DB:
   - Database: `flixdiodb`
   - Container: `movies` (partition key: `/id`)

2. Azure Storage Account:
   - Containers: `thumb` e `video`
   - Nível de acesso: "Container (acesso anônimo de leitura)"

## 🚀 Como Executar

1. Pré-requisitos:
   - .NET 8.0 SDK
   - Visual Studio Code ou Visual Studio 2022
   - Azure Functions Core Tools
   - Conta Azure com recursos criados

2. Clone o repositório:
```bash
git clone https://github.com/cleberoliveira/flixDIO
```

3. Configure o ambiente:
   - Copie `local.settings.json.example` para `local.settings.json`
   - Atualize as configurações:
```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "SUA_CONNECTION_STRING_STORAGE",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "CosmosDBConnection": "SUA_CONNECTION_STRING_COSMOS_DB",
    "DatabaseName": "flixdiodb"
  }
}
```

4. Execute localmente:
```bash
dotnet restore
dotnet build
func start
```

## 📌 Endpoints

### Listar Filmes
```http
GET http://localhost:7071/api/movies
```

### Obter Detalhes do Filme
```http
GET http://localhost:7071/api/movieDetail?id={movieId}
```

### Adicionar Novo Filme
```http
POST http://localhost:7071/api/movie
Content-Type: application/json

{
  "title": "Nome do Filme",
  "year": "2023",
  "video": "url-do-video",
  "thumb": "url-da-miniatura"
}
```

### Upload de Arquivos
```http
POST http://localhost:7071/api/dataStorage
Content-Type: multipart/form-data
file-type: thumb ou video

file: [arquivo]
```
