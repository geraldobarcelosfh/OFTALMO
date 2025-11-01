# Prontuário Oftalmológico

Este é um projeto para a criação de um prontuário eletrônico para uma clínica oftalmológica, com backend em Go e frontend em Angular, seguindo as normas da LGPD e do CFM.

## Tecnologias Utilizadas

*   **Backend:** [Go](https://golang.org/)
*   **Frontend:** [Angular](https://angular.io/)

## Estrutura do Projeto

O projeto está organizado em um monorepo com as seguintes pastas:

*   `/backend`: Contém a aplicação em Go.
*   `/frontend`: Contém a aplicação em Angular.

## Como Executar o Projeto

### Pré-requisitos

*   [Go](https://golang.org/doc/install) (versão 1.18 ou superior)
*   [Node.js](https://nodejs.org/en/download/) e [npm](https://www.npmjs.com/get-npm)
*   [Angular CLI](https://angular.io/cli)

### Backend

1.  **Navegue até a pasta do backend:**
    ```bash
    cd backend
    ```

2.  **Execute o servidor:**
    ```bash
    go run main.go
    ```

    O servidor estará rodando em `http://localhost:8080`.

### Frontend

1.  **Navegue até a pasta do frontend:**
    ```bash
    cd frontend/prontuario-app
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    ```

3.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm start
    ```

    A aplicação estará disponível em `http://localhost:4200`.

## Considerações sobre LGPD e CFM

O desenvolvimento deste projeto deve seguir rigorosamente as normas da Lei Geral de Proteção de Dados (LGPD) e as resoluções do Conselho Federal de Medicina (CFM) para garantir a segurança, privacidade e confidencialidade das informações dos pacientes.

### LGPD (Lei Geral de Proteção de Dados - Lei nº 13.709/2018)

- **Consentimento:** O paciente deve consentir de forma explícita com a coleta e tratamento de seus dados.
- **Finalidade:** Os dados coletados devem ter uma finalidade específica e informada ao paciente.
- **Segurança:** Implementar medidas de segurança para proteger os dados contra acessos não autorizados.
- **Direitos do Titular:** Garantir que o paciente possa acessar, corrigir e eliminar seus dados.
- **Minimização de Dados:** Coletar apenas os dados estritamente necessários.

### CFM (Conselho Federal de Medicina)

- **Resolução CFM nº 1.821/2007:** Aprova as normas técnicas para a digitalização e uso de sistemas informatizados para a guarda e manuseio dos prontuários de pacientes.
- **Nível de Garantia de Segurança 2 (NGS2):** O prontuário eletrônico deve utilizar certificados digitais padrão ICP-Brasil para assinatura digital.
- **Confidencialidade:** O sistema deve garantir o sigilo das informações do paciente.
- **Autenticação:** O acesso ao sistema deve ser controlado por senhas e/ou biometria, com perfis de acesso distintos para médicos e secretárias.
- **Auditoria:** O sistema deve registrar todas as ações realizadas pelos usuários (quem, quando, o quê).

Estas são apenas as diretrizes iniciais. É fundamental um estudo aprofundado da legislação e das normas para garantir a conformidade total do projeto.
