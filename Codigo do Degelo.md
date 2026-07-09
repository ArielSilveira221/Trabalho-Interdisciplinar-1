//# Trabalho-Interdisciplinar-1
//Trabalho de TI: Ariel Silveira, Guilherme Lino, Caio Santos , André Daher

#include <Adafruit_NeoPixel.h>

// ==========================================
// 1 - Definicao dos pinos do projeto:
// ==========================================
const int pinTemper = A0;// Sensor da temperatura
const int pinLED = 3;// Led azul
const int pinLDR = A1;// Sensor de luz
const int pinPOTEN = A2;// Potenciometro
const int pinBUZZER = 4;// Buzzer
const int pinBOTAO = 8;//Botao 

//biblioteca Neopixel
#define PIN 6
#define NUM_LEDS 16
Adafruit_NeoPixel pixels(NUM_LEDS, PIN, NEO_GRB + NEO_KHZ800);

// ==========================================
// 2 - Criando variaveis para a media movel (Missao 2)
// ==========================================
const int total_leituras = 3;// variavel para a media de 3
int leituras[total_leituras];//vetor de tamanho 3, onde serao registrados os ultimos 3 valores de temperatura
int indice_agora = 0;//controle da posicao do vetor [0,1,2]
long soma_das_leituras = 0;//variavel para guardar o valor da soma dos 3 valores

int nivelMar = 0; //definindo o nivel do mar em 0
unsigned long ultimoAumento = 0; //aumenta a partir de 0
char tecla; //Configurando o serial.monitor

// ==========================================
// MISSAO 6: variaveis da gameficacao
// ==========================================
int pontos = 0; //pontuacao do jogador, comeca zerada
int vidas = 2; //jogador comeca com 2 vidas
int perguntaAtual = 0; //qual das perguntas sorteadas esta na vez (0 a perguntas_por_jogo-1)
bool jogoAtivo = true; //controla se o jogo ainda ta rolando ou se ja acabou (perdeu ou venceu)

int ajusteVelocidade = 0; //em milissegundos: quanto o jogo ja alterou o tempo de derretimento
const int ajustePorAcerto = 500; //acertou = tempo entre subidas AUMENTA (derrete mais devagar)
const int ajustePorErro = 500; //errou = tempo entre subidas DIMINUI (derrete mais rapido)
const int tempoMinimo = 500; //trava de seguranca, pro tempo nunca ficar curto (ou negativo) demais

// MISSAO 6: controle do botao 
bool somLigado = true; //true = alarme sonoro pode tocar, false = mudo. Comeca ligado
int estadoBotaoAnterior = HIGH; //ultimo estado lido do botao (HIGH = solto, por causa do INPUT_PULLUP)

