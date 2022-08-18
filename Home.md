# TDD - Test Driven Development

É um método de desenvolver software. Consiste em um desenvolvimento guiado pelos testes.

Princípios / vantagens:  

* Foco nos requisitos  
* Tende a melhorar o design do código, pois o código deverá ser testável
* Incrementos no projeto têm menos chance de quebrar a aplicação

Processo básico:  
1. Escreva o teste como esperado (naturalmente que ele ainda estará falhando)
1. Implemente o código necessário para que o teste passe
1. Refatore o código conforme necessidade

## Tipos de testes

- Unitário

Teste feito pelo desenvolvedor, responsável por validar o comportamento de unidades funcionais de código. Nesse contexto, entende-se como unidade funcional qualquer porção de código que através de algum estímulo seja capaz de gerar um comportamento esperado (na prática: métodos de uma classe). Um teste unitário não pode acessar outros componentes ou recursos externos (arquivos, bd, rede, web services, etc.).

- Integração

Teste focado em verificar se a comunicação entre componentes / módulos da aplicação, e também recursos externos, estão interagindo entre si corretamente.

- Funcional

É um teste do ponto de vista do usuário, se uma determinada funcionalidade está executando corretamente, produzindo o resultado ou comportamento desejado pelo usuário.

## Benefícios

* Detectar facilmente se mudanças violaram as regras
* É uma forma de documentação (comportamento e entradas/saídas esperadas)
* Redução de custos em manutenções, especialmente em fases avançadas
* Melhora design da solução, pois a aplicação testável precisa ser bem delineada

## Competências

* Fundamentos de testes automatizados
  * Tipos de testes
  * Benefícios
  * TDD - Test Driven Development
  * Boas práticas e padrões
* JUnit
  * Básico (vanilla)
  * Spring Boot
    * Repositories
    * Services
    * Resources (web)
    * Integração
* Mockito & MockBean
  * @Mock
  * @InjectMocks
  * Mockito.when / thenReturn / doNothing / doThrow
  * ArgumentMatchers
  * Mockito.verify
  * @MockBean
  * @MockMvc



