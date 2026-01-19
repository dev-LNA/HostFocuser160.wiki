# Comandos

Os comandos devem ser enviados pelos clientes no formato JSON definido abaixo:


```
{
"clientId": 1234,
"clientTransactionId": 5678,
"clientName": "TCSPD",
"action": "NOME_DO_COMANDO"
}
```

- **_clientId_**: ID único de um cliente. O cliente deve escolher um valor de 1 a 65535 quando é inicializado, e esse valor deve ser enviado em todas as transações para associar as entradas nos logs com o cliente. O número de cliente 0 (zero) é reservado e não deve ser utilizado.
- **_clientTransactionId_**: ID de transação do cliente. I cliente deve começar essa contagem em 1 e incrementar em um em cada transação que for realizada. Isso facilita a associação de entradas no log do dispositivo com as entradas correspondentes no log do cliente. O número 0 (zero) é um valor reservado e que não deve ser utilizado.
- **_action_**: String com o comando desejado, escrito em letras maiúsculas.

A lista de comandos aceitos é indicada a seguir:

1. **HOME**: Move para o fim de curso de inicialização e zera o _encoder_;
2. **CONNECT**: Realiza uma requisição de _status_ se conectando ao dispositivo;
3. **STATUS**: Publica o _status_ atual;
4. **MOVE**: Move o foco para uma posição especificada [microns];
5. **FOCUSIN**: Move o foco para dentro com a velocidade especificada como parâmetro [microns/s];
6. **FOCUSOUT**: Move o foco para fora com a velocidade especificada como parâmetro [microns/s];
7. **HALT**: Interrompe o movimento do motor do foco.

Exemplo de mensagem para envio de comando de movimentação do foco:

```
{
"clientId": 1234,
"clientTransactionId": 5678,
"clientName": "TCSPD",
"action": "MOVE=10"
}
```

<br>

---

# Resposta do servidor e _status_ 

Ao enviar uma solicitação ao controlador, a resposta contém uma _string_ com `ACK` se o comando for aceito e `NAK` caso o comando seja rejeitado. 

O _status_ também é uma _string_, que pode ser convertida para um objeto JSON com informações atualizadas sobre o estado do dispositivo. Abaixo segue uma descrição de cada campo presente na resposta:

- **_absolute_**: Indica se o focalizador está configurado para movimento absoluto [**BOOL**];
- **_alarm_**: Flag de alarme atual [**BOOL**];
- **_cmd_**: Comando atual ou última ação executada [**STRING**];
- **_connected_**: Indica se o focalizador está conectado [**BOOL**];
- **_controller_**: Identifica o _HOST_ (ex.: S4GUI) [**STRING**];
- **_device_**: Identifica o dispositivo sendo controlado (ex.: Mirror2) [**STRING**];
- **_error_**: Mensagem de erro ou descrição vazia se não houver erro [**STRING**];
- **_homing_**: Indica se o focalizador está atualmente em processo de _homing_ [**BOOL**];
- **_initialized_**: Indica se a rotina INIT foi realizada [**BOOL**];
- **_isMoving_**: Indica se o motor está em movimento [**BOOL**];
- **_maxSpeed_**: Velocidade máxima configurada para o focalizador em mícrons/s (arquivo Config) [**INT**];
- **_maxStep_** Número máximo de passos permitidos (arquivo Config) [**INT**];
- **_position_**: Posição atual do focalizador em mícrons [**DOUBLE**];
- **_tempComp_**: Compensação de temperatura (arquivo Config) [**BOOL**];
- **_tempCompAvailable_**: Indica se a compensação de temperatura está disponível (arquivo Config) [**BOOL**];
- **_temperature_**: Temperatura do dispositivo (futura implementação) [**DOUBLE**];
- **_timestamp_**: Data/hora da resposta no formata ISO [**STRING**].

Exemplo de JSON de status de dispositivo:

```
{
" absolute ": true ,
" alarm ": false ,
"cmd": {
" clientId ": 1234 ,
" clientTransactionId ": 9876 ,
" clientName ": " S4GUI ",
" action ": " MOVE =10"
} ,
" connected ": true ,
" controller ": ’Focuser160 ’,
" device ": ’2 ndMirror ’,
" connected ": true ,
" error ": ’’,
" homing ": false ,
" initialized ": true ,
" isMoving ": false ,
" maxSpeed ": 150 ,
" maxStep ": 1000000 ,
" position ": 1549 ,
" tempComp ": false ,
" tempCompAvailable ": false ,
" temperatur ": 22 ,
" timestamp ":’2000 -10 -31 T01 :30:00.00 ’,
}
```