# 📍 Simulações para o App (MVP)

Como este MVP ainda não possui um sistema de rastreamento em tempo real (WebSockets/Redis) para os motoristas, nós criamos uma rota estática de simulação. Essa rota é fundamental para que o aplicativo do passageiro consiga desenhar os "carrinhos" no mapa e exibir uma estimativa de tempo antes da corrida ser solicitada.

**URL Base:** `http://localhost:3000`  
**Content-Type:** `application/json`

---

## GET /simulation/nearby-drivers
Retorna uma lista de motoristas fictícios próximos à localização do usuário e calcula o Tempo Médio Estimado (ETA) de chegada na região.

### Parâmetros de Busca (Query Params)
O Front-end pode enviar as coordenadas exatas do GPS do celular **OU** o endereço digitado manualmente pelo usuário.

- **Busca por GPS (Recomendado):**
  `GET /simulation/nearby-drivers?lat=-18.9141463&lng=-48.2755394`

- **Busca por Endereço Manual (Fallback):**
  `GET /simulation/nearby-drivers?address=Terminal Central, Uberlândia`

### Retorno de Sucesso (200 OK)
O backend processa a localização (convertendo o endereço em GPS, se necessário) e devolve a simulação pronta para ser renderizada na tela inicial do app.

```json
{
  "message": "Motoristas próximos localizados.",
  "etaAverageMinutes": 5,
  "nearbyDrivers": [
    {
      "id": 101,
      "name": "Carlos S.",
      "rating": 4.8,
      "car": "Toyota Corolla - Prata",
      "distanceKm": 1.2,
      "etaMinutes": 3
    },
    {
      "id": 102,
      "name": "Ana P.",
      "rating": 4.9,
      "car": "Hyundai HB20 - Branco",
      "distanceKm": 2.5,
      "etaMinutes": 5
    },
    {
      "id": 103,
      "name": "Marcos T.",
      "rating": 4.7,
      "car": "Chevrolet Onix - Preto",
      "distanceKm": 3.1,
      "etaMinutes": 7
    }
  ],
  "referenceLocation": {
    "lat": -18.9141463,
    "lng": -48.2755394
  }
}
```