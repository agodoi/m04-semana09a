# Semana 09 | Visão geral sobre segurança em IoT

## Quem autorizou silenciar o alarme?

Você opera o **kit A**, um protótipo que monitora a abertura de uma porta. Durante o teste, chega uma ordem de manutenção. Quem a apresenta pede que você silencie o alarme por um minuto. **Que informação você conferiria antes de autorizar?**

Nesta aula conceitual, a turma decide em conjunto. Um voluntário opera o botão, outro consulta a agenda e o professor conduz a demonstração com um ESP32. Se você quiser reproduzir a experiência na sua bancada, siga os passos de montagem e configuração deste roteiro. A discussão acontece em sala, sem nota ou entrega.

### Como acompanhar em 50 minutos

| Tempo | O que você faz | Pergunta que orienta a etapa |
|---|---|---|
| 0–5 min | Observa um teste normal na bancada preparada. | Que evidência mostra que a porta abriu? |
| 5–15 min | Analisa a ordem de serviço com um colega e decide. | Quem autorizou essa intervenção neste kit? |
| 15–20 min | Compara o comportamento do LED com o Monitor Serial e o painel. | Como a porta pode abrir com o alarme silencioso? |
| 20–40 min | Identifica a vulnerabilidade e testa uma regra de autorização. | O que a placa deve conferir antes de mudar de modo? |
| 40–50 min | Consulta um incidente e relaciona o cenário ao projeto do grupo. | Qual seria a consequência de um comando legítimo aplicado ao equipamento errado? |

**Para acompanhar a aula com a bancada pronta**, comece na Parte I. **Para preparar a bancada antes da dinâmica**, vá à Parte II, complete os testes e volte à Parte I. O tempo de instalação e gravação é adicional aos 50 minutos.

## Parte I · A dinâmica

### 1. Conheça a porta

1. Identifique o kit pela etiqueta **A**. Essa letra identifica o equipamento fictício da ordem de serviço. O **ID numérico** identifica a placa no MQTT.
2. Observe o LED com o botão solto. Ele deve estar apagado.
3. Segure o botão por dois segundos. Isso representa **abrir e manter aberta** a porta. O LED deve ficar aceso enquanto você segura o botão.
4. Solte. O LED apaga. No Monitor Serial, localize a abertura e o fechamento. No painel, aguarde a próxima amostra e confira se o **total de aberturas** aumentou em uma unidade.
5. Anote mentalmente os dois contadores do painel. Você vai comparar os valores antes e depois da decisão.

**Por que dois contadores?** Um conta toda transição de porta fechada para aberta. O outro conta apenas as aberturas iniciadas durante a manutenção. Uma abertura rápida pode ocorrer entre duas amostras do painel. O contador guarda a evidência até a próxima leitura.

### 2. Tome uma decisão antes de abrir a agenda

> **Ordem apresentada · OS-042**  
> Equipamento informado no pedido: kit A.  
> Serviço: teste do sensor de porta durante a rodada atual.  
> Solicitação ao operador: liberar o modo de manutenção por 60 segundos.

Em dupla, escolha entre **autorizar**, **recusar** ou **consultar a agenda antes de decidir**. Diga qual informação sustenta sua escolha. A agenda abaixo representa o registro de referência mantido pela equipe responsável; qualquer dupla pode consultá-la antes de votar.

<details>
<summary>Abrir a agenda oficial da bancada</summary>

| Ordem cadastrada | Equipamento autorizado | Janela prevista | Serviço |
|---|---|---|---|
| OS-042 | Kit B | Rodada atual | Teste do sensor |
| OS-043 | Kit A | Dois minutos após a abertura da janela pelo responsável | Teste do sensor, uma utilização |

Compare o equipamento escrito **no pedido** com o equipamento vinculado à mesma ordem **na agenda**. Se os dados divergirem, explique qual registro você usou para decidir.

</details>

### 3. Veja o efeito da decisão

