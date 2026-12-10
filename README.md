# Semana 09 | A senha está escondida na tela. E na rede?

Você vai transformar o ESP32 em um servidor web e abrir, no seu notebook, a página do **Banco da Bancada**, um banco fictício. A página mostra uma conta de demonstração e uma senha de seis dígitos mascarada por bolinhas. Seu desafio é descobrir esses seis dígitos observando **a sua própria requisição HTTP** no Wireshark.

Você precisa apenas de **um ESP32, um cabo USB de dados e um notebook com Arduino IDE e Wireshark**. Toda a interação acontece no navegador. A atividade termina com uma discussão em sala, sem entrega.

## 1. Grave o servidor no ESP32

1. Conecte a placa ao notebook pelo USB. Na Arduino IDE, selecione o modelo do seu ESP32 e a porta serial. Se a placa ainda não aparecer no seletor de modelos, instale **esp32 by Espressif Systems** pelo Gerenciador de Placas. As bibliotecas do sketch já acompanham esse pacote.
2. Crie um sketch chamado **BancoDaBancada**, substitua o conteúdo pelo código abaixo e clique em **Carregar**.
3. Abra o **Monitor Serial** em **115200 baud**. Se ele estiver vazio, pressione **EN/RESET** uma vez. Anote o **nome do Wi-Fi**, a **chave do Wi-Fi** e o **endereço da página**. A senha que você vai descobrir é outra: a de seis dígitos da conta fictícia.

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <esp_system.h>

WebServer servidor(80);
char senhaDemo[7];

void abrirBanco() {
  // A conta e a senha são criadas pela simulação.
  // O aluno envia a rodada ao clicar no único botão da página.
  String html = R"HTML(<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Banco da Bancada</title>
<style>
  body{font:18px system-ui;background:#edf2f4;color:#173235;margin:0;padding:3rem 1rem}
  main{background:white;max-width:24rem;margin:auto;padding:2rem;border-radius:12px}
  h1{margin-top:0} dt{color:#425d61} dd{margin:.2rem 0 1rem}
  button{font:inherit;color:white;background:#075849;padding:.6rem 1rem;border:0;border-radius:5px}
</style></head><body><main>
<h1>Banco da Bancada</h1><p>Simulação didática de acesso à conta.</p>
<dl><dt>Conta de demonstração</dt><dd>Turma IoT · 001</dd>
<dt>Senha da rodada</dt><dd>● ● ● ● ● ●</dd></dl>
<form method="post" action="/rodada">
<button type="submit" name="senha_demo" value=")HTML";
  html += senhaDemo;
  html += R"HTML(">Acessar conta de teste</button></form></main></body></html>)HTML";
  servidor.sendHeader("Cache-Control", "no-store");
  servidor.send(200, "text/html; charset=utf-8", html);
}

void receberRodada() {
  if (servidor.arg("senha_demo") != senhaDemo) {
    servidor.send(400, "text/plain; charset=utf-8",
                  "Rodada inválida. Volte à página inicial e atualize.");
    return;
  }
  // Mostra somente o valor gerado pela placa para a conferência final.
  Serial.printf("Confira depois da captura. Senha da rodada: %s\n", senhaDemo);
  servidor.send(200, "text/html; charset=utf-8",
                "<meta charset=utf-8><h1>Conta de teste aberta</h1>"
                "<p>Saldo fictício: R$ 250,00.</p>");
}

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_AP);

  // Uma rede temporária para a dupla. Permite um notebook conectado.
  char rede[24], chaveWifi[16];
  snprintf(rede, sizeof(rede), "BancoLab-%06lX",
           (unsigned long)(esp_random() & 0xFFFFFF));
  snprintf(chaveWifi, sizeof(chaveWifi), "Aula-%08lX", (unsigned long)esp_random());
  if (!WiFi.softAP(rede, chaveWifi, 1, false, 1)) {
    Serial.println("Falha ao criar o Wi-Fi. Reinicie a placa.");
    while (true) delay(100);
  }
  snprintf(senhaDemo, sizeof(senhaDemo), "%06lu",
           (unsigned long)(100000 + esp_random() % 900000));
  servidor.on("/", HTTP_GET, abrirBanco);
  servidor.on("/rodada", HTTP_POST, receberRodada);
  servidor.begin();
  Serial.printf("Wi-Fi: %s\nChave Wi-Fi: %s\n", rede, chaveWifi);
  Serial.print("Pagina: http://");
  Serial.println(WiFi.softAPIP());
}

void loop() {
  servidor.handleClient();
}
```

## 2. Abra o banco fictício

1. No notebook, conecte-se ao **Wi-Fi impresso no Monitor Serial**. Quando o sistema avisar que a rede está sem internet, escolha permanecer conectado.
2. No navegador, digite o endereço completo indicado pela placa, incluindo **`http://`**. Exemplo: `http://192.168.4.1/`.
3. Confira se a página exibe **Banco da Bancada**, a conta **Turma IoT · 001** e as seis bolinhas. A senha já vem preenchida pela simulação. **Deixe o botão para o próximo passo.**

## 3. Capture a senha da sua rodada

1. Abra o **Wireshark no mesmo notebook do navegador**. Inicie a captura na interface **Wi-Fi** conectada ao ESP32.
2. Volte ao navegador e clique uma vez em **Acessar conta de teste**. Quando aparecer o saldo fictício, pare a captura no Wireshark.
3. Na barra de **filtro de exibição**, cole o filtro abaixo e pressione Enter. Ele seleciona o envio para a rota da atividade.

   ```text
   http.request.method == "POST" && http.request.uri == "/rodada"
   ```

4. Selecione a linha **POST /rodada**. No painel de detalhes, expanda **HTML Form URL Encoded**. Procure **`senha_demo`** e leia seu valor. Se sua versão do Wireshark mostrar o corpo como dados, selecione-o e procure o texto **`senha_demo=`** na coluna de caracteres do painel de bytes.
5. Diga os seis dígitos ao colega **antes de consultar o Monitor Serial**. Agora abra o monitor e compare com a linha **Senha da rodada**. Se os valores coincidirem, você comprovou que o navegador transmitiu a senha legível no corpo da requisição.

**Pergunta para fechar:** por que as bolinhas esconderam a senha de quem olhava a tela, mas você conseguiu lê-la no pacote? As bolinhas fazem parte da interface. O método POST coloca os dados no corpo da requisição. Neste teste, o navegador e a placa usam HTTP sem TLS. Em uma conexão HTTPS corretamente validada, o conteúdo da requisição estaria cifrado durante o transporte.

## Se o teste travar

| Sintoma | Como resolver |
|---|---|
| O notebook não abre a página. | Confira se ele continua no Wi-Fi indicado pelo ESP32 e se o navegador usou **http://**. Use o IP impresso no monitor. |
| A página abre, mas o filtro não mostra pacotes. | Confirme a interface Wi-Fi escolhida. Volte à página inicial, inicie a captura e só então clique em **Acessar conta de teste**. |
| Apareceu “Rodada inválida”. | A página pode ter sido aberta antes de uma reinicialização. Conecte-se à rede atual e recarregue a página inicial. |
| Quero repetir com outro código. | Pressione **EN/RESET**. A placa gera novos dados da rodada, inclusive novo nome e chave do Wi-Fi. Leia o monitor e reconecte o notebook. Para repetir com o mesmo código, basta voltar à página inicial. |

**Referências** · [Espressif: ESP32 em modo ponto de acesso](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html) · [Wireshark: campos HTTP](https://www.wireshark.org/docs/dfref/h/http.html)
