# Testes de API

Os testes de API são essenciais para garantir que as interfaces de programação de aplicativos (APIs) funcionem corretamente e de forma confiável. Esses testes validam não apenas a funcionalidade das APIs, mas também sua integridade, desempenho e segurança. Dada a importância das APIs na arquitetura moderna de software, a automação dos testes de API é crucial para manter a qualidade em ambientes de desenvolvimento ágeis.

## O que são Testes de API?

Testes de API verificam se as APIs de um sistema funcionam conforme esperado, assegurando que as respostas aos pedidos (requests) sejam corretas, os dados sejam manipulados corretamente, e os erros sejam tratados adequadamente. Esses testes são uma parte fundamental da pirâmide de testes, sendo colocados logo acima dos testes de unidade.

### Objetivos dos Testes de API

- **Verificar a Funcionalidade**: Assegurar que a API responde corretamente a todos os pedidos válidos e manipula erros de forma apropriada.
- **Garantir a Integridade dos Dados**: Confirmar que os dados são processados e retornados conforme especificado, sem perda ou alteração não autorizada.
- **Validar a Performance**: Avaliar a rapidez e eficiência da API ao lidar com diferentes cargas e volumes de dados.
- **Assegurar a Segurança**: Verificar se a API está protegida contra acessos não autorizados e outras vulnerabilidades de segurança.

## Ferramentas para Testes de API

### 1. **Postman**

- **Sobre**: Ferramenta amplamente utilizada para testar APIs de forma manual e automatizada, permitindo criar coleções de testes que podem ser executadas automaticamente.
- **Automação com Postman**: É possível automatizar a execução de coleções de testes com o Postman usando o **Newman**, que permite a integração com pipelines de CI/CD.

## Exemplo de Teste Automatizado no Postman

**Configuração da Requisição:** Vamos supor que estamos fazendo uma requisição GET para um endpoint que retorna detalhes de um usuário. O endpoint seria algo como `https://jsonplaceholder.typicode.com/users/1`.

**Script de Teste:** Dentro do Postman, vá para a aba Tests da requisição e insira o seguinte código `JavaScript`:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

pm.test("Response contains user data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("id");
    pm.expect(jsonData.id).to.eql(1);
    pm.expect(jsonData).to.have.property("name");
    pm.expect(jsonData).to.have.property("email");
});

pm.test("Content-Type is JSON", function () {
    pm.response.to.have.header("Content-Type", "application/json; charset=utf-8");
});
```

### Explicação dos Testes:

- **Status code is 200:** Este teste verifica se o código de status da resposta é 200, indicando uma requisição bem-sucedida.
- **Response time is less than 500ms:** Verifica se o tempo de resposta da API é inferior a 500 milissegundos.
- **Response contains user data:** Verifica se a resposta contém dados do usuário, como id, name, e email. O id também é validado para garantir que seja igual a 1.
- **Content-Type is JSON:** Assegura que o cabeçalho Content-Type da resposta é application/json, indicando que a resposta está no formato JSON.

### Como Executar:

- Abra o Postman e selecione ou crie a requisição que deseja testar.
- Vá para a aba Tests e cole o código acima.
- Envie a requisição clicando no botão Send.
- Verifique os resultados dos testes na seção "Test Results" abaixo da resposta da API.
- Esses testes serão executados automaticamente toda vez que você enviar a requisição, e você poderá ver se eles passaram ou falharam na própria interface do Postman.

### 2. **Insomnia**
**Sobre:** Ferramenta semelhante ao Postman, com foco em uma interface de usuário intuitiva e suporte robusto para testes de APIs REST e GraphQL.
**Automação com Insomnia:** Insomnia permite exportar configurações e scripts que podem ser usados para automatizar testes, embora não seja tão amplamente utilizado para automação quanto o Postman.

### Exemplo de Configuração:

Configurar um endpoint no Insomnia e salvar as respostas esperadas para validação futura. Exportar as configurações para integração em scripts automatizados.

### 3. **Cypress**
Sobre: Embora mais conhecido por testes de front-end, o Cypress também oferece suporte robusto para testes de APIs, permitindo que os testes de API sejam integrados diretamente aos testes de interface.
Automação com Cypress: Testes de API podem ser automatizados junto com testes de UI, permitindo uma cobertura de teste mais completa.

Exemplo de Automação com Cypress:
```javascript
describe('Testes de API com Cypress', () => {
    it('Deve validar a resposta da API', () => {
        cy.request('GET', 'https://jsonplaceholder.typicode.com/posts/1')
          .its('status')
          .should('equal', 200);
    });
});
```

### 4. **Swagger**
**Sobre:** Ferramenta que fornece uma interface interativa para testar APIs diretamente da documentação. Swagger permite executar pedidos contra a API, validar as respostas e gerar evidências de teste.

**Evidenciando Testes com Swagger:** Swagger permite a execução de testes diretamente através da interface de documentação, o que facilita a verificação da conformidade da API com suas especificações.

**Exemplo de Uso com Swagger:**

Utilize a interface interativa do Swagger para enviar pedidos e visualizar as respostas. As evidências podem ser capturadas por meio de capturas de tela ou exportando as respostas como JSON para análise adicional.

## **Automação de Testes de API**

### Importância na Pirâmide de Testes
**Posição na Pirâmide:** Testes de API estão localizados logo acima dos testes de unidade na pirâmide de testes. Eles são mais abrangentes que os testes de unidade, pois validam a interação entre diferentes módulos e a manipulação de dados por meio da API.

**Eficiência:** Testes de API são mais rápidos e menos complexos do que testes de interface de usuário (UI), mas oferecem uma cobertura maior do que os testes de unidade. Isso os torna fundamentais para garantir a integridade e a funcionalidade do sistema antes de passar para testes mais complexos.

### Boas Práticas
- **Automatize ao Máximo:** Sempre que possível, automatize os testes de API. Ferramentas como Postman (com Newman), Cypress e Swagger facilitam a automação, permitindo que os testes sejam executados regularmente como parte do pipeline de CI/CD.

- **Valide Todas as Respostas:** Teste não apenas as respostas bem-sucedidas, mas também os cenários de erro. Isso inclui verificar os códigos de status HTTP, mensagens de erro e dados retornados.

- **Mantenha as Configurações de Ambiente:** Use variáveis de ambiente para facilitar a execução de testes em diferentes ambientes (desenvolvimento, homologação, produção).

- **Documente os Testes:** Mantenha uma documentação clara dos casos de teste, incluindo os endpoints testados, os parâmetros utilizados e os resultados esperados.

### Mais exemplos de Automação de Testes de API com Cypress

```javascript
describe('Testes de API com Cypress', () => {
    it('Deve criar um novo post', () => {
        cy.request('POST', 'https://jsonplaceholder.typicode.com/posts', {
            title: 'foo',
            body: 'bar',
            userId: 1
        }).then((response) => {
            expect(response.status).to.eq(201);
            expect(response.body).to.have.property('title', 'foo');
        });
    });
});
```

## Conclusão
Os testes de API são uma parte vital do processo de garantia de qualidade, assegurando que as interfaces entre diferentes partes de um sistema funcionem corretamente. Ao automatizar esses testes e integrá-los ao pipeline de desenvolvimento, é possível detectar e corrigir problemas de forma mais rápida e eficiente. Ferramentas como Postman, Insomnia, Cypress e Swagger oferecem poderosas capacidades para a execução e automação de testes de API, cada uma com seus próprios pontos fortes. Implementar boas práticas e utilizar essas ferramentas adequadamente garante que suas APIs sejam robustas, confiáveis e seguras.