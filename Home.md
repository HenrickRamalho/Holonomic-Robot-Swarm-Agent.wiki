# OMNINO - Plataforma Omnidirecional para Pesquisa e Educação

<p align="center">
  <img src="https://user-images.githubusercontent.com/47896432/89700500-ad5ef700-d904-11ea-8988-9f32e5d9424d.png">
</p>

Este trabalho apresenta uma plataforma robótica Omnidirecional aberta para atividades de pesquisa e educacionais. Os robôs são projetados para serem de baixo custo e com acesso aberto ao software e hardware. A maior parte do projeto mecânico também é fácil de imprimir nas impressoras 3D comumente usadas. O robô é integrado com a plataforma ROS - Robot Operating Systems, amplamente utilizada na comunidade de robótica.
Experimentos reais com os robôs propostos são mostrados, assim como a plataforma de simulação com múltiplos robôs.

## Modelo Cinemático

Na análise do movimento deste robô, é importante notar que cada roda tem uma contribuição direta com o movimento geral do robô. Considerando o robô omnidirecional, este robô possui três rodas suecas de 90◦, dispostas radialmente a cada 120◦, com rolos perpendiculares em cada roda. Na figura, Vel1, Vel2 e Vel3 representam as velocidades lineares exercidas por cada uma das rodas, w representa a velocidade de rotação em radianos/segundo e R é a distancia do centro do robô ao centro das rodas.

<p align="center">
  <img width="280" height="300" src="https://user-images.githubusercontent.com/47896432/89700507-cff11000-d904-11ea-99ba-5a0e8fc7b47b.png">
</p>
A Equação a seguir representa o modelo cinemático inverso do robô Omnino.
<p align="center">
  <img src="https://user-images.githubusercontent.com/47896432/89700650-51956d80-d906-11ea-8e68-096eceeb5ea6.png">
</p>

## Projeto de Hardware

Omnino é um robô omnidirecional para pesquisa em enxame de agentes inteligentes e para os primeiros passos em educação de robótica móvel. Os requisitos definidos são baixo custo, hardware acessível e fácil disponibilização, integrável com plataformas de software difundidas. Baseando-se em impressão 3D de partes específicas e chassi, o projeto considera duas restrições principais: três rodas omnidirecionais para locomoção, que podem ser adquiridas a baixo custo ou impressas; e a Raspberry Pi 3 como base para a eletrônica, por ser uma plataforma de placa única comumente difundida em laboratórios.

<p align="center">
  <img src="https://user-images.githubusercontent.com/47896432/89700610-e51a6e80-d905-11ea-9cb8-44a11ec17d09.png">
</p>

## Controlador de Velocidade

<p align="center">
  <img src="https://user-images.githubusercontent.com/47896432/89700740-0a5bac80-d907-11ea-856a-c0ab63514e66.png">
</p>

A placa de controle de velocidade, foi idealizada para ser acessível, sem componentes restritivos ou que necessitem de técnicas sofisticadas para sua confecção. Além disso, a placa de controle de velocidade não foi projetada exclusivamente para a plataforma Omnino, ela pode ser empregada em quaisquer projetos que necessitem de acionamentos realizados por motores de corrente contínua, que tenham uma interface de comunicação UART com velocidade de 9600bps. 

Assim, a placa de controle pode ser confeccionada de forma manual, para aplicações em sala de aula e no desenvolvimento de experimentos
em laboratório para disciplinas de controle, sintonia, robótica e atividades ”makers”. Na Figura a seguir é possível verificar a mesma confeccionada de forma artesanal.

Os comandos UART utilizados para comandar a placa de controle PID são baseados no padrão ASCII. A placa deve receber 3 bytes respeitando as seguintes configurações: 
### Primeiro Byte: 
deve ser o endereço da placa, que pode ser qualquer valor entre 0 e 255;
### Segundo Byte: 
indica o set-point de velocidade do motor, os valores aceitos devem estar entre 0 e 100;
### Terceiro Byte: 
determina o sentido de rotação ou parada do motor, o caractere (f) faz o motor girar para a direita, o caractere (b) faz o motor girar para a esquerda e o