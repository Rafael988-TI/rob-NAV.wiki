# Montagem do sensor Ultrassônico HC-SR04

# Montagem do sensor ultrassônico HC-SR04
O sensor ultrassônico HC-SR04 mede distâncias usando ondas sonoras de alta frequência, funcionando de maneira muito parecida com o sonar de um morcego. Ele envia um som inaudível para os humanos, espera esse som bater em um objeto e calcula a distância com base no tempo que o eco leva para voltar.

<img width="512" height="300" alt="RoboULTRON" src="https://github.com/user-attachments/assets/e8492fe6-3c16-49b9-b226-079cbff2ec80" />

## Como funciona na prática:
 
O módulo possui dois cilindros na frente que parecem olhos, mas cada um tem uma função diferente:
* Emissor (Trig): Funciona como uma caixa de som. Ele dispara um pulso ultrassônico quando recebe um comando elétrico.
* Receptor (Echo): Funciona como um microfone. Ele fica escutando o ambiente para detectar o retorno da onda sonora.
