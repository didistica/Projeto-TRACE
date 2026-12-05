# TRACE - The Body as a Moving Trace

> Uma instalação interativa que transforma o movimento e a presença do corpo humano num campo de partículas digitais, criando rastos visuais que respondem à proximidade e aos gestos de quem interage com ela.

>Fotografia principal do protótipo
![alt text](Media/Prototipo.png)


**Dupla:** Adriana Gomes · Matilde Ferreira\
**Turma:** TM
**Design de Inovação · Exercício Final de Computação Física · ESELx 2026/27**

---

## a) Conceito / Motivação

O TRACE — The Body as a Moving Trace, é uma instalação interativa que explora a relação entre o corpo humano, o movimento e o espaço digital. O projeto parte da ideia de que o corpo pode deixar uma marca visual no espaço, mesmo sem tocar fisicamente numa superfície. Através da interação entre uma pessoa e uma projeção, os movimentos são transformados num campo de partículas que se desloca, expande, concentra e deixa rastos luminosos.

A intenção é criar uma experiência imersiva e expressiva, na qual o utilizador descobre como a sua presença e os seus gestos podem transformar uma composição digital. O projeto procura despertar curiosidade e consciência corporal, tornando o movimento numa forma de comunicação visual. A estética é minimalista, com fundo preto e partículas brancas, de forma a destacar a relação entre o corpo e o movimento.


## b) Referências
**Referência 1:**
- **Text Rain — Camille Utterback e Romy Achituv (1999)** 

![alt text](Media/REF01jpg.jpg)

https://camilleutterback.com/projects/text-rain/

-> Retirámos desta obra a ideia de transformar a presença e o movimento do corpo numa experiência visual interativa, em que os elementos digitais reagem à pessoa.

**Referência 2:**
- **Airborne Series — Rafael Lozano-Hemmer (2015)**

![alt text](Media/REF02.jpg)

https://www.lozano-hemmer.com/airborne_series.php

-> A forma como a proximidade do público altera o comportamento de elementos visuais, criando movimentos turbulentos quando a pessoa se aproxima e mais tranquilidade quando se afasta.

## c) Inputs / Outputs

### Componentes

| Componente | Quantidade | Função no projeto | Input / Output |
|------------|-----------:|-------------------|----------------|
| Arduino UNO | 1 | Microcontrolador (MCU) | — |
| Sensor ultrassónico V2.0 (GND, VCC, NC, SIG) | 1| Mede a distância entre o utilizador e a instalação | Input |
| Webcam do computador | 1 | Capta o movimento e permite acompanhar o corpo | Input 
| Computador | 1| Processa os dados e executa a aplicação visual | Processamento |
| Projetor\Ecrã | 1 | Apresenta a composição de partículas | Output |
| Fios Jumper | 3 | Ligações entre o Arduino e o sensor | — |
| Cabo USB| 1 | Liga o Arduino ao computador | — |

### Ligação ao computador (se existir)

> A comunicação entre o Arduino e o computador é feita através de uma ligação USB e da porta série. O p5.js recebe os valores enviados pelo Arduino e utiliza-os para alterar o comportamento das partículas.

| Sentido | O que circula pela porta série | Exemplo |
|---------|--------------------------------|---------|
| Computador → Arduino (input) | Não está prevista comunicação de dados nesta direção | - |
| Arduino → Computador (output) | Valor da distância em centímetros, enviado através de Serial.println() | Controla a concentração, luminosidade e intensidade das partículas |

> A webcam é acedida diretamente pelo p5.js através do computador, não passando pelo Arduino.

