# Lab de Testes de API - DummyJSON

Este repositório é um laboratório de prática de **Engenharia de QA**, focado em testes de contrato e validação de fluxos CRUD (Create, Read, Update, Delete) em APIs REST.

## 🎯 Objetivo
O propósito deste projeto é demonstrar a capacidade de:
* Mapear endpoints de uma API pública.
* Desenvolver cenários de teste (positivos e negativos).
* Estruturar documentação técnica (Test Plan).
* Versionar artefatos de automação e configuração de ambiente.

## 🛠 Tecnologias Utilizadas
* **Postman:** Ferramenta para exploração, execução e validação de requisições HTTP.
* **Git/GitHub:** Versionamento e gestão do projeto.
* **VS Code:** Editor para documentação e organização do código.

## 📋 Cenários de Teste (CRUD)
| ID | Cenário | Método | Status |
|:---|:---|:---:|:---:|
| CT-002 | Buscar produto por ID (Sucesso) | GET | ✅ |
| CT-002.1 | Buscar produto inexistente (404) | GET | ✅ |
| CT-003 | Criar novo produto | POST | ✅ |
| CT-004 | Atualizar produto (PATCH) | PATCH | ✅ |
| CT-005 | Remover produto | DELETE | ✅ |

## 🚀 Como executar este projeto
1. **Clone este repositório:**
   `git clone https://github.com/Andre-Goncalves89/dummyjson-api-testing`
2. **Importe no Postman:**
   - Importe o arquivo `collection-dummyJSON.json` na aba *Collections*.
   - Importe o arquivo `DummyJSON - DEV.postman_environment.json` na aba *Environments*.
3. **Configure o Ambiente:**
   - Selecione o ambiente `DummyJSON - DEV` no seletor do Postman (canto superior direito).
4. **Execute:**
   - Você pode rodar as requisições individualmente ou usar o *Collection Runner* para executar toda a suíte.

---
*Projeto desenvolvido por André Gonçalves.*