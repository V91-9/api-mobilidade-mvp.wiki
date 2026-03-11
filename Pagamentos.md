# 💳 Pagamentos

**URL Base:** `http://localhost:3000`  
**Content-Type:** `application/json`

---

## POST /payment/create
Gera a intenção de pagamento no sistema logo após o passageiro solicitar a corrida. O pagamento é criado com o status `pending` e a corrida permanece aguardando a confirmação.

**Body:**
```json
{
  "rideId": 1,
  "amount": 25.50,
  "paymentMethod": "pix"
}
```

---

## POST /payment/update
Atualiza o status do pagamento (geralmente chamado via Webhook pelo provedor de pagamentos como Mercado Pago ou Stripe). 

**Gatilho de Negócio:** Ao enviar o status `completed`, o sistema automaticamente libera a corrida correspondente para os motoristas da região (alterando o status da viagem de `awaiting_payment` para `requested`).

**Body:**
```json
{
  "paymentId": 1,
  "status": "completed",
  "transactionId": "pix_abc123456789"
}
```