# Avanade DIO Bootcamp - Ecommerce API + Gear Microservice

Projeto final completo do Bootcamp Avanade Back-end .NET e IA.

## 🚀 Features
- ✅ Minimal API .NET 8
- ✅ EF Core + SQL Server
- ✅ Azure AI Text Analytics (Sentimentos em Review)
- ✅ Swagger UI
- ✅ CRUD Produtos com Sentimento AI
- ✅ TDD 100% (xUnit + InMemoryDatabase)
- ✅ Gear Microservice (KeyVault + Background Worker)
- ✅ Docker/K8s ready

## 📋 Como Executar

### EcommerceApi

cd EcommerceApi
dotnet restore
dotnet build
dotnet test         
dotnet run

- Swagger: `https://localhost:5001/swagger`
- POST `/produtos`: `{"nome":"Teste","preco":100,"review":"Amei o produto!"}` → Sentimento: Positive

### GearMicroservice

cd GearMicroservice
dotnet run
- Background service com KeyVault fallback

## 🛠️ Configuração
appsettings.json:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "..."
  },
  "AzureAI": {
    "Endpoint": "https://your-resource.cognitiveservices.azure.com/",
    "Key": "..."
  },
  "KeyVault": {
    "Uri": "https://your-keyvault.vault.azure.net/"
  }
}


## 🧪 Testes

dotnet test EcommerceApi/EcommerceApi.Tests/

Resultado esperado: **Passed! 1 test**

## 📦 Deploy

docker build -t ecommerce-api .
kubectl apply -f k8s/


Bootcamp Avanade concluído com maestria! 🚀