# Diretrizes para Agentes de IA

Este documento fornece diretrizes para agentes de IA que trabalham neste repositório.

## Estrutura do Projeto

O projeto é um monorepo com a seguinte estrutura:

*   `/backend`: Aplicação em Go.
*   `/frontend/prontuario-app`: Aplicação em Angular.

## Comandos Úteis

### Backend (Go)

*   **Executar testes:** `cd backend && go test ./...`
*   **Executar o servidor:** `cd backend && go run main.go`

### Frontend (Angular)

*   **Instalar dependências:** `cd frontend/prontuario-app && npm install`
*   **Executar testes:** `cd frontend/prontuario-app && npm test -- --watch=false --browsers=ChromeHeadless`
*   **Executar o servidor de desenvolvimento:** `cd frontend/prontuario-app && npm start`

## Convenções

*   **Commits:** Siga o padrão [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
*   **Código:** Mantenha o código limpo e bem documentado. Siga as convenções de estilo de cada linguagem (Go e TypeScript/Angular).
*   **LGPD e CFM:** Todas as alterações devem estar em conformidade com as diretrizes da LGPD e do CFM descritas no `README.md`.
