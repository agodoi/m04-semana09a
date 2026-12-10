# Semana 09 | É possível ler uma senha no tráfego MQTT?

Nesta aula, você vai montar **um botão no ESP32**. Ao pressioná-lo, a placa cria uma senha fictícia de seis dígitos e a envia como dado de uma aplicação. Seu desafio é descobrir os seis dígitos no **Wireshark** antes de abrir a mensagem recebida pelo **Node-RED**. A senha muda a cada rodada e serve exclusivamente para esta simulação.

Você vai observar uma **exposição de informação em texto claro**. A placa publica a senha fictícia no conteúdo da mensagem MQTT, chamado *payload*. As credenciais de acesso ao Wi-Fi e ao broker continuam no ambiente privado do grupo. A atividade é demonstrativa, sem nota ou entrega.

## 1. Prepare a bancada

Separe um ESP32 DevKit clássico, cabo USB de dados, protoboard, botão e dois jumpers. Use o arquivo privado `inteli_broker.h` e o ID numérico já atribuídos ao seu dispositivo.

**Para este teste, execute o Node-RED e o Wireshark no mesmo notebook.** O ESP32 publica no Mosquitto do kit. O Mosquitto encaminha a mensagem ao Node-RED do notebook. É nessa segunda conexão, da qual seu notebook participa, que você vai observar a mensagem. Abrir no navegador o editor do Node-RED hospedado no Raspberry Pi deixa a conexão MQTT no Raspberry.

Antes de começar, confirme que o notebook alcança o endereço do Mosquitto fornecido pelo professor e que a bancada usa **MQTT sobre TCP sem TLS** para a demonstração. Use uma instância local do Node-RED dedicada à aula, assinando somente o tópico da sua placa.

## 2. Monte o botão e grave o ESP32

1. Com o USB desconectado, ligue o **GPIO 27** a um contato do botão e o **GND** ao outro. Escolha dois contatos que só se conectam quando o botão é pressionado. O sketch usa o resistor interno de pull-up.
2. Conecte o USB. Na Arduino IDE, crie o sketch `Semana09_Senha` e coloque o arquivo `inteli_broker.h` na mesma pasta do `.ino`. Use a biblioteca **PubSubClient**, de Nick O’Leary, como nas semanas anteriores.
3. Cole o código abaixo. Substitua o **0** em `ID_DISPOSITIVO` pelo número reservado à sua placa. Selecione a placa e a porta USB, carregue o sketch e abra o Monitor Serial em **115200 baud**.
4. Aguarde **“Pronto. Aguarde a captura antes de pressionar.”** Deixe o botão solto até o passo 4.

```cpp
#include <Arduino.h>
#include <esp_system.h>
#include "inteli_broker.h"

const int ID_DISPOSITIVO = 0;  // Substitua pelo ID da sua placa.
const int PINO_BOTAO = 27;
bool enviouNestaRodada = false;

void setup() {
  Serial.begin(115200);
  pinMode(PINO_BOTAO, INPUT_PULLUP);
  if (ID_DISPOSITIVO <= 0) {
    Serial.println("Preencha ID_DISPOSITIVO e grave novamente.");
    while (true) delay(100);
  }
  InteliBroker.begin(ID_DISPOSITIVO);
  Serial.println("Pronto. Aguarde a captura antes de pressionar.");
}

void loop() {
  InteliBroker.loop();  // Mantém a conexão e publica a telemetria periódica.

  if (enviouNestaRodada || digitalRead(PINO_BOTAO) == HIGH) return;
  delay(25);  // Confirma que o contato do botão estabilizou.
  if (digitalRead(PINO_BOTAO) == HIGH) return;

  int senhaDemo = 100000 + (esp_random() % 900000);
  InteliBroker.send("senha_demo", senhaDemo);
  enviouNestaRodada = true;
  Serial.println("Senha preparada para a proxima telemetria.");
}
```

O Monitor Serial confirma o pressionamento e mantém o número em segredo para a dinâmica. O header acrescenta `senha_demo` ao próximo pacote periódico. Nos pacotes seguintes, a placa volta a publicar apenas os campos habituais. Cada reinício permite uma nova rodada.

## 3. Prepare o receptor no Node-RED

