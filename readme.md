# Relatório Práticas Extensionistas 2026/1
## Aluno: Mathias Eckert Recktenvald

## Sobre o projeto

Após uma reunião com a Incubadora Social da UFSM, na qual foram apresentados os requisitos iniciais, a turma se interessou pelo desafio e decidiu contribuir com o desenvolvimento da solução, dentro do que fosse possível entregar em um semestre.

A ideia era fazer uma plataforma que funciona como uma espécie de marketplace, mas sem fazer a mediação das vendas, um local na web onde os empreendedores incubados no HubIS possam expor o seu trabalho. Em outras palavras, uma vitrine!

Tendo em vista que alguns dos empreendedores tem dificuldades em manter suas página nas redes sociais ativa, essa foi uma maneira que o Hub imaginou para que consiga auxiliar mais os empreendedores em sua presença digital.

## O meu papel no projeto

Como toda a turma atuou no mesmo projeto, nós dividimos em papéis diferentes para facilitar e acelerar o desenvolvimento e ter o mínimo de conflitos. Assim, chegamos a quatro papéis principais:
- Especificação da API e Banco
- Front
- Back
- Testes

E, me oferecendo para essa frente, eu fiquei responsável pela parte de testes do sistema!

Assim, a implementação dos testes seguiu em quatro frentes principais: dinamicos, estáticos, estresse e E2E

- DAST: para os testes dinâmicos, usei o OWASP ZAP, com a aplicação em execução, para validar a proteção contra ataques externos e vulnerabilidades comuns em sistemas web. 
- SAST: já para os testes estáticos, primeiramente havia rodado localmente um analisador em uma biblioteca python, o semgrep. Depois, com a ajuda da professora, configuramos os repositórios da vitrine no SonarCloud, que oferece uma análise melhor e que todos teriam acesso.
- Estresse: esses testes rodam em um script de python, em que são passados argumentos como a quantidade de usuários e operações para simular, ou o tempo em que n usuários vão ficar fazendo requisições, esses testes tinham como objetivo encontrar a capacidade máxima de requisições antes que o site se torne inutilizável.
- E2E: os testes de ponta a ponta foram feitos com Cypress, simulando o uso real da aplicação pelo navegador. Eles validam os principais fluxos do sistema, como navegação pública, busca e filtros, login, controle de sessão, permissões por tipo de usuário e operações de cadastro, edição e remoção nos painéis de administrador e empreendedor.

Os testes estão dentro do repositório de tests da organização do hubisct, lá estão divididos em três pastas:
- back: contêm um markdown sobre as alterações realizadas no código do back com base nos problemas encontrados pelo teste estático
- cypress: contêm um markdown explicando o que é o cypress, como utilizar ele, e quais são os testes que foram implementados com ele no sistema. Os scripts dos testes em si estão dentro da pasta cypress no repositório do front
- stress: contêm os scripts em python para realizar os testes de estresse e também um relatório em markdown detalhando os resultados encontrados.

Para além dos testes, também participei na implementação de algumas features tanto no back quanto no front, algumas foram: 
- Confirmação visual na criação/edição de produtos, empresas, etc. 
- Criação dinamica de categorias 
- Ajustes na validação de números de telefone.

## Os 5 Is

No início do semestre nos foi apresentado o conceito dos 5 Is da extensão universitária, abaixo listo como acho que o nosso projeto, e eu, nos encaixamos neles nesse semestre

### Interação dialógica

Acredito que esse seja um ponto que tenhamos atendido bem, o projeto surgiu de uma demanda apresentada pelo HubIS, um terceiro externo, que mesmo que dentro da mesma universidade a maioria de nós sequer conhecia (e acabou confundindo com a outra incubadora), e por meio de uma conversa entre nós, entendemos as dificuldades, os requisitos e discutimos sobre o que poderia ser feito.

### Interdisciplinaridade e Interprofissionalidade

Conhecendo as várias frentes que tomamos para a execução desse projeto, o projeto tem uma boa interdisciplinaridade, envolvendo áreas como desenvolvimento web, banco de dados, segurança e testes. Já a interprofissionalidade acredito que vem mais por parte da própria incubadora, que atua com profissionais de várias áreas diferentes, não necessariamente relacionadas, como artesanato, moda, alimentação, dança, etc.

### Indissociabilidade Ensino-Pesquisa-Extensão

Acredito que esse seja nosso ponto mais fraco, acho que conseguimos aplicar bem os conhecimentos da nossa área na extensão, dito isso, acho que a pesquisa é uma área que acabou ficando de fora do nosso projeto, pois a solução que nós implementamos é um sistema simples, por mais que em alguns aspectos, assim como dito em aula, podemos ter matado uma mosca usando uma escopeta, no geral não há nada muito complexo nas nossas implementações, deixando assim pouco espaço para a pesquisa em nosso trabalho.

### Impacto na formação do estudante

Na minha visão o projeto tem duas maneiras nas quais ele impacta o estudante:

A primeira é esse contato com pessoas fora da academia, nesse aspecto de um serviço social voltado para contribuir com a sociedade, é uma experiência que até agora eu não havia tido durante a graduação, e acredito que ela tem uma importância especial para o estudante, não só para dar uma experiência prática a ele, mas também ajuda ele a ver o impacto (positivo) que o nosso trabalho pode ter na sociedade.

Além disso, o projeto serviu como uma maneira de aprender novas tecnologias ou consolidar ainda melhor aquilo que nós já sabiamos. O que torna esse projeto uma maneira de "profissionalizar" o estudante. Pessoalmente, o desenvolvimento web dessa maneira era algo que já estava acostumado, já havia começado com isso no ensino médio, aperfeiçoado o que já sabia no meu último projeto, e aqui serviu mais para refrescar a memória. Mas quanto as ferramentas de teste, foram em grande parte uma experiência totalmente nova, tinha experiência apenas com a implementação de testes de validação de lógica em back, e aqui pude ver novas ferramentas, com outros própositos e que no futuro poderei usar em próximos projetos.

No geral, acredito que esse ponto, que é o mais pessoal, é o que melhor atendemos durante esse semestre.

### Impacto e Transformação Social

Esse é um ponto que acho que ainda não podemos responder muito bem, para poder falar sobre o impacto da nossa ferramenta, primeiro precisamos esperar que ela seja devidamente oficializada tanto para os empreendedores quanto para seus usuários. Porém, por mais que tenhamos feito um sistema que atende bem aos requisitos que nos foram propostos, acredito que há chances de esse sistema não ser amplamente utilizado como esperamos.

Mesmo que os empreendedores gostem da ideia no início, a vitrine querendo ou não é mais uma plataforma que eles vão ter que manter, eles não podem simplesmente abandonar as redes, é só mais um acrescimo de serviço. Além disso, para encontrar a página de um empreendedor (sem que seja o catalogo pdf enviado), um usuário precisa entrar no perfil do hub, entrar no site e aí procurar, é um processo bem maior do que simplesmente procurar no instagram ou no google, e não tenho ideia de quantas pessoas fariam esses passos para encontrar um empreendimento.

Dito isso, espero ser provado errado nessa opinião, pois acho que o nosso sistema é um sistema interessante, com um bom propósito e além disso gostaria de ver o trabalho ao qual nos dedicamos durante o semestre sendo usado e bem aproveitado.