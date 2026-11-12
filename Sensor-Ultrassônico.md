# Montagem do sensor ultrassônico HC-SR04
O sensor ultrassônico [HC-SR04](https://www.edn.com/hc-sr04-datasheet/) mede distâncias enviando um som inaudível e calculando o tempo que esse som leva para bater em um objeto e voltar. Ele funciona de forma idêntica à ecolocalização dos morcegos ou a um sonar de submarino.


<img width="512" height="217" alt="sensorhcr04" src="https://github.com/user-attachments/assets/0ca7c32e-70fd-4fd0-ab4c-62aabcd9fcc0" />



## Passo a Passo do Funcionamento

O processo de medição acontece em quatro etapas muito rápidas:
1. ##O Disparo##: O microcontrolador envia um pulso elétrico rápido de 10 microssegundos para o pino Trig.
2. A Emissão: O cilindro transmissor (marcado com um "T") emite uma rajada de 8 pulsos de som em alta frequência (40 kHz). Esse som é agudo demais para o ouvido humano escutar.
3. O Retorno (Eco): As ondas sonoras viajam pelo ar até encontrarem um obstáculo e ricocheteiam de volta. O cilindro receptor (marcado com um "R") capta esse som que voltou.
4. A Leitura: O pino Echo fica ligado (em nível alto) durante o tempo exato entre a saída do som e a sua volta.

