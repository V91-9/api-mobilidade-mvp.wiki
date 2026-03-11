# 🗺️ Fluxo de Corridas

**URL Base:** `http://localhost:3000`  
**Content-Type:** `application/json`

---

## POST /ride/request
Calcula a distância, o preço e o tempo estimado da viagem. Salva o pedido inicial no banco de dados com o status `awaiting_payment`.

**Body:**
```json
{
  "userId": 1,
  "rideType": "confort",
  "pickupAddress": "Terminal Central, Uberlândia",
  "dropoffAddress": "Parque do Sabiá, Uberlândia"
}
```
*(Nota: As coordenadas de GPS `pickupLat`/`pickupLng` são opcionais. Se não forem enviadas no Body, o backend fará a conversão do endereço em texto automaticamente).*

---

## GET /ride/:id
Retorna o status atual da corrida. Se a corrida já tiver sido aceita, o retorno incluirá automaticamente os dados detalhados do Motorista e do Veículo para exibição no aplicativo do passageiro.

---

## POST /ride/accept
Vincula um motorista a uma corrida solicitada e calcula a distância e o tempo estimado de chegada até o local de embarque do passageiro.

**Body:**
```json
{
  "rideId": 1,
  "driverId": 1,
  "vehicleId": 1,
  "driverLat": -18.922,
  "driverLng": -48.279,
  "driverAddress": "Praça Tubal Vilela, Uberlândia"
}
```

---

## POST /ride/status
Usado pelo aplicativo do motorista para atualizar o andamento da viagem. Os status permitidos são: `arrived` (chegou ao local de embarque), `in_progress` (passageiro embarcou) e `completed` (viagem finalizada no destino).

**Body:**
```json
{
  "rideId": 1,
  "status": "in_progress"
}
```

---

## POST /ride/cancel
Cancela uma corrida ativa. Possui regra de negócio inteligente: se o passageiro cancelar antes do embarque, a corrida é encerrada e ocorre o estorno do pagamento. Se o motorista cancelar, a corrida é liberada e volta para a fila (`requested`) para outros motoristas.

**Body:**
```json
{
  "rideId": 1,
  "userId": 1
}
```