1. No notebook, execute `node-red` no terminal e abra o endereço que ele indicar, normalmente `http://127.0.0.1:1880`. Se estiver preparando um notebook Windows pela primeira vez, instale uma versão compatível do Node.js, execute `npm install -g node-red` e, em seguida, `node-red`. [Guia oficial de instalação local](https://nodered.org/docs/getting-started/local)
2. Arraste **mqtt in** e **debug** para a tela. Ligue a saída de **mqtt in** à entrada de **debug**.
3. Em **mqtt in**, configure o servidor com o endereço, a porta e os dados de acesso da **bancada de demonstração** fornecidos pelo professor. Em **Topic**, escreva `inteli/iot/SEU_ID/telemetria`, trocando `SEU_ID` pelo número do sketch. Selecione saída como **objeto JSON**. Deixe o nó **debug** exibir `msg.payload`.
4. Clique em **Deploy**. Confirme o indicador **connected** e procure no Debug uma mensagem com o seu `device` e um número de sequência `seq`. Isso comprova que o receptor já está funcionando. **Feche a barra lateral do Debug** para não revelar a resposta no próximo passo.

## 4. Faça o único teste

1. Abra **Wireshark → Capture → Options**. Selecione a interface pela qual o **notebook** chega ao broker do kit. Se o notebook usa cabo, selecione Ethernet, mesmo que o ESP32 esteja no Wi-Fi.
2. Em **Capture Filter**, limite a captura ao tráfego que o broker da bancada envia para o seu notebook. Se a bancada usar MQTT na porta 1883, use o modelo abaixo. Substitua os textos em maiúsculas pelos dois endereços IPv4 reais. Se o professor informou outra porta, ajuste também o número.

   ```text
   src host IP_DO_BROKER and dst host IP_DO_NOTEBOOK and tcp src port 1883
   ```

3. Clique em **Start**. Só agora **pressione o botão por um segundo e solte**. Confirme a mensagem no Monitor Serial, aguarde cerca de dez segundos e clique no quadrado vermelho **Stop**.
4. Na barra **Display Filter**, filtre as publicações do seu dispositivo. Substitua `SEU_ID` pelo valor que você gravou no ESP32 e pressione Enter.

   ```text
   mqtt.topic == "inteli/iot/SEU_ID/telemetria"
   ```

5. Selecione uma linha **Publish Message**. No painel central, expanda **MQ Telemetry Transport Protocol** e selecione **Message**. Leia o JSON no painel de bytes, na coluna de texto à direita. Entre as poucas publicações dessa captura, procure a que contém **`senha_demo`**. Anote mentalmente os seis dígitos e o valor de **`seq`** da mesma mensagem.
6. Volte ao **Debug** do Node-RED e abra a mensagem com o mesmo **`seq`**. Compare o valor de **`senha_demo`**. **Se os seis dígitos e a sequência coincidiram, você observou a mesma publicação nas duas ferramentas.**

**Para discutir em sala:** o que permitiu ler a senha sem adivinhar nenhum dígito? O MQTT da bancada transportou um dado sensível em texto claro. Com MQTT sobre TLS configurado e o certificado do broker validado, o conteúdo ficaria cifrado no trecho protegido. O Node-RED, como destinatário autorizado, ainda receberia os dados. A outra decisão de projeto é avaliar se essa senha sequer precisava ser publicada na telemetria.

## Se travar

| O que aconteceu | O que verificar |
|---|---|
| O Serial mostra “Senha preparada” antes de apertar o botão. | O GPIO pode estar permanentemente ligado ao GND. Confira o par de contatos do botão e reinicie com ele solto. |
| O Node-RED fica em *connecting* ou o Debug não mostra o seu ID. | Confira se o notebook alcança o broker, se os dados do grupo estão corretos e se o tópico contém o mesmo ID do sketch. Resolva essa etapa antes de iniciar a captura. |
| O Debug recebe, mas a captura está vazia. | Confira onde o Node-RED está executando, a interface escolhida e os dois IPs no filtro de captura. No Windows, confira se o Npcap está instalado com o Wireshark. |
| Há pacotes TCP, mas o filtro MQTT não mostra linhas. | Confira tópico e ID. Se a bancada usar MQTT em uma porta diferente de 1883, use **Analyze → Decode As…** para interpretar aquela porta TCP da bancada como MQTT. |
| Aparecem `device` e `seq`, mas não `senha_demo`. | O campo aparece em uma única publicação por rodada. Solte o botão, reinicie o ESP32 e espere **Pronto**. Inicie uma nova captura, pressione uma vez e aguarde dois ciclos de telemetria antes de parar. |

**Referências:** [Campos MQTT no Wireshark](https://www.wireshark.org/docs/dfref/m/mqtt.html) · [Assinatura de tópico no Node-RED](https://cookbook.nodered.org/mqtt/subscribe-to-topic) · [Segurança em IoT na OWASP](https://owasp.org/www-project-internet-of-things/)
