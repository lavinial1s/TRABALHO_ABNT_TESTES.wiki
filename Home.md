# TESTES DE SOFTWARE E GARANTIA DA QUALIDADE: TESTES FUNCIONAIS E NÃO FUNCIONAIS

**Autora:** Lavinia Lis Tavares de Lira
**Curso:** Técnico em Desenvolvimento de Sistemas
**Instituição:** ETEC Professor Basilides de Godoy

## 1 INTRODUÇÃO

A qualidade de um software está diretamente relacionada à sua capacidade de atender às necessidades dos usuários e funcionar corretamente nas situações para as quais foi desenvolvido. Durante a criação de uma aplicação, podem surgir erros tanto no código quanto na interação entre diferentes componentes do sistema. Por esse motivo, a realização de testes é uma atividade importante durante o desenvolvimento de software.

Os testes permitem analisar o comportamento de uma aplicação, encontrar problemas e verificar se os requisitos definidos foram atendidos. Entretanto, avaliar somente as funções oferecidas pelo sistema não é suficiente. Também é necessário observar aspectos como velocidade, segurança, facilidade de utilização e capacidade de funcionamento em diferentes condições.

Nesse contexto, destacam-se os testes funcionais e os testes não funcionais. Enquanto os primeiros estão relacionados às funcionalidades que o sistema deve executar, os segundos analisam diferentes características de qualidade da aplicação. O uso dessas duas abordagens permite realizar uma avaliação mais ampla e aumentar a confiabilidade do produto desenvolvido.

## 2 CONCEITO DE TESTE DE SOFTWARE

Teste de software é o processo utilizado para examinar uma aplicação com a finalidade de verificar seu funcionamento e encontrar possíveis defeitos. Para isso, são realizadas determinadas ações e comparados os resultados obtidos com aqueles que deveriam ser apresentados pelo sistema.

A atividade de testes pode acontecer durante várias etapas do desenvolvimento e não apenas quando o software já está finalizado. Quanto mais cedo um problema for identificado, maiores são as possibilidades de corrigi-lo antes que ele cause consequências para os usuários.

Além de localizar erros, os testes ajudam a confirmar se os requisitos foram implementados corretamente, aumentam a confiança no sistema e podem diminuir os custos relacionados a correções futuras. Dessa maneira, testar um software é uma parte importante do processo de garantia da qualidade.

## 3 TESTES FUNCIONAIS

### 3.1 O que são testes funcionais

Os testes funcionais são aqueles que verificam as funções disponibilizadas por um sistema. Seu objetivo é analisar se as ações realizadas pelo usuário produzem os resultados determinados nos requisitos da aplicação.

Esse tipo de teste está relacionado diretamente às regras de negócio e aos comportamentos que foram planejados para o software. Assim, a principal preocupação é descobrir se cada recurso está realizando corretamente a tarefa para a qual foi criado.

### 3.2 Objetivo dos testes funcionais

A finalidade dos testes funcionais é confirmar que as funcionalidades de um software estão funcionando conforme o esperado.

Entre os principais objetivos estão:

* verificar o cumprimento dos requisitos funcionais;
* identificar erros no processamento das informações;
* verificar se os dados fornecidos pelo usuário são tratados corretamente;
* confirmar se os resultados apresentados estão de acordo com o esperado;
* encontrar falhas nas regras de negócio;
* garantir que modificações no sistema não prejudiquem recursos que já funcionavam.

### 3.3 Principais características

Os testes funcionais possuem algumas características importantes:

* são elaborados a partir dos requisitos do sistema;
* analisam o comportamento das funcionalidades;
* podem utilizar diferentes entradas para verificar os resultados;
* podem ser executados manualmente ou por ferramentas de automação;
* podem ser aplicados em diferentes etapas do desenvolvimento;
* verificam se o resultado obtido corresponde ao resultado esperado.

### 3.4 Exemplos de testes funcionais

**1. Cadastro de usuário:** verificar se uma pessoa consegue criar uma conta preenchendo corretamente os campos obrigatórios.

**2. Login:** testar se o sistema permite a entrada de um usuário com credenciais válidas e bloqueia informações incorretas.

