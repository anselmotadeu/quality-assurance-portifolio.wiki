# Guia do Cypress

O Cypress é uma ferramenta poderosa para automação de testes de ponta a ponta, permitindo que desenvolvedores e QAs validem a funcionalidade de aplicações web de forma rápida e eficiente. Nesta documentação, exploraremos boas práticas, exemplos de códigos para diferentes tipos de testes, e integrações com pipelines de CI/CD. Vamos também referenciar a documentação oficial do Cypress para consultas adicionais.

## O que é o Cypress?

O Cypress é uma ferramenta de automação de testes focada em aplicações web. Ele permite a criação de testes de ponta a ponta, testes de integração, testes de API e até testes de componentes. Uma das maiores vantagens do Cypress é sua facilidade de uso e sua integração direta com o JavaScript, a linguagem principal utilizada no desenvolvimento web moderno.

### Características Principais

- **Facilidade de Uso**: Interface intuitiva e fácil de configurar.
- **Execução Rápida**: Testes rápidos e confiáveis que oferecem feedback imediato.
- **Depuração Eficiente**: Ferramentas robustas de depuração integradas ao navegador.
- **Suporte ao JavaScript**: Embora o Cypress suporte outras linguagens, o JavaScript oferece a melhor integração e facilidade de uso com a ferramenta.

Para mais detalhes sobre o Cypress, visite a [Documentação Oficial do Cypress](https://docs.cypress.io).

## Boas Práticas com Cypress

### 1. **Organização dos Testes**

- **Estrutura de Pastas**: Organize seus testes em pastas lógicas, como `integration/`, `fixtures/`, `support/`, para manter o projeto limpo e fácil de navegar.
- **Nomenclatura Consistente**: Utilize nomes de arquivos e funções que reflitam claramente o propósito do teste. Isso facilita a manutenção e a leitura do código.

### 2. **Reutilização de Código**

- **Comandos Customizados**: Utilize `Cypress.Commands.add()` para criar comandos customizados, encapsulando ações repetitivas e tornando os testes mais legíveis.

**Exemplo de Comando Customizado:**

```javascript
Cypress.Commands.add('login', (username, password) => {
    cy.visit('/login');
    cy.get('input[name="username"]').type(username);
    cy.get('input[name="password"]').type(password);
    cy.get('button[type="submit"]').click();
});
```

### 3. **Uso de Fixtures**
Mock de Dados: Utilize arquivos de fixtures para armazenar e reutilizar dados de teste, facilitando a manutenção e a atualização dos testes.
Exemplo de Uso de Fixture:

```javascript
cy.fixture('user').then((user) => {
    cy.get('input[name="username"]').type(user.username);
    cy.get('input[name="password"]').type(user.password);
});
```

### 4. **Testes Isolados e Independentes**
**Evitar Dependências**: Cada teste deve ser independente e não depender do resultado de outros testes. Isso garante que qualquer falha seja localizada e corrigida de forma mais rápida.

### 5. **Execução em Ambiente de CI/CD**
**Integração com Pipelines**: Configure seus testes para serem executados automaticamente em pipelines de CI/CD. O Cypress se integra facilmente com ferramentas como Jenkins, GitHub Actions, GitLab CI, entre outras.

### Exemplo de Configuração em Jenkins:

```javascript
pipeline {
    agent any
    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Run Cypress Tests') {
            steps {
                sh 'npx cypress run'
            }
        }
    }
}
```

**Exemplos de Testes com Cypress**

### 1. **Teste Funcional no Front-end**

**Exemplo:**

```javascript
describe('Teste de Login', () => {
    it('Deve fazer login com sucesso', () => {
        cy.visit('/login');
        cy.get('input[name="username"]').type('usuario_teste');
        cy.get('input[name="password"]').type('senha_teste');
        cy.get('button[type="submit"]').click();
        cy.url().should('include', '/dashboard');
    });
});
```

### 2. **Teste de API**

**Exemplo:**

```javascript
describe('Teste de API', () => {
    it('Deve retornar dados de usuário', () => {
        cy.request('GET', 'https://jsonplaceholder.typicode.com/users/1')
          .its('status')
          .should('equal', 200);
    });
});
```

### 3. **Teste de Componente**

**Exemplo**:

```javascript
import { mount } from 'cypress/react';
import Button from './Button';

describe('Teste de Componente', () => {
    it('Renderiza o botão corretamente', () => {
        mount(<Button label="Click me" />);
        cy.get('button').contains('Click me');
    });
});
```

**Integração com Swagger**
O Swagger pode ser utilizado em conjunto com o Cypress para testar APIs documentadas. A interface interativa do Swagger permite realizar testes básicos, mas o Cypress pode ser utilizado para automatizar e ampliar esses testes.

**Exemplo**:

Utilize o Swagger para explorar a API e identificar os endpoints disponíveis.
Implemente os testes de API no Cypress com base nas especificações do Swagger.
Suporte a Diferentes Linguagens.

O Cypress suporta várias linguagens para escrever testes, incluindo `JavaScript`, `TypeScript`, e até mesmo `**Cucumber**` (via plugins). No entanto, o uso do `JavaScript` oferece a melhor experiência devido à sua integração nativa com a ferramenta e ao vasto ecossistema de bibliotecas e ferramentas disponíveis.

### Por que JavaScript?

**Integração Nativa**: O Cypress foi projetado com JavaScript em mente, proporcionando uma integração perfeita.
Vastidão do Ecossistema: Com uma comunidade ativa e inúmeras bibliotecas, o JavaScript é ideal para automatizar testes de forma eficaz no Cypress.

Consulte aqui, algumas [boas práticas de uso do Cypress](https://github.com/anselmotadeu/quality-assurance-portifolio/wiki/Boas-pr%C3%A1ticas-de-uso-do-Cypress).

Reservei alguns dos principais comandos utilizados no Cypress, consulte aqui [Cypress Commands](https://github.com/anselmotadeu/quality-assurance-portifolio/wiki/Cypress-Commands).

## Conclusão
O Cypress é uma ferramenta robusta e versátil para automação de testes, permitindo a criação de testes abrangentes que vão desde testes funcionais no front-end até testes de API e componentes. Seguindo as boas práticas e integrando o Cypress em pipelines de CI/CD, você pode garantir a qualidade contínua de suas aplicações. Para mais informações e detalhes técnicos, consulte a Documentação Oficial do Cypress.