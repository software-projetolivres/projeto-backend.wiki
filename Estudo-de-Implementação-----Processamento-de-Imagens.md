
# VISÃO COMPUTACIONAL - ESTUDO DE IMPLEMENTAÇÃO

_Obs.: Este trabalho foi produzido conforme a solicitação da disciplina de Processamento de Imagens_.

Os processos que envolvem a obtenção dos produtos dos agricultores e montagem das cestas podem ser caracterizados como um dos pilares do projeto Livres. Pensando nisso, o estudo realizado tem o objetivo de auxiliar esta etapa por meio do desenvolvimento de uma plataforma intermediária, que fará a categorização e contagem de um determinado produto. Para alcançar seu objetivo, a plataforma deverá contar com uma parte física (hardware) e uma parte de sistema (software), esta parte aborda apenas os aspectos ligados ao sistema utilizado, que deverá contar com as seguintes funções:

1. Realizar a contagem de produtos;

2. Efetuar o reconhecimento e caracterização de produtos em: ótimos para consumo, em estado intermediário (verdes ou amadurecendo, por exemplo) e podres ou impróprios para consumo;

3. Gerar uma imagem que demonstre o resultado das funções anteriores;

4. Guardar o registro dos resultados das etapas anteriores, com a data e a identificação do produtor.

Também deverá ser considerada a criação de uma base de dados específica para lidar com as funções acima. 
A caracterização se dará utilizando um algoritmo baseado em redes neurais artificiais,  treinada utilizando um banco de imagens pré-selecionadas para cada produto ofertado, de forma a aumentar a precisão.

Confira a imagem a seguir, presente em: [Esquema](https://github.com/software-projetolivres/projeto-backend/blob/main/docs/ProcImg.png)

***

![](https://github.com/software-projetolivres/projeto-backend/blob/main/docs/ProcImg.png)