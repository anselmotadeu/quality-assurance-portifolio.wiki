# Explorando o Postman

O Postman é uma ferramenta amplamente utilizada para automação e testes manuais de APIs RESTful. Ele oferece uma interface amigável para enviar requisições, validar respostas e gerar evidências detalhadas dos testes. Neste guia, vamos explorar como utilizar o Postman de forma eficaz, com foco na automação de testes, validações por meio de scripts, e a geração de evidências completas que podem ser replicadas.

## O que é o Postman?

O Postman é uma ferramenta que facilita a criação, envio e análise de requisições HTTP, permitindo que desenvolvedores e QAs testem APIs de forma manual ou automatizada. Além disso, o Postman suporta a execução de scripts de teste após cada requisição, o que permite a validação automática das respostas.

### Características Principais

- **Testes Manuais e Automatizados**: Permite tanto a execução manual de requisições quanto a automação com coleções de testes.
- **Suporte a Scripts de Validação**: O Postman permite escrever scripts em JavaScript para validar respostas de APIs.
- **Evidências Detalhadas**: Gera relatórios que podem incluir validações, corpo da requisição e resposta, facilitando a replicação dos testes.
- **Automação com Newman**: A ferramenta **Newman** permite a execução de coleções do Postman diretamente na linha de comando, integrando os testes em pipelines de CI/CD.

## Utilizando o Postman para Testes de API

### Criando uma Requisição

1. **Selecione o Método HTTP**: O Postman suporta todos os métodos HTTP comuns, como `GET`, `POST`, `PUT`, `DELETE`, entre outros.
2. **Insira a URL da API**: Defina o endpoint que será testado.
3. **Adicione o Corpo da Requisição (Body)**: Para métodos como `POST` e `PUT`, você pode adicionar um corpo (payload) na aba **Body**.
4. **Headers e Autenticação**: Utilize a aba **Headers** para adicionar cabeçalhos personalizados ou tokens de autenticação, se necessário.

**Exemplo de Requisição POST:**
```json
POST https://api.exemplo.com/users
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

## Validações com Scripts no Postman
Uma das funcionalidades mais poderosas do Postman é a capacidade de executar scripts de teste após o envio da requisição. Esses scripts são escritos em JavaScript e podem ser configurados na aba Tests da requisição.

### Exemplo de Script de Validação:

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
    pm.expect(jsonData.name).to.eql("John Doe");
    pm.expect(jsonData).to.have.property("email", "john@example.com");
});
```

### Validações Comuns:

1. **Status Code**: Verifica se o código de status retornado está correto (`200`, `201`, `404`, etc.).
2. **Tempo de Resposta**: Verifica se a resposta foi retornada dentro de um tempo aceitável.
3. **Conteúdo do Corpo (Body)**: Valida se os dados retornados pela API contêm os valores esperados.

## Executando Testes Automatizados com Coleções
O Postman permite que você organize várias requisições em coleções, que podem ser executadas de forma sequencial e automatizada. Isso é especialmente útil para testar fluxos complexos de API.

1. **Crie uma Coleção**: Organize suas requisições em uma coleção.
2. **Adicione Scripts de Validação**: Em cada requisição da coleção, insira scripts de validação para garantir que as respostas atendem aos requisitos.
3. **Execute a Coleção**: Use o botão Runner do Postman para executar toda a coleção.

## Benefícios do Uso do Postbot
O **Postbot**, a IA integrada do Postman, é uma ferramenta que facilita a criação de validações automatizadas com base nas respostas (responses) das APIs. Quando você executa uma requisição no Postman, o Postbot pode sugerir automaticamente scripts de validação a partir do response obtido, economizando tempo na criação manual de testes. Isso é especialmente útil para quem está começando ou deseja agilizar o processo de automação.

### Como Utilizar o Postbot
Após executar uma requisição no Postman:

1. Vá até a aba Tests.
2. Clique na opção para o Postbot gerar sugestões de validação.
3. A IA analisará o response e sugerirá scripts de validação para itens como status code, conteúdo do body e headers.
4. O Postbot insere o script diretamente na área de testes, onde você pode revisá-lo e ajustá-lo conforme necessário.

### Exemplo de Script Gerado pelo Postbot:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response contains user data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("id");
    pm.expect(jsonData).to.have.property("name");
    pm.expect(jsonData).to.have.property("email");
});
```

> Embora o Postbot seja muito eficiente, é importante revisar os scripts gerados pela IA para garantir que eles atendam aos seus critérios de validação específicos e que todas as condições de teste sejam corretamente cobertas.

### Vantagens do Uso do Postbot

- **Agilidade**: Cria rapidamente scripts de validação, permitindo que você foque em análises mais complexas.
- **Precisão Inicial**: Baseia-se no response da API, o que facilita a validação dos dados recebidos.
- **Redução de Erros Manuais**: Automatiza partes repetitivas, minimizando a chance de erros humanos.
- **Facilita o Início da Automação**: Ideal para iniciantes ou quem deseja acelerar a criação de testes automatizados.

## Automação com Newman
Para automatizar a execução de coleções em um ambiente de integração contínua, você pode utilizar o Newman, uma ferramenta que executa coleções do Postman via linha de comando.

## Exemplo de Execução com Newman:

```bash
newman run mycollection.json -e myenvironment.json -r cli,html
```

## Geração de Evidências Detalhadas

Quando executamos testes de API no Postman, é fundamental que as evidências sejam completas e detalhadas. Para que as evidências sejam úteis e replicáveis, elas devem incluir:

1. **Código da Requisição**: O código utilizado para realizar a requisição (método HTTP, URL, headers, body).
2. **Scripts de Validação**: Todos os scripts de validação que foram executados.
3. **Corpo da Resposta (Body)**: A resposta retornada pela API.
4. **Tempo de Resposta**: O tempo que a API levou para processar a requisição.
5. **Resultados dos Testes**: Se as validações passaram ou falharam, com detalhes do que foi verificado.

### Exemplo de Evidência:

```makefile
Requisição:
POST https://api.exemplo.com/users
Headers:
{
  "Authorization": "Bearer token123",
  "Content-Type": "application/json"
}
Body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}

Resposta:
Status: 201 Created
Tempo de Resposta: 480ms
Body:
{
  "id": 12345,
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2024-10-21T10:00:00Z"
}

Validações:
- Status code is 200: PASS
- Response time is less than 500ms: PASS
- Response contains user data: PASS
```

Essa evidência pode ser exportada ou gerada como um relatório HTML ao executar a coleção via **Newman**. Isso facilita o compartilhamento e a análise dos resultados dos testes com outros membros da equipe.


## Integração com CI/CD
A automação dos testes de API via Postman pode ser facilmente integrada a pipelines de CI/CD utilizando o Newman. Isso garante que os testes sejam executados automaticamente em cada build ou deploy, garantindo a consistência da API.

### Exemplo de Integração em Jenkins:

```groovy
pipeline {
    agent any
    stages {
        stage('Install Newman') {
            steps {
                sh 'npm install -g newman'
            }
        }
        stage('Run API Tests') {
            steps {
                sh 'newman run mycollection.json -e myenvironment.json -r cli,html'
            }
        }
    }
}
```

## Conclusão
O Postman é uma ferramenta poderosa para testar e automatizar APIs, permitindo a criação de scripts de validação, organização de testes em coleções e a automação em pipelines de CI/CD. As evidências geradas são completas, contendo todos os elementos necessários para replicação e análise detalhada. Com o Postman e o Newman, você pode garantir a qualidade e integridade das suas APIs de forma contínua e eficaz.