// ==========================================
// MISSAO 6: banco de perguntas (20 perguntas, guardadas na memoria Flash)
// ==========================================
//Sao 20 textos e o Arduino Uno so tem 2048 bytes de RAM, entao guardamos as perguntas
//na memoria Flash (PROGMEM), que tem 32KB livres, em vez de gastar RAM com elas.
const char pergunta00[] PROGMEM = "Qual gas e o principal responsavel pelo efeito estufa?\nA) Gas Carbonico (CO2)\nB) Oxigenio\nC) Nitrogenio";
const char pergunta01[] PROGMEM = "O que acontece com o nivel do mar quando as calotas polares derretem?\nA) Diminui\nB) Aumenta\nC) Fica igual";
const char pergunta02[] PROGMEM = "Qual dessas acoes ajuda a desacelerar o aquecimento global?\nA) Desmatamento\nB) Queima de carvao\nC) Reflorestamento";
const char pergunta03[] PROGMEM = "Energias solar e eolica, comparadas aos combustiveis fosseis, poluem...\nA) Muito menos\nB) A mesma coisa\nC) Muito mais";
const char pergunta04[] PROGMEM = "Usar bicicleta ou transporte publico em vez do carro particular...\nA) Aumenta a emissao de CO2\nB) Reduz a emissao de CO2\nC) Nao faz diferenca";
const char pergunta05[] PROGMEM = "Reciclar o lixo corretamente ajuda a reduzir a poluicao do planeta?\nA) Falso\nB) So reciclagem de vidro ajuda\nC) Verdadeiro";
const char pergunta06[] PROGMEM = "O derretimento das calotas polares afeta principalmente...\nA) Cidades costeiras no mundo todo\nB) Apenas os polos\nC) Nenhum lugar";
const char pergunta07[] PROGMEM = "Qual desses e um combustivel fossil?\nA) Energia solar\nB) Petroleo\nC) Energia eolica";
const char pergunta08[] PROGMEM = "O efeito estufa em excesso causa...\nA) Resfriamento global\nB) Nao tem efeito\nC) Aquecimento global";
const char pergunta09[] PROGMEM = "Reduzir o consumo de carne bovina ajuda a diminuir a emissao de gases do efeito estufa?\nA) Verdadeiro\nB) Falso\nC) So se parar 100%";
const char pergunta10[] PROGMEM = "O que sao energias renovaveis?\nA) Fontes que se esgotam rapido\nB) Fontes que se renovam naturalmente\nC) Apenas energia nuclear";
const char pergunta11[] PROGMEM = "O aumento do nivel do mar pode causar...\nA) Mais terra disponivel\nB) Nenhuma mudanca\nC) Inundacao de areas costeiras";
const char pergunta12[] PROGMEM = "Qual dessas atitudes ajuda a economizar agua?\nA) Banho mais curto\nB) Deixar a torneira aberta escovando os dentes\nC) Lavar a calcada com mangueira toda semana";
const char pergunta13[] PROGMEM = "O desmatamento de florestas tropicais...\nA) Ajuda a absorver mais CO2\nB) Libera CO2 e reduz a absorcao\nC) Nao afeta o clima";
const char pergunta14[] PROGMEM = "Um painel solar transforma...\nA) Vento em energia eletrica\nB) Agua em energia eletrica\nC) Luz do sol em energia eletrica";
const char pergunta15[] PROGMEM = "O plastico jogado no oceano...\nA) Pode levar centenas de anos pra se decompor\nB) Se decompoe em poucos dias\nC) Vira alimento natural pros peixes";
const char pergunta16[] PROGMEM = "Usar sacolas reutilizaveis em vez de sacolas plasticas descartaveis...\nA) Aumenta o lixo plastico\nB) Reduz o lixo plastico\nC) Nao faz diferenca";
const char pergunta17[] PROGMEM = "O Acordo de Paris tem como principal objetivo...\nA) Aumentar o uso de carvao\nB) Proibir energia solar\nC) Limitar o aquecimento global";
const char pergunta18[] PROGMEM = "Qual desses gases NAO e considerado um gas do efeito estufa?\nA) Gas Nobre (Argonio)\nB) Gas Carbonico (CO2)\nC) Metano (CH4)";
const char pergunta19[] PROGMEM = "Apagar luzes e desligar aparelhos que nao estao em uso...\nA) Aumenta o consumo de energia\nB) Economiza energia e reduz emissoes\nC) Nao influencia em nada";

const char* const tabelaPerguntas[] PROGMEM = {
  pergunta00, pergunta01, pergunta02, pergunta03, pergunta04,
  pergunta05, pergunta06, pergunta07, pergunta08, pergunta09,
  pergunta10, pergunta11, pergunta12, pergunta13, pergunta14,
  pergunta15, pergunta16, pergunta17, pergunta18, pergunta19
};
char respostaCorreta[] = {'A','B','C','A','B','C','A','B','C','A','B','C','A','B','C','A','B','C','A','B'};
//cada posicao do vetor "respostaCorreta" corresponde a mesma posicao da tabela de perguntas

const int total_perguntas = 20; //quantidade de perguntas no banco todo
const int perguntas_por_jogo = 5; //quantas perguntas sao sorteadas em cada partida
int ordemPerguntas[total_perguntas]; //depois de embaralhado, os primeiros "perguntas_por_jogo" sao os escolhidos
char bufferPergunta[170]; //buffer na RAM pra guardar 1 pergunta de cada vez 