- **GitHub Pages:** (https://didistica.github.io/Projeto-Final---Computa-o-Fisica/)

## Esquema do circuito

![alt text](Media/Circuito.png)

| Pino do Arduino | Ligado a |
|-----------------|----------|
| D10  | SIG do sensor ultrassónico |
| 5V | VCC do sensor |
| GND  | GND do sensor |
| - | NC sem ligação |

> Esta tabela assume que utilizaram um sensor HC-SR04 de 4 pinos. Se for outro modelo, as ligações podem ser diferentes.

## d) MCU + Algoritmo

### Como funciona
O Arduino UNO funciona como unidade de leitura do sensor ultrassónico. No setup(), inicia a comunicação série a 115200 baud. Em cada ciclo do loop(), envia um impulso pelo pino D10, muda o pino para modo de leitura e tenta medir a duração do sinal de retorno. A duração é convertida numa estimativa de distância em centímetros e enviada para o computador.

No computador, o p5.js recebe a distância através da porta série. Em simultâneo, a webcam capta o utilizador e o ml5.js / PoseNet identifica pontos corporais, como os ombros e os pulsos. Estes dados são utilizados para controlar a posição e o movimento do campo de partículas.

![alt text](Media/Tracce.png)

**Pseudocódigo:**

LER distância através do sensor ultrassónico

SE existe uma distância válida:
    enviar distância ao computador

    SE o utilizador está próximo:
        aumentar a concentração e luminosidade das partículas

    SE o utilizador está afastado:
        dispersar e abrandar as partículas

SENÃO:
    reduzir a intensidade do campo de partículas

LER movimento corporal através da webcam

SE existe movimento:
    deslocar e perturbar o campo de partículas
    criar rastos visuais

SE o utilizador permanece imóvel:
    suavizar e estabilizar o movimento das partículas

### Calibração

| Situação | Distância de referência | Comportamento Visual |
|-----------------|----------|----------------------------|
| Utilizador muito próximo | Até 40 cm | Partículas mais centradas e luminosas |
| Utilizador com distância intermédia | 100-150 cm | Intensidade e movimento moderados | 
| Utilizador afastado | A partir de 250 cm | Partículas mais dispersas e suaves |

> Nota: estes são intervalos definidos no código para controlar a experiência visual, não valores de calibração experimental já medidos.

### Código
O código do Arduino encontra-se em src/main.cpp, no projeto PlatformIO.

O código visual encontra-se em docs/sketch.js e a estrutura da página em docs/index.html.

## e) Referências técnicas
![alt text](<Media/e)refrencias.png>)
https://www.youtube.com/watch?v=QlpadcXok8U&t=7s
- Tutorial utilizado como referência para compreender a criação, organização e animação de sistemas de partículas em p5.js.


- Camille Utterback
 **Untitled 5 (2004)** 
 ![alt text](<Media/e) referencia 02.jpeg>)
 https://camilleutterback.com/projects/untitled-5/

## Registo do protótipo
Fotografias do protótipo e vídeo de demonstração 

Protótipo em uso
![alt text](Media/proto.jpeg)

**Vídeo:** 
- link para YouTube 
https://youtu.be/GCcpcP4yoMc

## Processo
O projeto começou por explorar a utilização de um sensor de distância ligado ao Arduino UNO para controlar um campo de partículas criado em p5.js. A ideia inicial consistia em alterar a velocidade e a concentração das partículas consoante a proximidade do utilizador.

Posteriormente, o conceito evoluiu para incluir uma webcam e reconhecimento corporal através de p5.js e ml5.js. Esta alteração permitiu explorar uma interação mais expressiva, na qual os gestos e o movimento do corpo influenciam diretamente a composição visual.

Durante o desenvolvimento surgiram algumas dificuldades técnicas, nomeadamente na identificação do sensor ultrassónico, na configuração da leitura do sinal e na comunicação entre o Arduino e o navegador.

- **Iteração 1:** Desenvolvimento de um sistema de partículas controlado pela distância medida pelo sensor ultrassónico, utilizando Arduino UNO e p5.js. 

- **Iteração 2:** Introdução da webcam e do reconhecimento corporal para acompanhar o movimento do utilizador e criar rastos visuais.

- **Iteração 3:** Integração dos dois sistemas, procurando combinar a proximidade física com os gestos corporais. A comunicação série e a leitura do sensor encontram-se ainda em fase de validação.

## Uso de IA

Foi utilizada a ferramenta ChatGPT como apoio ao desenvolvimento do projeto, nomeadamente para:

- Pesquisa e discussão de referências artísticas e conceptuais.

- Apoio na programação do Arduino UNO e do p5.js.

- Desenvolvimento e adaptação do código de leitura do sensor ultrassónico.

- Implementação da comunicação série entre Arduino e computador.

- Exploração do reconhecimento corporal através da webcam e ml5.js.

- Identificação e resolução de erros técnicos durante o desenvolvimento.

- Organização e redação da documentação do projeto.

---

## Como reproduzir este projeto

1. Clonar o repositório e abri-lo no VSCode com a extensão **PlatformIO** (**PIO Home → Projects → Add Existing**).
2. Montar o circuito segundo o [esquema](#esquema-do-circuito).
3. Ligar o Arduino por USB e fazer **Upload**.
4. Abrir o **Serial Monitor** (9600 baud) para ver os valores lidos.

Guia completo: [Computação Física com Arduino](https://hacktoimprove.com/classes/Recursos/ComputacaoFisicaArduino/)
