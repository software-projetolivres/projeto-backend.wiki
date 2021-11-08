Cobrimos todas as classes de implementação de Services e utilitárias do [projeto de backend](https://github.com/software-projetolivres/projeto-backend) com testes unitários utilizando o JUnit e o Mockito por causa que essas classes contêm as regras de negócios da API sendo a parte mais importante. 

E também cobrimos todas as telas do projeto de [projeto de frontend com VueJs](https://github.com/software-projetolivres/projeto-frontend-web) e o [projeto do aplicato com Flutter](https://github.com/software-projetolivres/projeto-aplicativo-flutter) com testes de integração utilizando a extensão para navegador do Selenium IDE para poder testar o sistema como um todo.

[Pasta com os testes unitarios](https://github.com/software-projetolivres/projeto-backend/tree/main/src/test/java/br/com/livresbs/livres)

[Pasta com os testes de integração](https://github.com/software-projetolivres/projeto-backend/tree/main/src/test/testes_integracao)

A adoção de testes visa solucionar dois problemas bem recorrentes que prejudicam o bom desempenho de um software. Eles são:

- Alta taxa de defeitos: resultado de erros frequentes no funcionamento, este índice faz com que, muitas vezes, o software deixe de ser utilizado.

- Deterioração do sistema: quando executado, o produto pode até ter um bom desempenho. Entretanto, ao longo do tempo, ele pode apresentar complicações que exigem a substituição de todo o sistema.

Dessa forma, a realização de pequenas avaliações pode identificar e resolver as principais causas para os obstáculos de um bom desempenho. No primeiro caso, os testes unitários aumentam a validação de todas as funções do programa final, o que diminui a probabilidade de erros futuros. E, no segundo, eles permitem a simplificação dos códigos utilizados, fazendo com que elementos desnecessários fiquem de fora e não resultem no mau funcionamento de todo o sistema.