// ==========================================
// MISSAO 6: sorteio das perguntas
// ==========================================
void sortearPerguntas(void) {
  int i; //contador do preenchimento
  int j; //posicao sorteada pra troca
  int temp; //auxiliar pra troca

  randomSeed(millis()); //semente do sorteio (muda a cada partida, ja que o tempo sempre avanca)

  //preenche o vetor com 0,1,2...19 (todas as perguntas do banco, em ordem)
  i = 0;
  while (i < total_perguntas) {
    ordemPerguntas[i] = i;
    i = i + 1;
  }

  //embaralha o vetor 
  i = total_perguntas - 1;
  while (i > 0) {
    j = random(0, i + 1); //sorteia uma posicao de 0 ate i
    temp = ordemPerguntas[i];
    ordemPerguntas[i] = ordemPerguntas[j];
    ordemPerguntas[j] = temp;
    i = i - 1;
  }
  //so os primeiros "perguntas_por_jogo" (5) dessa ordem embaralhada vao ser usados na partida
} // end sortearPerguntas

// ==========================================
// MISSAO 6: efeitos de buzzer + anel de LED (feedback do jogo)
// ==========================================
void piscarAnel(int r, int g, int b) {
  //acende o anel inteiro com uma cor, pra dar feedback visual do jogo
  int i;
  i = 0;
  while (i < NUM_LEDS) {
    pixels.setPixelColor(i, pixels.Color(r, g, b));
    i = i + 1;
  }
  pixels.show();
} // end piscarAnel

void efeitoAcerto(void) {
  piscarAnel(0, 255, 0); //anel fica verde
  tone(pinBUZZER, 1500, 150);
  delay(200);
  tone(pinBUZZER, 2200, 150);
  delay(200);
} // end efeitoAcerto

void efeitoErro(void) {
  piscarAnel(255, 0, 0); //anel fica vermelho
  tone(pinBUZZER, 300, 400);
  delay(400);
} // end efeitoErro

void efeitoVitoria(void) {
  piscarAnel(0, 255, 0);
  tone(pinBUZZER, 1500, 150);
  delay(200);
  tone(pinBUZZER, 1800, 150);
  delay(200);
  tone(pinBUZZER, 2200, 300);
  delay(350);
} // end efeitoVitoria

void efeitoGameOver(void) {
  piscarAnel(255, 0, 0);
  tone(pinBUZZER, 600, 300);
  delay(350);
  tone(pinBUZZER, 400, 300);
  delay(350);
  tone(pinBUZZER, 200, 500);
  delay(550);
} // end efeitoGameOver

// ==========================================
// MISSAO 6: botao liga/desliga o som (toggle)
// ==========================================
void verificarBotao(void) {
  int estadoBotaoAtual = digitalRead(pinBOTAO);

  if (estadoBotaoAtual == LOW && estadoBotaoAnterior == HIGH) {
    //detectou uma pressionada nova (transicao de solto pra pressionado)
    somLigado = !somLigado; //alterna: liga se tava desligado, desliga se tava ligado
    if (somLigado) {
      Serial.println("Som LIGADO.");
    } else {
      Serial.println("Som DESLIGADO.");
    }
  }

  estadoBotaoAnterior = estadoBotaoAtual;
} // end verificarBotao

// ==========================================
// MISSAO 6: funcoes do jogo educativo
// ==========================================
void enviarPergunta(void) {
  int indiceReal; //indice da pergunta escolhida dentro do banco de 20
  indiceReal = ordemPerguntas[perguntaAtual];

  //copia a pergunta da Flash pra RAM antes de imprimir
  strcpy_P(bufferPergunta, (char*)pgm_read_word(&(tabelaPerguntas[indiceReal])));

  Serial.println(" ");
  Serial.println("=======================");
  Serial.print("Pergunta ");
  Serial.print(perguntaAtual + 1);
  Serial.print("/");
  Serial.println(perguntas_por_jogo);
  Serial.println(bufferPergunta);
  Serial.println("Responda A, B ou C:");
} // end enviarPergunta