**3. Busca de produtos:** verificar se, ao pesquisar pelo nome de um produto, o sistema apresenta os resultados correspondentes.

**4. Alteração de dados:** verificar se o usuário consegue modificar informações de seu perfil e se os novos dados são armazenados corretamente.

**5. Finalização de pedido:** verificar se o sistema permite selecionar produtos, calcular o valor da compra e concluir o pedido corretamente.

### 3.5 Tipos de testes funcionais

Os testes funcionais podem ser classificados em diferentes tipos, de acordo com a parte do sistema que está sendo analisada.

**Teste de unidade:** concentra-se em componentes pequenos e específicos do programa, como uma função ou método, permitindo verificar seu comportamento individualmente.

**Teste de integração:** verifica se diferentes partes do sistema conseguem trabalhar juntas e trocar informações corretamente.

**Teste de sistema:** analisa a aplicação completa, considerando a interação entre suas diversas funcionalidades.

**Teste de regressão:** é utilizado depois de alterações no software para verificar se os recursos que já funcionavam continuam apresentando o comportamento esperado.

**Teste de aceitação:** realizado para verificar se o sistema está de acordo com as necessidades e expectativas do cliente ou usuário final.

## 4 TESTES NÃO FUNCIONAIS

### 4.1 O que são testes não funcionais

Os testes não funcionais são responsáveis por avaliar características relacionadas à qualidade e ao comportamento operacional de um sistema. Diferentemente dos testes funcionais, eles não se concentram somente na função executada, mas nas condições em que essa função é realizada.

Por meio deles, pode-se verificar, por exemplo, se uma aplicação possui um tempo de resposta adequado, se consegue proteger informações dos usuários ou se permanece funcionando quando recebe uma grande quantidade de acessos.

### 4.2 Objetivo dos testes não funcionais

O objetivo dos testes não funcionais é analisar se o software apresenta características de qualidade suficientes para ser utilizado de maneira adequada.

Eles podem ser utilizados para:

* verificar a velocidade de resposta da aplicação;
* analisar a proteção dos dados;
* avaliar a facilidade de utilização;
* verificar o funcionamento em diferentes ambientes;
* medir a estabilidade do sistema;
* analisar a capacidade de atender ao crescimento da quantidade de usuários;
* identificar limitações de desempenho e infraestrutura.

### 4.3 Principais características

Entre as principais características dos testes não funcionais estão:

* avaliam atributos relacionados à qualidade do software;
* podem analisar o sistema em situações de uso intenso;
* podem exigir ferramentas específicas para medição;
* verificam características que não estão necessariamente relacionadas a uma funcionalidade específica;
* podem ser realizados em diferentes dispositivos e ambientes;
* ajudam a determinar os limites e a capacidade operacional da aplicação.

## 5 PRINCIPAIS CATEGORIAS DE TESTES NÃO FUNCIONAIS

### 5.1 Desempenho

Os testes de desempenho analisam a velocidade e a capacidade de resposta de um software. São observados fatores como tempo necessário para executar uma operação, consumo de memória e utilização do processador.

**Exemplo:** medir quanto tempo um sistema demora para carregar uma página quando vários usuários realizam acessos ao mesmo tempo.

### 5.2 Segurança

Os testes de segurança têm como finalidade encontrar possíveis vulnerabilidades e verificar se as informações armazenadas estão devidamente protegidas.

Eles podem avaliar mecanismos de autenticação, permissões de acesso e proteção dos dados.

**Exemplo:** verificar se um usuário comum consegue acessar uma área administrativa sem possuir autorização.

### 5.3 Usabilidade

Os testes de usabilidade analisam a facilidade com que uma pessoa consegue utilizar o sistema. São considerados fatores como organização da interface, clareza das informações e facilidade de navegação.

**Exemplo:** observar se uma pessoa que nunca utilizou determinado aplicativo consegue realizar uma tarefa sem apresentar dificuldades significativas.

### 5.4 Compatibilidade

Os testes de compatibilidade verificam se o software apresenta funcionamento adequado em diferentes ambientes tecnológicos. Podem ser considerados navegadores, sistemas operacionais, dispositivos e configurações de hardware.