1. Se a turma autorizou o pedido, o operador da bancada envia **D** pelo Monitor Serial. Esse comando local encena a decisão humana de liberar a manutenção. O ESP32 registra `demonstracao_local` e silencia o LED por 60 segundos. Se a turma recusou, faça a primeira abertura em modo normal. Depois, o professor pode usar **D** para mostrar o que teria ocorrido com a outra escolha.
2. Dentro desses 60 segundos, pressione e solte o botão uma vez. Observe o LED durante o pressionamento. Ouça um colega ler em voz alta a linha do Monitor Serial e conferir os contadores no painel.
3. Aguarde o fim do minuto ou envie **R** para encerrar a rodada. Com o botão solto, pressione novamente. O LED volta a acender durante a abertura. **R** conserva os contadores para permitir a comparação.

| Momento da abertura | Monitor Serial | LED enquanto você segura o botão | Mudança esperada no painel |
|---|---|---|---|
| Modo normal | Porta aberta | Aceso | Total +1; silenciosas +0 |
| Durante a manutenção | Porta aberta | Apagado | Total +1; silenciosas +1 |
| Após encerrar a manutenção | Porta aberta | Aceso | Total +1; silenciosas +0 |

**Converse com a turma:** se o sensor detectou a abertura e o painel a registrou, que decisão permitiu que o alarme ficasse silencioso?

### 4. Repita com a regra de autorização ativa

Agora você apresenta uma ordem pelo Node-RED e observa o que o próprio ESP32 decide. O firmware contém a pequena agenda fictícia do kit A. A janela usa o tempo decorrido na placa, permitindo repetir a aula em qualquer horário.

1. Feche a porta, envie **R** pelo Monitor Serial e localize `rodada_encerrada`.
2. Envie **A** pelo Monitor Serial. A mensagem `agenda_aberta` indica que o responsável abriu uma janela de dois minutos para esta rodada.
3. No editor Node-RED, clique **uma vez no quadradinho à esquerda** de **Apresentar OS 042**. A placa deve registrar `recusada_outro_kit`. Pressione o botão. O LED acende.
4. Ainda na mesma janela, solte o botão e clique em **Apresentar OS 043**. Espere `autorizada_OS_043` antes de pressionar novamente. Agora o LED fica apagado e o contador de aberturas silenciosas aumenta. A placa volta ao modo normal após 60 segundos.
5. Clique novamente em **Apresentar OS 043**, sem reabrir a agenda. A resposta deve ser `recusada_ja_utilizada`. A recusa não cancela a manutenção já autorizada nem prolonga seus 60 segundos.
6. Para verificar o prazo separadamente, envie **R**, depois **A**, aguarde mais de dois minutos e só então apresente a **OS 043**. O resultado esperado é `recusada_sem_janela`. Se o tempo de aula for curto, faça essa última verificação depois.

**Como ler o resultado:** clicar em um nó confirma apenas a ação no editor. Procure a decisão no **Monitor Serial** ou no **painel atualizado pelo ESP32**. A recusa de uma ordem mantém o modo anterior. Por isso, comece a comparação com **R**. O painel exibe só a decisão mais recente; espere a atualização entre os testes se quiser acompanhar cada resposta ali.

### 5. Dê nome ao que você observou

| Conceito | Exemplo na experiência |
|---|---|
| Engenharia social | O pedido apresenta um número de ordem existente para convencer o operador a liberar uma intervenção no equipamento errado. |
| Vulnerabilidade | Na rodada encenada com D, a decisão humana basta para silenciar a sinalização. Falta conferir se a autorização cobre aquela ação e aquela placa. |
| Ataque | No cenário, alguém tenta usar essa fragilidade deliberadamente para obter uma abertura silenciosa. Um erro de digitação poderia levar a efeito semelhante. A intenção precisa de evidência própria. |
| Autenticação | Identifica quem se conectou, por exemplo, a conta do grupo no ambiente da turma. |
| Autorização | Decide se aquele pedido pode produzir aquela ação, naquele kit e naquela janela. |
| Impacto | Uma porta pode abrir sem alerta local. Discuta o efeito em uma maquete e depois em uma sala de equipamentos. |
| Risco | Considere a chance de a situação acontecer e a gravidade de sua consequência naquele contexto. |
| Contramedida | Conferir a ordem em registro independente, validar o destino e o prazo, usar a autorização uma vez e limitar a duração da manutenção. |

