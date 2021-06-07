O padrão GOF que utilizado foi o Facade, implementado em nossas Services.

Esse padrão foi utilizado em todas as classes com sufixo Services e ServiceImpl, sendo a Service uma interface que expõe o contrato e a ServiceImpl implementa esse contrato.

As funções implementadas pelos ServicesImpl abstraem o fluxo complexo que ocorre por trás de uma atividade, por exemplo: observe no projeto a Classe LojaService (localizada em “br.com.livresbs.livres.service”):

Esta classe disponibiliza o contrato da função “listarProdutosDisponiveisCompraConsumidor” e que tem como objetivo trazer todos os produtos disponíveis para a compra de um consumidor. A LojaServiceImpl (localizada em “br.com.livresbs.livres.service.impl”) implementa esse contrato e abstrai o fluxo de obter esses produtos.

O padrão de projeto não GOF utilizado foi o padrão do framework Spring Boot, onde a aplicação é dividida em quatro camadas: Controllers, Services, Implementações das Services e Repositories.

Controllers: Responsável por receber e validar a requisição, chamando serviços que vão executar as ações pedidas e respondendo a requisição apropriadamente.

Services: Responsável por disponibilizar contratos de funções que abstraem um processo.

ServiceImpl: Responsável por implementar o contrato das Services.

Repository: Responsável por fazer toda e qualquer interação com o banco de dados.

Foi utilizado o padrão de projeto Autowired Singleton do Spring através da anotação @Autowired que é um padrão responsável por realizar a injeção de dependências utilizando uma única instancia de classe usando o padrão Singleton.

Foi utilizado também o padrão GOF Builder através da anotação @Builder do lombok, no qual é um padrão de projeto criacional, que permite a construção de objetos complexos passo a passo.