void verificarResposta(char resposta) {
  int indiceReal; //indice da pergunta escolhida dentro do banco de 20
  indiceReal = ordemPerguntas[perguntaAtual];

  if (resposta == respostaCorreta[indiceReal]) {
    //acertou = ganha ponto e o derretimento desacelera
    pontos = pontos + 1;
    ajusteVelocidade = ajusteVelocidade + ajustePorAcerto;
    Serial.println("Resposta certa! O planeta agradece.");
    efeitoAcerto();
  } else {
    //errou = perde vida e o derretimento acelera
    vidas = vidas - 1;
    ajusteVelocidade = ajusteVelocidade - ajustePorErro;
    Serial.print("Resposta errada! Era a opcao ");
    Serial.println(respostaCorreta[indiceReal]);
    efeitoErro();
  }

  Serial.print("Pontos: ");
  Serial.print(pontos);
  Serial.print(" | Vidas: ");
  Serial.println(vidas);

  if (vidas <= 0) {
    //acabaram as vidas, fim de jogo
    jogoAtivo = false;
    Serial.println(" ");
    Serial.println("FIM DE JOGO! O nivel do mar vai subir mais rapido agora...");
    Serial.println("Envie R para reiniciar o jogo.");
    efeitoGameOver();
  } else {
    perguntaAtual = perguntaAtual + 1;
    if (perguntaAtual >= perguntas_por_jogo) {
      //completou as 5 perguntas da partida com vidas sobrando = vitoria
      jogoAtivo = false;
      Serial.println(" ");
      Serial.print("VOCE VENCEU! Pontuacao final: ");
      Serial.println(pontos);
      Serial.println("Envie R para jogar de novo (com novas perguntas sorteadas).");
      efeitoVitoria();
    } else {
      enviarPergunta();
    }
  }
} // end verificarResposta

void reiniciarJogo(void) {
  //zera tudo e comeca o jogo de novo
  pontos = 0;
  vidas = 2;
  perguntaAtual = 0;
  ajusteVelocidade = 0;
  jogoAtivo = true;
  nivelMar = 0; //derretimento volta pro comeco tambem

  sortearPerguntas(); //sorteia um novo conjunto de 5 perguntas

  Serial.println(" ");
  Serial.println("Jogo reiniciado! Vamos salvar o planeta de novo.");
  enviarPergunta();
} // end reiniciarJogo

void setup() {
  Serial.begin(9600);
  pinMode(pinLED, OUTPUT);// led = saida
  pinMode(pinBUZZER, OUTPUT);// buzzer = saida
  pinMode(pinBOTAO, INPUT_PULLUP);// botao = entrada 

  pixels.begin();
  pixels.clear();

  //Configurando o FOR da media
  for (int i = 0; i < total_leituras; i++) {
    leituras[i] = 0;
  }

  // MISSAO 6: sorteia as 5 perguntas da partida e manda a mensagem de boas vindas
  sortearPerguntas();
  Serial.println("=== JOGO DO DEGELO ===");
  Serial.println("Responda as perguntas no Monitor Serial pra ajudar a desacelerar o derretimento!");
  Serial.println("Aperte o botao pra ligar/desligar o som do alarme.");
  Serial.println("Voce tem 2 vidas. Boa sorte!");
  enviarPergunta();
}
//Utilizamos um vetor para guardar as ultimas 3 leituras, armazenando o estado anterior.

// ==========================================
// 3 - Configurando a temperatura
// ==========================================
float lerTemperatura() {//utilizams float para numeros decimais
  soma_das_leituras -= leituras[indice_agora];//primeiramente, retiramos a temperatura mais antiga
  leituras[indice_agora] = analogRead(pinTemper);//Descobrimos a voltagem para que seja convertida em temperatura, 0.5 V = 0 graus
  soma_das_leituras += leituras[indice_agora];//Pegamos o novo valor e somamos ao acumulado
  indice_agora = (indice_agora + 1) % total_leituras; //Onde o "loop" e criado, passando para o proximo valor e divindo por 3 para voltar para o comeco depois

  int media = soma_das_leituras / total_leituras; //fazendo a MEDIA
  float voltagem = media * 5.0 / 1024.0;//Nessa etapa e' feito a conversao para descobrir quantos volts reais estao sendo enviados

  return (voltagem - 0.5) * 100.0;// Retorna em Graus Celsius
}

// ==========================================
// 4 - Teste da Missao 3
// ==========================================
void testar_missao3 (){
  Serial.println( "Iniciando teste"); //mostrar no serial monitor a frase
  digitalWrite (pinLED,HIGH); //liga o LED
  tone (pinBUZZER, 1000); // Liga o buzzer
  delay (2000); // espera 2 segundos
  digitalWrite(pinLED, LOW); // Desliga o LED
  noTone(pinBUZZER); // Silencia o Buzzer
  Serial.println("Teste finalizado"); //mostra escrito: teste finalizado
}

