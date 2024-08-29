# Testes Não-Funcionais

Os testes não-funcionais são cruciais para avaliar as características do sistema que não estão diretamente relacionadas às funcionalidades que ele oferece, mas que impactam significativamente a experiência do usuário e a qualidade do software. Ao contrário dos testes funcionais, que verificam "o que" o sistema faz, os testes não-funcionais se concentram em "como" o sistema realiza essas funcionalidades.

## O que são Testes Não-Funcionais?

Testes não-funcionais avaliam atributos como desempenho, segurança, usabilidade, escalabilidade, confiabilidade e outros aspectos do sistema que afetam a experiência do usuário e a eficiência do software. Esses testes garantem que o sistema não apenas funcione conforme o esperado, mas também que o faça de maneira eficiente, segura e utilizável.

### Objetivos dos Testes Não-Funcionais

- **Avaliar o Desempenho**: Medir a rapidez, eficiência e estabilidade do sistema sob diferentes condições.
- **Garantir a Segurança**: Verificar se o sistema está protegido contra ameaças e vulnerabilidades.
- **Melhorar a Usabilidade**: Assegurar que o sistema seja fácil de usar e acessível a todos os usuários.
- **Verificar a Escalabilidade**: Confirmar que o sistema pode crescer em capacidade sem perda de desempenho.
- **Assegurar a Confiabilidade**: Garantir que o sistema funcione de maneira consistente e previsível em diversas condições.

## Tipos de Testes Não-Funcionais

### 1. **Testes de Desempenho**

- **Definição**: Avaliam a capacidade do sistema de lidar com uma carga específica e medir o tempo de resposta, a estabilidade e o comportamento sob stress.
- **Objetivo**: Garantir que o sistema opere eficientemente mesmo sob carga máxima e que mantenha tempos de resposta aceitáveis.

**Exemplo de Ferramentas:**
- **K6**: Ferramenta open-source para testes de carga e stress, permitindo simular milhares de usuários simultâneos.
- **JMeter**: Ferramenta amplamente utilizada para realizar testes de desempenho em aplicações web.

**Exemplo de Teste:**
- **Teste de Carga**: Configurar um teste no K6 para simular 1000 usuários simultâneos acessando a aplicação por 10 minutos, e verificar se o tempo de resposta permanece abaixo de 2 segundos.

### 2. **Testes de Segurança**

- **Definição**: Verificam a proteção do sistema contra ameaças externas e internas, identificando vulnerabilidades que possam ser exploradas por atacantes.
- **Objetivo**: Assegurar que o sistema esteja protegido contra acessos não autorizados, ataques de negação de serviço (DDoS), injeções de código e outras ameaças.

**Exemplo de Ferramentas:**
- **OWASP ZAP**: Ferramenta para identificar vulnerabilidades em aplicações web.
- **Metasploit**: Plataforma que permite testar e explorar vulnerabilidades de segurança em sistemas.

**Exemplo de Teste:**
- **Pentest**: Executar um teste de penetração utilizando OWASP ZAP para verificar a resistência da aplicação contra ataques de injeção SQL e XSS.

### 3. **Testes de Usabilidade**

- **Definição**: Avaliam quão fácil é para os usuários interagir com o sistema, focando na simplicidade, intuição e eficiência da interface.
- **Objetivo**: Melhorar a experiência do usuário, tornando o sistema mais acessível e fácil de usar.

**Exemplo de Ferramentas:**
- **UserTesting**: Plataforma que permite a realização de testes de usabilidade com usuários reais.
- **Lookback**: Ferramenta para capturar interações de usuários e fornecer insights sobre a usabilidade do sistema.

**Exemplo de Teste:**
- **Teste de Navegação**: Observar usuários reais tentando completar uma tarefa específica no sistema e identificar pontos de dificuldade ou confusão na interface.

### 4. **Testes de Escalabilidade**

- **Definição**: Verificam a capacidade do sistema de crescer em termos de usuários, dados ou funcionalidades sem perder desempenho ou estabilidade.
- **Objetivo**: Garantir que o sistema possa suportar um aumento na carga sem comprometer a performance.

**Exemplo de Ferramentas:**
- **Apache JMeter**: Utilizado para realizar testes de escalabilidade em aplicações web.
- **Gatling**: Ferramenta para testes de carga e escalabilidade com foco em alto desempenho.

**Exemplo de Teste:**
- **Teste de Escalabilidade**: Simular um aumento gradual no número de usuários simultâneos e monitorar o impacto no desempenho do sistema.

### 5. **Testes de Confiabilidade**

- **Definição**: Avaliam a capacidade do sistema de operar de maneira consistente ao longo do tempo, sem falhas ou interrupções.
- **Objetivo**: Assegurar que o sistema seja confiável e que mantenha sua operação mesmo em condições adversas.

**Exemplo de Ferramentas:**
- **Chaos Monkey**: Ferramenta que simula falhas no ambiente de produção para testar a resiliência e confiabilidade do sistema.
- **Nagios**: Ferramenta de monitoramento que ajuda a verificar a disponibilidade e confiabilidade de servidores e aplicações.

**Exemplo de Teste:**
- **Teste de Resiliência**: Utilizar o Chaos Monkey para derrubar instâncias aleatórias de servidores em produção e verificar se o sistema continua funcionando sem interrupções significativas.

## Boas Práticas para Testes Não-Funcionais

### 1. **Definição Clara dos Critérios de Sucesso**

- **Critérios Mensuráveis**: Antes de iniciar os testes, defina critérios claros e mensuráveis para avaliar o sucesso dos testes não-funcionais, como tempos de resposta aceitáveis, taxa máxima de erros, ou níveis mínimos de acessibilidade.

### 2. **Automatização de Testes Não-Funcionais**

- **Automatize Sempre que Possível**: Ferramentas como K6, JMeter e OWASP ZAP podem ser integradas ao pipeline de CI/CD para execução automática de testes não-funcionais em cada build.

### 3. **Documentação e Relatórios Detalhados**

- **Documente os Resultados**: Mantenha um registro detalhado dos resultados dos testes, incluindo os cenários testados, as métricas coletadas e as análises realizadas.
- **Relatórios Acessíveis**: Crie relatórios claros e acessíveis para todas as partes interessadas, destacando qualquer área de risco ou necessidade de melhoria.

### 4. **Testes Contínuos e Iterativos**

- **Teste Regularmente**: Execute testes não-funcionais regularmente, não apenas antes das grandes releases, mas também durante o desenvolvimento, para detectar problemas o mais cedo possível.

### 5. **Integração com Outras Formas de Teste**

- **Integração com Testes Funcionais**: Testes não-funcionais devem ser realizados em conjunto com testes funcionais para garantir que o sistema não apenas funcione corretamente, mas também atenda aos requisitos de desempenho, segurança e usabilidade.

## Conclusão

Os testes não-funcionais são vitais para assegurar que o sistema seja eficiente, seguro, escalável, utilizável e confiável. Eles complementam os testes funcionais ao garantir que o sistema não apenas atenda aos requisitos funcionais, mas também ofereça uma experiência de usuário satisfatória sob todas as condições esperadas. Implementar boas práticas e utilizar as ferramentas adequadas para testes não-funcionais é essencial para garantir a qualidade geral do sistema.