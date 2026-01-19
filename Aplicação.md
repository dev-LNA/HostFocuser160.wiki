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
- **_alarm_**:
