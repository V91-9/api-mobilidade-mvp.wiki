# 🚗 Motoristas e Veículos

**URL Base:** `http://localhost:3000`  
**Content-Type:** `application/json`

---

## POST /driver/register
Ativa o perfil de motorista para um usuário já existente no sistema (Passageiro). Requer o ID do usuário e o número da CNH.

**Body:**
```json
{
  "userId": 1,
  "cnh": "123456789"
}
```

---

## POST /vehicle/add
Cadastra e vincula um novo veículo ao perfil de um motorista ativo.

**Body:**
```json
{
  "driverId": 1,
  "plate": "ABC-1234",
  "model": "Toyota Corolla",
  "color": "Prata"
}
```

---

## GET /driver/:driverId/rating
Consulta as estatísticas de avaliação de um motorista específico. Retorna o total de corridas avaliadas e a nota média calculada em tempo real a partir do banco de dados.

---

## POST /ride/rate
Permite que o passageiro avalie o motorista e deixe um comentário após a corrida ser finalizada (status `completed`).

**Body:**
```json
{
  "rideId": 1,
  "userId": 1,
  "rating": 5,
  "comment": "Motorista muito educado e carro limpo!"
}
```