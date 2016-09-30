Diagramas para exemplificar a solução: pode ser utilizado a linguagem UML.
Personas: descrever os personas
Definição da arquitetura de software (e.g., arquitetura de camadas): justificar a decisão
Descrição da tecnologia utiliza: Linguagem, frameworks, servidores de aplicação, banco de dados, etc;
Telas do sistema: explicações detalhadas do seu funcionamento e relação com as funcionalidades.
Descrição dos padrões de projeto utilizados:  justificativa da utilização do padrão e não utilização;

# 1. Personas
> descrever os personas

# 3. Diagrama
Nesse capitulo é apresentado nosso diagrama através da linguagem UML para exemplificar a solução.

>> Aqui vem Nosso diagrama com os padroes

# 4. Descrição dos padrões de projeto utilizados
>  justificativa da utilização do padrão e não utilização;

# 5. Arquitetura
Nessa seção será mostrada a arquitetura utilizada no sistema.
A arquitetura que melhor atende as necessidades do projeto é a MVC ( Model View Controller ).<br>
![MVC](http://image.prntscr.com/image/49314e3495a3409b991e2938bb32410c.png)
### Model:
Ele é responsável pela leitura e escrita de dados, e também de suas validações.
### Controller:
O responsável por receber todas as requisições do usuário. Seus métodos chamados actions são responsáveis por uma página, controlando qual model usar e qual view será mostrado ao usuário.
### View : 
É a camada de interação com o usuário. Ela apenas faz a  exibição dos dados.

Com essa arquitetura o código ficará prático para manutenção e seu entendimento.

# 6. Tecnologias Utilizadas

| Tecnologia | Descrição |
|:----------:|:---------:|
|JSF| Descricao |
|JSF| Descricao |
|JSF| Descricao |
> Descrição da tecnologia utiliza: Linguagem, frameworks, servidores de aplicação, banco de dados, etc;

# 7. Telas do Sistema
## Tela Index<br>
![Index](http://image.prntscr.com/image/2a4428da6bf34baa9f968d7fa9406236.png)<br>
Figura 1 - Tela Index

Esta será a tela principal, onde o usuário deverá inserir a cidade em que ele deseja alugar uma sala. Nessa tela o usuário será capaz de efetuar o login,fazer um novo cadastro ou visualizar o seu Perfil clicando no menu do usuário localizado no canto superior esquerdo da tela.<br>

![TelaIndexUsuario](http://image.prntscr.com/image/901b3ab25a68499aa7ab4c361639527f.png)<br>
Figura 2 - Opções do usuário
### Fluxo<br>
![fluxoIntex](http://image.prntscr.com/image/e6ab124ffff349768eaf5863e2c0b626.png)<br>
Figura 3 - Fluxo da Tela Index
## Tela Login <br>

Figura 4 -  Login
Nessa tela o usuário irá informar o login e senha para entrar no site com sua conta. 
Fluxo

Figura 5 - Fluxo Login



Tela Cadastro

Figura 6 - Cadastro
Nessa tela o usuário irá realizar o cadastro no site. Informando seu nome, e-mail e senha. 
Fluxo
Figura 7 - Fluxo Tela Cadastro


Tela Seleção de sala


Figura 8 - Seleção de Sala

Nessa tela o usuário terá uma lista de sala, que serão selecionadas de acordo com a cidade, disponibilidade (de acordo com a data pedida) e recursos informados pelo usuário. Para cada sala será mostrada sua avaliação, de acordo com a nota dada por usuários que já alugaram essas salas, além do preço da diária de cada uma.
Fluxo
Figura 9 - Fluxo Tela Seleção de Sala










Tela Sala Selecionada


Figura 10 -  Sala selecionada

Nessa tela será informada os recursos que essa sala oferece, sua descrição, avaliação e preço. O usuário poderá nessa tela escolher a data de início e fim do aluguel, adicionar o e-mail dos participantes da reunião para que eles sejam notificados. Além de concluir a locação ou cancelar.
Fluxo

Figura 11 - Fluxo Tela Sala selecionada
Tela Minha Agenda


Figura 12 - Minha Agenda

Nessa tela mostrará ao usuário sua agenda de acordo com as reuniões que ele foi chamado. Informando o horário de início, o horário de fim, a sala, local, quantidade de participantes e se ele está confirmado para a reunião. A opção de cancelar a reunião será mostrada apenas para a pessoa que alugou a sala. 

Fluxo


Figura 14 - Fluxo Tela Minha Agenda


Tela Minhas Salas

Figura 15 - Minhas Salas

Nessa tela será mostrada a lista de sala que o usuário tem e com acréscimo da opção de editar uma sala, cancelar um sala e adicionar uma nova sala. 

Fluxo


Figura 16 - Fluxo Tela Seleção Sala Visão Administrador


Tela Sala Selecionada Edit

Figura 17 -  Editar Sala Selecionada Edit

Nessa tela o usuário será capaz de editar um sala existente, isto é, poderá adicionar ou remover recursos da sala, alterar o preço e alterar a descrição da sala.
Nessa mesma tela será utilizada em caso de registro no nova sala. A diferença será apenas no conteúdo que será exibido inicialmente.

Fluxo

Figura 18 -  Fluxo Sala Selecionada Edit





Tela Participantes

Figura 19 -  Participantes


Nesta tela é possível ver quem são os participantes desta reunião, podendo adicionar ou remover um novo.

Fluxo


Figura 20 -  Fluxo Participantes


Tela Meu Perfil

Figura 21 -  Meu Perfil

Nesta tela o usuário tem as opções de editar o seu perfil, os campos email e telefone estão sendo validados.

Fluxo

Figura 22 -  Fluxo Meu Perfil

