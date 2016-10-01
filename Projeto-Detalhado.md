# Versionamento
| Revisão | Data | Descrição | Responsável | Verficação | Validação |
|:-------:|:-----------:|:---------:|:-----------:|:----------:|:---------:|
|0| 30/09/2016 | Primeira versção do documento, Adicionado os tópicos| Gustavo Britto| Bruno Dell'Orto | Bruno Dell'Orto|

# 1. Personas

###Persona 1 -> Locador

![](http://image.prntscr.com/image/895c19ecb9b645d7ac25e958f8de8095.png)

###Persona 2 -> Locador

![](http://image.prntscr.com/image/642da3a41d0a4df6990413fd6dc9d098.png)

###Persona 3 -> Locatário

![](http://image.prntscr.com/image/1275117a680e41a2a0072b6e56211c1d.png)

###Persona 4 -> Locatário

![](http://image.prntscr.com/image/7c9f9b4776a7494ba65f071b3492ce2d.png)

# 3. Diagrama<br>
![Daigrama](http://image.prntscr.com/image/8821b818a0d541fbb2204753ca8b0a85.png)<br>
Figura 1. Diagrama do Projeto

# 4. Padrões de Projeto

O Padrão <b>observer</b> será utilizado para que a pessoas que alugou a sala, saiba quando e quem confirmou presença no evento.<br>

O padrão <b>Singleton</b> será usado na classe de controle para que ele, e somente ele, gerencie as atividades do sistema.<br>

O padrão <b>Comando</b> é utilizado para as requisições do usuário. Nele irá ser enviado o usuário que fez a requisição e acordo com o tipo do comando, o sistema saberá o que o usuárioquer.<br>

# 5. Arquitetura
Nessa seção será mostrada a arquitetura utilizada no sistema.<br>
A arquitetura que melhor atende as necessidades do projeto é a MVC ( Model View Controller ).<br>
![MVC](http://image.prntscr.com/image/49314e3495a3409b991e2938bb32410c.png)
### Model:
Ele é responsável pela leitura e escrita de dados, e também de suas validações.
### Controller:
O responsável por receber todas as requisições do usuário. Seus métodos chamados actions são responsáveis por uma página, controlando qual model usar e qual view será mostrado ao usuário.
### View : 
É a camada de interação com o usuário. Ela apenas faz a  exibição dos dados.

A arquitetura MVC divide bem os elementos do modelo, controle e visão. Tornando a manutenção do projeto mais fácil. Além de melhorar seu entendimento.

# 6. Tecnologias Utilizadas

| Tecnologia | Descrição |
|:----------:|:---------|
|HTML5| É uma linguagem para estruturação e apresentação de conteúdo para a World Wide Web.|
|CSS | É uma linguagem de folhas de estilo utilizada para definir a apresentação de documentos escritos em uma linguagem de marcação, como HTML ou XML. O seu principal benefício é a separação entre o formato e o conteúdo de um documento.|
|Java| Linguagem de Programação |
|JSF| É uma especificação Java para a construção de interfaces de usuário baseadas em componentes para aplicações web.|
|SQLite| É uma biblioteca em linguagem C que implementa um banco de dados SQL embutido.|
|GitHub| Plataforma web para gerenciar o controle de versão de arquivos.|
|Slack| É uma plataforma web que integra varias outras plataformas. |
|Travis| É uma plataforma que compila seu codigo e informa se deu erro |
|Taiga| É uma plataforma web para gerenciar os sprints de um projeto |
|Cucumber| É um framework para teste de software |

# 7. Telas do Sistema

## Tela Index<br>
![Index](http://image.prntscr.com/image/2a4428da6bf34baa9f968d7fa9406236.png)<br>
Figura 1 - Tela Index<br>
Esta será a tela principal, onde o usuário deverá inserir a cidade em que ele deseja alugar uma sala. Nessa tela o usuário será capaz de efetuar o login,fazer um novo cadastro ou visualizar o seu Perfil clicando no menu do usuário localizado no canto superior esquerdo da tela.<br>
![TelaIndexUsuario](http://image.prntscr.com/image/901b3ab25a68499aa7ab4c361639527f.png)<br>
Figura 2 - Opções do usuário<br>
### Fluxo<br>
![fluxoIntex](http://image.prntscr.com/image/e6ab124ffff349768eaf5863e2c0b626.png)<br>
Figura 3 - Fluxo da Tela Index<br>

## Tela Login <br>
![telaLogin](http://image.prntscr.com/image/eada723bb7134007a9f6a63ecc24b270.png)<br>
Figura 4 -  Login<br>
Nessa tela o usuário irá informar o login e senha para entrar no site com sua conta.<br> 
### Fluxo<br>
![FluxoLogin](http://image.prntscr.com/image/3eef2fbc79874843a0dbbc8a0e624ac6.png)<br>
Figura 5 - Fluxo Login<br>

## Tela Cadastro<br>
![TelaCadastro](http://image.prntscr.com/image/7b75ce4861354a6688350bc56bd32764.png)<br>
Figura 6 - Cadastro<br>
Nessa tela o usuário irá realizar o cadastro no site. Informando seu nome, e-mail e senha.<br> 
### Fluxo<br>
![FluxoCadastro](http://image.prntscr.com/image/a4a57ac7556a48b7938c5ae290129a58.png)<br>
Figura 7 - Fluxo Tela Cadastro<br>

## Tela Seleção de sala<br>
![TelaSelecaoDeSala](http://image.prntscr.com/image/f613f742e9f240518041190a454b07fc.png)<br>
Figura 8 - Seleção de Sala<br>
Nessa tela o usuário terá uma lista de sala, que serão selecionadas de acordo com a cidade, disponibilidade (de acordo com a data pedida) e recursos informados pelo usuário. Para cada sala será mostrada sua avaliação, de acordo com a nota dada por usuários que já alugaram essas salas, além do preço da diária de cada uma.<br>
### Fluxo<br>
![FLuxoSelecaoDeSala](http://image.prntscr.com/image/4a5222cd76774f7d9b7620fa32ef5fdd.png)<br>
Figura 9 - Fluxo Tela Seleção de Sala<br>

## Tela Sala Selecionada<br>
![TelaSelecionada](http://image.prntscr.com/image/74e36afc03cd45da80fbd5b0deac3804.png)<br>
Figura 10 -  Sala selecionada<br>
Nessa tela será informada os recursos que essa sala oferece, sua descrição, avaliação e preço. O usuário poderá nessa tela escolher a data de início e fim do aluguel, adicionar o e-mail dos participantes da reunião para que eles sejam notificados. Além de concluir a locação ou cancelar.<br>
### Fluxo<br>
![FluxoTelaSelecionada](http://image.prntscr.com/image/2b97a6208ae64ea4ad815b02178b7d0c.png)<br>
Figura 11 - Fluxo Tela Sala selecionada<br>

## Tela Minha Agenda<br>
![TelaMinhaAgenda](http://image.prntscr.com/image/aa48a6b506d64ef1bf191a8819e82a7b.png)<br>
Figura 12 - Minha Agenda<br>
Nessa tela mostrará ao usuário sua agenda de acordo com as reuniões que ele foi chamado. Informando o horário de início, o horário de fim, a sala, local, quantidade de participantes e se ele está confirmado para a reunião. A opção de cancelar a reunião será mostrada apenas para a pessoa que alugou a sala.<br> 
### Fluxo<br>
![FluxoMinhaAgenda](http://image.prntscr.com/image/538d111e3eff40848c1c5ba5fa4340ad.png)<br>
Figura 14 - Fluxo Tela Minha Agenda<br>

## Tela Minhas Salas<br>
![telaMinhasSalas](http://image.prntscr.com/image/d6f6b6a3e4cc4ddf90b7b4438844efa1.png)<br>
Figura 15 - Minhas Salas<br>
Nessa tela será mostrada a lista de sala que o usuário tem e com acréscimo da opção de editar uma sala, cancelar um sala e adicionar uma nova sala.<br>
### Fluxo<br>
![fluxoMinhasSalas](http://image.prntscr.com/image/69a55491b03d469d8aa9cd22070d9957.png)<br>
Figura 16 - Fluxo Tela Seleção Sala Visão Administrador<br>

## Tela Sala Selecionada Edit<br>
![TelaSalaSelecionadaEdit](http://image.prntscr.com/image/6b343b42c23841ffbc67cf7e5d7579d6.png)<br>
Figura 17 -  Editar Sala Selecionada Edit<br>
Nessa tela o usuário será capaz de editar um sala existente, isto é, poderá adicionar ou remover recursos da sala, alterar o preço e alterar a descrição da sala.
Nessa mesma tela será utilizada em caso de registro no nova sala. A diferença será apenas no conteúdo que será exibido inicialmente.<br>
### Fluxo<br>
![FluxoSalaSelecionadaEdit](http://image.prntscr.com/image/abf1b8395cab48229df974828e49258e.png)<br>
Figura 18 -  Fluxo Sala Selecionada Edit<br>

## Tela Participantes<br>
![telaParticipantes](http://image.prntscr.com/image/ae9f703bcbcc4814ba6af49596587da0.png)<br>
Figura 19 -  Participantes<br>
Nesta tela é possível ver quem são os participantes desta reunião, podendo adicionar ou remover um novo.<br>
### Fluxo<br>
![fluxoParticipantes](http://image.prntscr.com/image/d14ae776e50a4c7da09c620addc38a00.png)<br>
Figura 20 -  Fluxo Participantes<br>

## Tela Meu Perfil<br>
![telaMeuPerfil](http://image.prntscr.com/image/c2a143c1e8354e1891290eb00205c9f5.png)<br>
Figura 21 -  Meu Perfil<br>
Nesta tela o usuário tem as opções de editar o seu perfil, os campos email e telefone estão sendo validados.<br>
### Fluxo<br>
![fluxoMeuPerfil](http://image.prntscr.com/image/8c40cdb7c2af4805bc69a8ab1fc33259.png)<br>
Figura 22 -  Fluxo Meu Perfil<br>

