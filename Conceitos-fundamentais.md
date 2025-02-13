No desenvolvimento de drones, há uma série de termos técnicos frequentemente usados. Aqui segue uma lista com o termo e sua definição:


## 1. Frame (Chassi)
O **frame** é a estrutura principal do drone, responsável por sustentar todos os componentes eletrônicos e mecânicos. Pode ser feito de materiais como fibra de carbono, alumínio ou plástico, dependendo do tipo e aplicação do drone. A configuração do frame pode variar, sendo as mais comuns:

- **Quadcopter** (4 braços, 4 motores)
- **Hexacopter** (6 braços, 6 motores)
- **Octocopter** (8 braços, 8 motores)

<p align="left">
  <img src="https://github.com/user-attachments/assets/1644245a-1011-40fe-aa1e-e0dbace1017f" width="300" height="300"/>
  
</p>
<p align="left">
Frame do hermit (FPV KING x500-V4) como um quadrotor
</p>


## 2. Propeller (Hélice)
As **hélices** são responsáveis por gerar o empuxo necessário para que o drone voe. Elas podem variar em tamanho e passo (ângulo das lâminas), influenciando diretamente na eficiência e estabilidade do voo. Hélices maiores e com maior passo fornecem mais empuxo, mas exigem mais potência dos motores.

## 3. Arm (Braço)
Os **braços** do drone conectam os motores ao frame. Eles precisam ser leves e resistentes, pois suportam os motores e absorvem parte das vibrações geradas durante o voo. Em configurações como quadcópteros, os braços são dispostos em formato de “X” ou “H”.

## 4. ESC (Electronic Speed Controller)
O **ESC** é o controlador eletrônico de velocidade. Ele recebe sinais da controladora de voo e ajusta a potência dos motores conforme necessário. Cada motor brushless precisa de um ESC correspondente, e existem dois tipos principais:
- **ESCs individuais** (um para cada motor)
- **ESCs 4-em-1** (um único módulo para 4 motores)


| <img src="https://github.com/user-attachments/assets/a58fb349-e216-49cc-8c31-98a7b63b3b1b" width="200px"> | <img src="https://github.com/user-attachments/assets/f46989ff-7bdf-4eec-a0e8-4022b6e8338d" width="200px"> |
|:--:|:--:|
| **ESCs individual** | **ESCs 4-em-1** |


## 5. KV (Rotação por Volt)
O **KV Rating** indica quantas rotações por minuto (RPM) um motor faz por cada volt aplicado. Por exemplo, um motor **2300KV** girará **2300 RPM por volt**. Motores com valores KV mais altos são usados para drones de corrida, enquanto motores com KV mais baixos são usados para drones de carga e filmagem, pois geram mais torque.

## 6. Pitch (Arfagem)
O **pitch** é o movimento do drone para frente ou para trás, inclinando-se ao redor do eixo lateral. Esse movimento é controlado pela variação da potência nos motores frontais e traseiros.

## 7. Roll (Rolagem)
O **roll** é a inclinação lateral do drone, permitindo que ele se mova para a esquerda ou direita. Esse movimento acontece ajustando a velocidade dos motores de um dos lados do drone.

## 8. Yaw (Guinada)
O **yaw** é a rotação do drone ao redor do seu eixo vertical, permitindo que ele gire no sentido horário ou anti-horário. Isso é obtido ajustando a potência de motores diagonais em sentidos opostos.

## 9. PID (Proporcional, Integral e Derivativo)
O **PID Controller** é um algoritmo de controle que ajusta dinamicamente a estabilidade do drone. Ele trabalha com três parâmetros:
- **Proporcional (P)**: Ajusta a resposta com base no erro atual.
- **Integral (I)**: Compensa erros acumulados ao longo do tempo.
- **Derivativo (D)**: Reage a mudanças bruscas no erro para evitar oscilações.

## 10. Failsafe (Modo de Segurança)
O **failsafe** é um mecanismo de segurança que ativa ações predefinidas caso ocorra uma falha de comunicação ou perda de sinal com o controle remoto. Algumas funções comuns incluem:
- **Return to Home (RTH)**: O drone retorna automaticamente ao ponto de decolagem.
- **Hovering**: O drone mantém a posição fixa no ar.
- **Auto Land**: O drone realiza um pouso emergencial de forma segura.

## 11. Lidar (Light Detection and Ranging)
O **Lidar** é um sensor que utiliza feixes de laser para medir distâncias e criar mapas tridimensionais do ambiente. Ele é essencial para drones autônomos que precisam de precisão na navegação e detecção de obstáculos.

## 12. Optical Flow (Fluxo Óptico)
O **optical flow** é uma tecnologia baseada em câmeras que mede o movimento relativo do drone em relação ao solo. É útil para manter a posição estável em ambientes internos, onde o GPS não é eficaz.

## 13. Flight Controller (Controladora de Voo)
A **flight controller** é o cérebro do drone. Ela processa informações de sensores, comandos do piloto e cálculos de estabilização para controlar os motores. Algumas das principais controladoras de voo utilizadas são:
- **Betaflight** (popular entre drones de corrida)
- **ArduPilot** (usado em drones autônomos e industriais)
- **Pixhawk** (para aplicações avançadas)

| <img src="https://github.com/user-attachments/assets/7b1fbfab-5514-47d3-8c76-6583dca93895" width="25%"> | <img src="https://github.com/user-attachments/assets/f173b34d-f3f0-4dd1-8df9-261c9d242948" width="25%"> | <img src="https://github.com/user-attachments/assets/3e9fa5e0-1700-4c62-bd20-4276eaf1cf4d" width="25%"> |
|:--:|:--:|:--:|
| **Betaflight** | **ArduPilot** | **Pixhawk** |

Usamos para nossos drones a Pixhawk

## 14. PX4
O **PX4** é um firmware de código aberto para controladoras de voo, amplamente usado em drones comerciais e industriais. Ele oferece suporte para múltiplas arquiteturas de hardware, incluindo **Pixhawk**, permitindo navegação autônoma, integração com sistemas de IA e operação segura em ambientes complexos.

[Ver documentação da PX4](https://docs.px4.io/main/en/)