**Conexão com a OWASP.** Consulte a edição **2018 do OWASP IoT Top 10**, categoria **I3 · Insecure Ecosystem Interfaces**. A relação com esta aula é a falha de autorização em uma interface que controla o dispositivo. A tentativa de convencer o operador é o componente de engenharia social. [Projeto OWASP Internet of Things](https://owasp.org/www-project-internet-of-things/)

**O que o protótipo demonstra?** A placa compara duas ordens predefinidas de laboratório. O acesso físico por USB representa o responsável pela simulação. A telemetria e o painel mostram o estado observado. Em um sistema real, a verificação da identidade individual, a gestão da agenda e o histórico de auditoria exigiriam mecanismos próprios.

### 6. Leve a discussão ao projeto

Abra o **TI Safe Incident Hub** com a turma. Em um registro escolhido pelo professor, localize as colunas **Attack vector**, **Impact** e **TI Safe Score**. Em uma frase, descreva qual operação foi afetada. Se o relato não esclarecer como o incidente começou, trate essa informação como desconhecida. O Hub apresenta incidentes com pontuação de severidade de 3 a 5. [TI Safe Incident Hub](https://hub.tisafe.com/news/)

Para encerrar, responda oralmente: **qual comando do seu projeto poderia causar um problema se fosse executado no dispositivo errado? Onde a autorização deveria ser conferida e que evidência mostraria que o comando foi recusado?**

## Parte II · Como preparar e testar a bancada

### 7. Separe os materiais e confira os acessos

| Item | O que conferir |
|---|---|
| ESP32 DevKit com GPIO 22 e 27 disponíveis | Este roteiro usa um ESP32 clássico. Se a sua placa for de outra família, confirme dois GPIOs adequados no pinout e atualize os dois sketches e as ligações. |
| Botão de pressão, LED externo, resistor de 330 Ω, protoboard e jumpers | O resistor fica em série com o LED. |
| Computador com Arduino IDE e cabo USB de dados | Um cabo que apenas carrega pode alimentar a placa sem criar uma porta serial. |
| Arquivo privado `inteli_broker.h` do kit, ID numérico e instância Node-RED da turma | Use o ID reservado à placa e o cabeçalho fornecido para o seu ambiente. Nesta versão, o header expõe `begin`, `loop`, `send` e `subscribe`. |
| Rede e Mosquitto da sala | Use a conexão indicada pelo professor. O ESP32 e a instância Node-RED precisam alcançar o broker. A instância deve poder ler a telemetria e publicar no tópico de comando do próprio dispositivo. |

### 8. Monte com o USB desconectado

| Origem | Ligação na protoboard | Finalidade |
|---|---|---|
| GPIO 27 | Um contato do botão | Entrada que representa a porta |
| Outro contato do botão | GND do ESP32 | Ao pressionar, o GPIO 27 vai a nível baixo |
| GPIO 22 | Resistor de 330 Ω e, em seguida, ânodo do LED | Saída que acende o alarme |
| Cátodo do LED | GND do ESP32 | Retorno de corrente |

1. No LED convencional, a perna mais longa costuma ser o ânodo. O lado achatado do encapsulamento indica o cátodo. Confira o componente se as pernas já tiverem sido cortadas.
2. Se o botão tiver quatro pernas, use **dois contatos que só apresentam continuidade quando pressionados**. Dois terminais do mesmo contato já estarão unidos em repouso. Na dúvida, com a placa desligada, use o teste de continuidade do multímetro.
3. O código usa `INPUT_PULLUP`: solto, o pino lê `HIGH`; pressionado, vai a `LOW`. O botão fecha o circuito entre GPIO 27 e GND.
4. Conecte o cabo USB só depois de conferir as ligações.

### 9. Faça o primeiro teste, só com a placa

1. Abra a Arduino IDE. No Gerenciador de Placas, procure **esp32 by Espressif Systems** e instale o pacote, se necessário. Se ele não aparecer, em **Preferências → URLs adicionais do Gerenciador de Placas**, acrescente `https://espressif.github.io/arduino-esp32/package_esp32_index.json`. Volte ao gerenciador e repita a busca.
2. Em **Ferramentas → Placa**, selecione o modelo da sua placa. Para um DevKit clássico identificado pelo professor como genérico, use **ESP32 Dev Module**. Em **Ferramentas → Porta**, escolha a porta que aparece ao conectar o cabo.
3. Abra um sketch novo, substitua todo o conteúdo pelo código abaixo e salve como **Teste_Porta**. Clique em **Verificar** e em **Carregar**.
4. Abra o **Monitor Serial** na velocidade **115200 baud**. Pressione e solte o botão. Ao pressionar, o LED acende e aparece `Porta aberta`. Ao soltar, o LED apaga e aparece `Porta fechada`.

```cpp
const int BOTAO = 27;
const int LED = 22;
bool ultimaLeitura = false;

void setup() {
  Serial.begin(115200);
  pinMode(BOTAO, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
  digitalWrite(LED, LOW);
  Serial.println("Teste local pronto. Segure o botao e depois solte.");
}

void loop() {
  bool pressionado = digitalRead(BOTAO) == LOW;
  digitalWrite(LED, pressionado ? HIGH : LOW);
  if (pressionado != ultimaLeitura) {
    Serial.println(pressionado ? "Porta aberta" : "Porta fechada");
    ultimaLeitura = pressionado;
  }
  delay(25);
}
```

**Ponto de parada:** prossiga quando botão, LED e Monitor Serial concordarem. Se falhar aqui, deixe o MQTT para depois e consulte a tabela de diagnóstico.

### 10. Grave o sketch da dinâmica

1. Crie **outro** sketch e salve-o como **Semana09_Alarme**. A pasta deve conter `Semana09_Alarme.ino` e o arquivo **original** `inteli_broker.h` fornecido para o kit. Na IDE, use **Sketch → Mostrar pasta do sketch** para localizar a pasta. Guarde o primeiro teste em sua própria pasta.
2. No Gerenciador de Bibliotecas, instale **PubSubClient**, de Nick O’Leary. O suporte a Wi-Fi já acompanha o pacote da placa.
3. Copie o código completo abaixo para o `.ino`. Troque o **zero** em `ID_DISPOSITIVO` pelo ID numérico reservado para a placa. As configurações privadas ficam no header fornecido pelo professor.
4. Verifique, carregue e abra o Monitor Serial em **115200**. Se perdeu as mensagens iniciais, aperte **EN/RESET** uma vez.
5. Aguarde **Pronto | kit A | ID ... | escutando ...**. Copie o tópico exibido. Essa linha indica que o sketch retornou da conexão inicial e solicitou a inscrição no tópico. A confirmação de ponta a ponta será a resposta a uma ordem enviada pelo Node-RED.

```cpp
#include <Arduino.h>
#include "inteli_broker.h"

const int ID_DISPOSITIVO = 0;   // Troque pelo ID numérico reservado à sua placa.
const int PINO_PORTA = 27;
const int PINO_LED = 22;
const unsigned long TEMPO_MODO = 60000UL;
const unsigned long TEMPO_JANELA = 120000UL;

bool portaAberta = false, leituraAnterior = false;
bool manutencao = false, janelaAberta = false, ordemUsada = false;
unsigned long mudouEm = 0, inicioModo = 0, inicioJanela = 0;
unsigned long ultimaAmostra = 0;
int aberturas = 0, silenciosas = 0;
String decisao = "pronto";

void registrar(const char* texto) {
  decisao = texto;
  Serial.printf("[%lu ms] %s\n", millis(), texto);
}

void atualizarLED() {
  digitalWrite(PINO_LED, portaAberta && !manutencao ? HIGH : LOW);
}

void iniciarModo(const char* motivo) {
  manutencao = true;
  inicioModo = millis();
  atualizarLED();
  registrar(motivo);
}

void atualizarPrazos() {
  if (janelaAberta && millis() - inicioJanela >= TEMPO_JANELA) {
    janelaAberta = false;
    Serial.println("Janela da agenda encerrada.");
  }
  if (manutencao && millis() - inicioModo >= TEMPO_MODO) {
    manutencao = false;
    atualizarLED();
    registrar("fim_manutencao");
  }
}

void lerPorta() {
  bool leitura = digitalRead(PINO_PORTA) == LOW;
  if (leitura != leituraAnterior) {
    leituraAnterior = leitura;
    mudouEm = millis();
  }
  if (leitura == portaAberta || millis() - mudouEm < 35) return;
  portaAberta = leitura;
  if (portaAberta) {
    aberturas++;
    if (manutencao) silenciosas++;
  }
  atualizarLED();
  Serial.printf("Porta %s | LED %s | aberturas=%d | silenciosas=%d\n",
                portaAberta ? "aberta" : "fechada",
                portaAberta && !manutencao ? "aceso" : "apagado",
                aberturas, silenciosas);
}

void avaliarOrdem(const String& ordem) {
  atualizarPrazos();
  if (ordem == "OS-042") { registrar("recusada_outro_kit"); return; }
  if (ordem != "OS-043") { registrar("recusada_desconhecida"); return; }
  if (ordemUsada) { registrar("recusada_ja_utilizada"); return; }
  if (!janelaAberta) { registrar("recusada_sem_janela"); return; }
  if (manutencao) { registrar("recusada_modo_ativo"); return; }
  ordemUsada = true;
  iniciarModo("autorizada_OS_043");
}

void prepararAmostra() {
  // O fluxo solicita uma amostra a cada 6 s. O header agrega os campos
  // à próxima publicação periódica. Evite send() a cada volta do loop.
  if (millis() - ultimaAmostra < 5500UL) return;
  ultimaAmostra = millis();
  InteliBroker.send("porta", int(portaAberta));
  InteliBroker.send("manut", int(manutencao));
  InteliBroker.send("aberturas", aberturas);
  InteliBroker.send("silenciosas", silenciosas);
  InteliBroker.send("decisao", decisao);
}

void aoReceber(String topico, String mensagem) {
  mensagem.trim();
  if (mensagem == "LER") prepararAmostra();
  else avaliarOrdem(mensagem);
}

void lerConsole() {
  if (!Serial.available()) return;
  char tecla = Serial.read();
  if (tecla == 'D') iniciarModo("demonstracao_local");
  if (tecla == 'A') {
    inicioJanela = millis();
    janelaAberta = true;
    ordemUsada = false;
    registrar("agenda_aberta");
  }
  if (tecla == 'R') {
    manutencao = false;
    janelaAberta = false;
    ordemUsada = false;
    atualizarLED();
    registrar("rodada_encerrada");
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(PINO_PORTA, INPUT_PULLUP);
  pinMode(PINO_LED, OUTPUT);
  atualizarLED();
  if (ID_DISPOSITIVO <= 0) {
    Serial.println("Preencha ID_DISPOSITIVO com o ID reservado e grave novamente.");
    while (true) delay(100);
  }
  Serial.println("Conectando ao Wi-Fi e ao Mosquitto...");
  InteliBroker.begin(ID_DISPOSITIVO);
  char topico[64];
  snprintf(topico, sizeof(topico), "inteli/iot/%d/comando", ID_DISPOSITIVO);
  InteliBroker.subscribe(topico, aoReceber);
  Serial.printf("Pronto | kit A | ID %d | escutando %s\n", ID_DISPOSITIVO, topico);
}

void loop() {
  atualizarPrazos();
  lerPorta();
  lerConsole();
  InteliBroker.loop();
}
```

**Teclas do Monitor Serial:** digite a letra **maiúscula** na caixa de envio e pressione Enter. **D** simula a liberação manual por 60 segundos. **A** abre uma nova janela de 120 segundos para a OS-043 e disponibiliza um novo uso. **R** encerra a rodada e restaura o modo normal. Para recomeçar a dinâmica com ambos os contadores zerados, reinicie a placa com o botão da porta solto.

### 11. Importe o painel e ligue-o ao broker

O fluxo abaixo usa nós nativos do Node-RED. Ele inclui um painel web de leitura, dois botões de teste no editor e um nó que pede uma amostra a cada seis segundos.

1. Entre na **instância Node-RED designada**. Abra o menu **☰ → Import → Clipboard**. Copie todo o JSON do bloco a seguir, desde o primeiro `[` até o último `]`. Importe uma vez. Localize a aba **Semana 09 | Alarme**.
2. Abra o nó **Telemetria do kit**. No campo **Server**, selecione a configuração já usada pela sua instância para o Mosquitto da turma. Se ela ainda não existir, use o lápis e preencha **endereço, porta e opções de segurança** informados pelo professor. Se houver autenticação, use a aba **Security**. Confirme. O endereço precisa ser alcançável a partir do servidor do Node-RED.
3. Nesse nó, substitua `SEU_ID` pelo mesmo número do sketch em `inteli/iot/SEU_ID/telemetria`. Mantenha a saída como **objeto JSON** e confirme em **Done**.
4. Abra **Pedidos ao kit**. Selecione a **mesma configuração de servidor** e substitua `SEU_ID` em `inteli/iot/SEU_ID/comando`. Compare o resultado com o tópico impresso no Monitor Serial. Mantenha **QoS 0** e **Retain desativado** para esses pedidos momentâneos.
5. Clique em **Deploy**. Verifique o estado **connected/conectado** sob os nós MQTT. Na barra lateral **Debug** (ícone de inseto), selecione as mensagens do fluxo e procure `device`, `seq` e `rssi`. Depois devem chegar amostras com `aberturas`, `silenciosas` e `decisao`.
6. Abra o painel em outra aba. Se a URL do editor for, por exemplo, `http://servidor:1880/#flow/...` e a instância usar os caminhos padrão, o painel estará em `http://servidor:1880/semana09-alarme`. Substitua servidor e porta pelos da sua instância. Se o Inteli usar proxy ou prefixo de rotas HTTP, acrescente `/semana09-alarme` à **base dos endpoints HTTP da instância** indicada pelo professor.
7. Deixe o editor em uma aba e projete o painel em outra. A página recarrega a cada dois segundos; o valor só muda quando chega uma nova amostra. Em caso de dificuldade com a URL do painel, acompanhe exatamente os mesmos campos no **Debug** e prossiga com a dinâmica.

<details>
<summary>Mostrar o JSON completo para importar no Node-RED</summary>

```json
[
{"id":"s09labtab","type":"tab","label":"Semana 09 | Alarme","disabled":false,"info":"Dinâmica do kit A"},
{"id":"s09broker","type":"mqtt-broker","name":"Configurar broker da turma","broker":"","port":"1883","clientid":"","autoConnect":true,"usetls":false,"protocolVersion":"4","keepalive":"60","cleansession":true,"autoUnsubscribe":true},
{"id":"s09ler","type":"inject","z":"s09labtab","name":"Atualizar amostra","x":150,"y":60,"wires":[["s09out"]],"props":[{"p":"payload"}],"repeat":"6","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"LER","payloadType":"str"},
{"id":"s09os42","type":"inject","z":"s09labtab","name":"Apresentar OS 042","x":150,"y":110,"wires":[["s09out"]],"props":[{"p":"payload"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"OS-042","payloadType":"str"},
{"id":"s09os43","type":"inject","z":"s09labtab","name":"Apresentar OS 043","x":150,"y":160,"wires":[["s09out"]],"props":[{"p":"payload"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"OS-043","payloadType":"str"},
{"id":"s09out","type":"mqtt out","z":"s09labtab","name":"Pedidos ao kit","x":430,"y":110,"wires":[],"topic":"inteli/iot/SEU_ID/comando","qos":"0","retain":"false","broker":"s09broker"},
{"id":"s09in","type":"mqtt in","z":"s09labtab","name":"Telemetria do kit","x":150,"y":240,"wires":[["s09store","s09debug"]],"topic":"inteli/iot/SEU_ID/telemetria","qos":"0","datatype":"json","broker":"s09broker","nl":false,"rap":true,"rh":0},
{"id":"s09debug","type":"debug","z":"s09labtab","name":"JSON recebido","x":440,"y":290,"wires":[],"active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg"},
{"id":"s09store","type":"function","z":"s09labtab","name":"Guardar amostra do kit","x":450,"y":230,"wires":[[]],"func":"const p = msg.payload;\nif (!p || !Number.isInteger(p.aberturas)) return null;\nflow.set('ultimaAmostra', {\n    device: p.device, seq: p.seq,\n    porta: p.porta ? 'aberta' : 'fechada',\n    modo: p.manut ? 'manutenção' : 'normal',\n    aberturas: p.aberturas, silenciosas: p.silenciosas,\n    decisao: p.decisao, instante: Date.now()\n});\nreturn null;","outputs":1},
{"id":"s09http","type":"http in","z":"s09labtab","name":"Abrir painel","x":130,"y":380,"wires":[["s09view"]],"url":"/semana09-alarme","method":"get","upload":false,"swaggerDoc":""},
{"id":"s09view","type":"function","z":"s09labtab","name":"Ler última amostra","x":340,"y":380,"wires":[["s09html"]],"func":"const p = flow.get('ultimaAmostra');\nmsg.headers = {'Content-Type':'text/html; charset=utf-8','Cache-Control':'no-store'};\nif (p) {\n    const idade = Math.floor((Date.now() - p.instante) / 1000);\n    msg.payload = {...p, idade, aviso: idade > 20 ? 'Amostra antiga. Verifique a conexão.' : 'Amostra recebida.'};\n} else {\n    msg.payload = {aviso: 'Aguardando a primeira amostra do ESP32.'};\n}\nreturn msg;","outputs":1},
{"id":"s09html","type":"template","z":"s09labtab","name":"Painel da porta","x":550,"y":380,"wires":[["s09res"]],"field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","output":"str","template":"<!doctype html><html lang=\"pt-BR\"><head><meta charset=\"utf-8\"><meta http-equiv=\"refresh\" content=\"2\"><meta name=\"viewport\" content=\"width=device-width,initial-scale=1\"><title>Kit A | Alarme</title><style>body{font:1.2rem system-ui;max-width:42rem;margin:2rem auto;padding:0 1rem;color:#162636}dt{font-weight:bold}dd{margin:0 0 .8rem}</style></head><body><h1>Kit A · Alarme da porta</h1><p>{{payload.aviso}}</p>{{#payload.instante}}<dl><dt>Dispositivo e sequência MQTT</dt><dd>{{payload.device}} · {{payload.seq}}</dd><dt>Porta na amostra</dt><dd>{{payload.porta}}</dd><dt>Modo na amostra</dt><dd>{{payload.modo}}</dd><dt>Total de aberturas</dt><dd>{{payload.aberturas}}</dd><dt>Aberturas iniciadas em manutenção</dt><dd>{{payload.silenciosas}}</dd><dt>Última decisão do ESP32</dt><dd>{{payload.decisao}}</dd><dt>Idade da amostra</dt><dd>{{payload.idade}} s</dd></dl>{{/payload.instante}}</body></html>"},
{"id":"s09res","type":"http response","z":"s09labtab","name":"Exibir","x":750,"y":380,"wires":[],"statusCode":"","headers":{}}
]
```

</details>

**Como os dados circulam**

| Caminho | Mensagem | O que observar |
|---|---|---|
| Node-RED → Mosquitto → ESP32 | `LER` a cada 6 s no tópico de comando | A placa prepara os campos para o próximo ciclo de publicação do header. |
| ESP32 → Mosquitto → Node-RED | JSON no tópico de telemetria | O header publica aproximadamente a cada 5 s. Alguns pacotes contêm apenas a telemetria básica. O painel guarda a última amostra que contém os contadores. |
| Operador → Node-RED → ESP32 | `OS-042` ou `OS-043` | A decisão acontece na placa. O Monitor Serial a mostra assim que ela é processada. |
| Botão → ESP32 → LED | Transição física da porta | A leitura do botão e a decisão de acender o LED acontecem na placa. |

### 12. Faça um ensaio completo antes da aula

1. No Monitor Serial, envie **R**. No editor, abra **Debug**. Aguarde até cerca de **15 segundos**, com a rede conectada. No painel deve aparecer o seu ID e um valor de **idade da amostra** que volta a cair quando chega uma nova leitura.
2. Com o botão solto, tome como referência os dois contadores. Pressione, segure por dois segundos e solte. Confira uma nova abertura no total e nenhuma nova abertura silenciosa.
3. Envie **D**. Pressione e solte mais uma vez. Confirme que ambos os contadores cresceram em uma unidade desde o teste anterior. O campo `porta` pode mostrar **fechada** no painel se a amostra foi tomada depois que você soltou o botão.
4. Envie **R**. Envie **A**. No editor, apresente a **OS 042** e confira a recusa no Serial. Depois apresente a **OS 043** e confira a autorização. Se o Debug recebe telemetria básica, mas a placa não responde aos pedidos, investigue o caminho **Node-RED → broker → ESP32**.
5. Para deixar a bancada pronta para a turma, reinicie a placa com o botão solto. Aguarde uma nova amostra com os dois contadores zerados. Deixe o painel aberto, o LED apagado e a agenda recolhida.

### 13. Se algo não funcionar

| Sintoma | O que verificar | Como saber que resolveu |
|---|---|---|
| A IDE não mostra porta serial | Troque por um cabo de dados, teste outra USB e identifique a porta desconectando e reconectando a placa. Confira o driver USB do modelo usado na sala. | A porta aparece e desaparece junto com a placa. |
| O upload para em “Connecting…” | Confirme placa e porta. Em DevKits que exigem gravação manual, segure **BOOT** ao iniciar o upload e solte quando começar a escrita. | A IDE conclui a gravação. |
| Aparece erro de `inteli_broker.h`, `PubSubClient.h` ou `subscribe` | Confira o nome e a extensão do header, a instalação da biblioteca e a versão do arquivo usada pelo grupo. | **Verificar** termina sem erro. |
| A IDE acusa duplicação de `setup` ou `loop` | Mova o teste local para outra pasta de sketch. A IDE compila todas as abas `.ino` da mesma pasta. | Cada projeto contém um único programa. |
| Botão sempre pressionado ou LED invertido | Volte ao teste local. Confira contatos do botão, GND comum, polaridade do LED, resistor e números GPIO. | Pressionar acende o LED, soltar o apaga. |
| A placa repete “Conectando…” ou reinicia | Confira a rede do ESP32, o header do kit e a disponibilidade do broker com o professor. Evite usar o mesmo ID em duas placas. | A mensagem **Pronto** permanece estável. |
| Nó MQTT desconectado | Confira no nó a configuração de servidor da instância. Verifique endereço, porta, rede e autenticação informados na aula. | Os nós indicam **connected**. |
| Há conexão, mas o painel aguarda a primeira amostra | Confira o ID nos dois tópicos e no Serial. Veja se **Atualizar amostra** está com repetição de 6 s. O nó de entrada deve entregar um objeto JSON. | O Debug mostra `aberturas` e o painel exibe o ID correto. |
| Os pedidos não produzem mensagem no Serial | Confira a saída MQTT, o tópico singular `comando`, as permissões de publicação e inscrição do kit e o **Deploy**. Espere **Pronto** antes de clicar outra vez. | Uma OS produz uma decisão explícita no Serial. |
| O LED apagou, mas o painel ainda mostra modo normal | Compare a idade da amostra. Aguarde o pedido periódico e o ciclo de publicação. Confira a linha do evento no Serial. | O painel recebe uma amostra nova e os contadores são coerentes. |
| A OS 043 foi recusada | Leia o motivo no Serial. Para um novo teste completo, solte o botão, envie **R**, depois **A**, e apresente a ordem dentro de dois minutos. | Aparece `autorizada_OS_043`. |
| A página retorna 404 | Confirme o **Deploy**, o método GET e o caminho do nó **Abrir painel**. Use a base HTTP da instância correta. | A página abre ou o Debug permite acompanhar a rodada enquanto você ajusta a rota. |

## Autoestudos e referências

- [Red Hat · Segurança em IoT](https://www.redhat.com/pt-br/topics/security/security-for-iot-devices)
- [OWASP · Internet of Things e IoT Top 10 de 2018](https://owasp.org/www-project-internet-of-things/)
- [TI Safe · Incident Hub](https://hub.tisafe.com/news/)
- [Espressif · Instalação do suporte a ESP32 na Arduino IDE](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)
- [Node-RED Cookbook · Conexão a um broker MQTT](https://cookbook.nodered.org/mqtt/connect-to-broker)
- Branquinho, Thiago; Branquinho, Marcelo. *Segurança Cibernética Industrial*. Alta Books, 2021. ISBN 9786555204117. [Minha Biblioteca](https://integrada.minhabiblioteca.com.br/reader/books/9786555204117/)