// ==========================================
// 5 - MISSÃO 4 + 5
// ==========================================
bool ehDia() {
  int luz = analogRead(pinLDR);//capta a quantidade de luz no ambiente
  int limite = analogRead(pinPOTEN); // Missão 5 (calibração manual)
  return (luz > limite);
}

// ==========================================
// 6 - Funcionamento da calota e dia/noite
// ==========================================
void alerta(float tempAtual) {
  bool dia = ehDia();// se a luz for maior que o limite do potenciometro, eh dia = TRUE
  // MISSAO 6: "somLigado" vem do botao agora (verificarBotao(), no loop)

  if (tempAtual > 0.0) {//se passar de 0 graus (calota derretendo)
    digitalWrite(pinLED, HIGH);//liga o LED de perigo

    //MISSÃO: buzzer só de dia
    if (dia && somLigado) {//se for de dia e o som nao tiver desligado no botao
      tone(pinBUZZER, 800);//toca o alarme
    } else {
      noTone(pinBUZZER);//senao, fica silencioso
    }
  } else {
    digitalWrite(pinLED, LOW);//desliga o LED
    noTone(pinBUZZER);//garante que o buzzer ta desligado
  }
}

// ==========================================
// 7- nivel do mar com dia e noite
// ==========================================
void atualizarNivelDoMar(float tempAtual) {
  bool dia = ehDia();

  //MISSÃO 4: noite = dobro do tempo
  int tempoSubida = dia ? 2000 : 4000;

  // MISSAO 6: aplica o efeito do jogo (acertos deixam mais lento, erros deixam mais rapido)
  tempoSubida = tempoSubida + ajusteVelocidade;
  if (tempoSubida < tempoMinimo) { //trava pra nao deixar o tempo curto (ou negativo) demais
    tempoSubida = tempoMinimo;
  }

  if (tempAtual > 0.0) {
    if (millis() - ultimoAumento > tempoSubida) {
      nivelMar++;
      ultimoAumento = millis();
      if (nivelMar > NUM_LEDS) {
        nivelMar = NUM_LEDS;
      }
    }
  }
}

// ==========================================
// 8- mostrar na roda com leds
// ==========================================
void mostrarNivelDoMar() {
  pixels.clear();
  for (int i = 0; i < nivelMar; i++) {
    pixels.setPixelColor(i, pixels.Color(0, 0, 255)); // cor azul dos leds
  }
  pixels.show();
}

// ==========================================
// 9- Ciclo Principal (Loop)
// ==========================================
void loop() {
  float tempAtual = lerTemperatura();//chama a temperatura calculada na media e guarda

  // MISSÃO 3 - imprime só quando apertar 's'
  if (Serial.available() > 0) { //le a letra qAue foi digitada
    tecla = Serial.read();
    if (tecla == 's' || tecla == 'S') {//se digitar s, mostra o status
      Serial.print("Temperatura: ");
      Serial.print(tempAtual);
      Serial.println(" C");//mostra a temperatura em celsius no monitor
    }

    // MISSAO 6: normaliza pra maiuscula (aceita "a" e "A", por exemplo)
    if (tecla == 'a') { tecla = 'A'; }
    if (tecla == 'b') { tecla = 'B'; }
    if (tecla == 'c') { tecla = 'C'; }
    if (tecla == 'r') { tecla = 'R'; }

    // MISSAO 6: enquanto o jogo tiver ativo, A/B/C respondem a pergunta atual
    if (jogoAtivo && (tecla == 'A' || tecla == 'B' || tecla == 'C')) {
      verificarResposta(tecla);
    } else if (!jogoAtivo && tecla == 'R') { //depois do fim de jogo, R reinicia
      reiniciarJogo();
    }

  } else if (tecla == 't') { //se digitar t, inicia o teste
    testar_missao3(); //chama a funcao de teste do buzzer e led
  }

  verificarBotao(); //NOVO - MISSAO 6: confere se o botao foi apertado (liga/desliga o som)

  alerta(tempAtual);
  atualizarNivelDoMar(tempAtual);
  mostrarNivelDoMar();
  delay(200);//espera um pouco pro simulador nao travar
}