**Exemplo:** verificar se uma aplicação web apresenta corretamente suas funções em computadores e celulares utilizando diferentes navegadores.

### 5.5 Confiabilidade

Os testes de confiabilidade verificam a capacidade de um sistema permanecer funcionando corretamente durante determinado período e lidar com situações inesperadas.

**Exemplo:** deixar uma aplicação funcionando continuamente durante várias horas para verificar se ela apresenta travamentos ou interrupções.

### 5.6 Escalabilidade

A escalabilidade está relacionada à capacidade de um software acompanhar o aumento da quantidade de usuários, informações ou operações sem apresentar uma queda significativa em seu funcionamento.

**Exemplo:** aumentar progressivamente o número de usuários conectados a uma plataforma para descobrir se ela continua operando adequadamente.

## 6 EXEMPLOS DE TESTES NÃO FUNCIONAIS

Para exemplificar a aplicação dos testes não funcionais, podem ser considerados os seguintes casos:

**1. Teste de carga:** analisar o comportamento de um sistema quando uma grande quantidade de usuários acessa a aplicação simultaneamente.

**2. Teste de segurança:** verificar se informações privadas podem ser acessadas por pessoas que não possuem autorização.

**3. Teste de usabilidade:** avaliar se os usuários conseguem localizar e utilizar determinada função de maneira simples.

**4. Teste de compatibilidade:** verificar se um site mantém seu funcionamento adequado em diferentes navegadores e dispositivos.

**5. Teste de escalabilidade:** aumentar o número de acessos gradualmente para identificar a capacidade máxima de atendimento do sistema.

## 7 COMPARAÇÃO ENTRE TESTES FUNCIONAIS E NÃO FUNCIONAIS

Apesar de possuírem objetivos diferentes, os testes funcionais e não funcionais são importantes para a avaliação completa de um software.

Os testes funcionais verificam as ações e os resultados que o sistema deve produzir. Já os testes não funcionais analisam as condições e características relacionadas à qualidade dessas operações.

Um exemplo pode ser encontrado em uma plataforma de compras. Um teste funcional pode verificar se o sistema adiciona corretamente um produto ao carrinho e calcula o preço total. Em contrapartida, um teste não funcional pode analisar se a mesma plataforma continua respondendo rapidamente quando milhares de pessoas acessam o site ao mesmo tempo.

Dessa forma, um sistema pode apresentar suas funções corretamente e ainda possuir problemas relacionados ao desempenho, à segurança ou à usabilidade. Por isso, as duas modalidades devem ser utilizadas de maneira complementar.

## 8 CONSIDERAÇÕES FINAIS

A realização de testes é essencial para aumentar a qualidade e a confiabilidade dos softwares. Por meio dessa atividade, torna-se possível identificar falhas, verificar requisitos e analisar diferentes características de uma aplicação antes que ela seja utilizada em larga escala.

Os testes funcionais são importantes para confirmar se as funcionalidades estão sendo executadas conforme foram planejadas. Já os testes não funcionais permitem analisar aspectos relacionados à qualidade do sistema, incluindo desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade.

A análise dos dois tipos demonstra que nenhum deles, isoladamente, é suficiente para garantir a qualidade completa de uma aplicação. Um sistema precisa executar corretamente suas funções, mas também deve apresentar segurança, estabilidade, boa experiência de uso e capacidade adequada para atender à demanda.

Portanto, a utilização conjunta dos testes funcionais e não funcionais contribui para o desenvolvimento de softwares mais seguros, eficientes, estáveis e preparados para atender às necessidades de seus usuários.

## REFERÊNCIAS

INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. **ISO/IEC 25010:2023: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model**. Geneva: ISO, 2023. Disponível em: https://www.iso.org/standard/78176.html. Acesso em: 1 set. 2026.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD. **ISTQB Glossary: Functional Testing**. [S. l.]: ISTQB, 2026. Disponível em: https://istqb-glossary.page/pt/teste-funcional/. Acesso em: 1 set. 2026.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD. **ISTQB Glossary: Non-Functional Testing**. [S. l.]: ISTQB, 2026. Disponível em: https://istqb-glossary.page/pt/teste-nao-funcional/. Acesso em: 1 set. 2026.

