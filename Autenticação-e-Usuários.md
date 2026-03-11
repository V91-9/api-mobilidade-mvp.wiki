# 👤 Autenticação e Usuários

**URL Base:** `http://localhost:3000`  
**Content-Type:** `application/json`

---

## POST /register
Cria um novo usuário padrão (Passageiro) no sistema.

**Body:**
```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "cpf": "12345678900",
  "phone": "11999999999",
  "password": "senha_segura",
  "birthdate": "1990-01-01"
}
```

---

## POST /login
Autentica o usuário e devolve seu perfil completo.

**Body:**
```json
{ 
  "email": "joao@email.com", 
  "password": "senha_segura" 
}
```

---

## GET /user/:userId/rides
Lista o histórico de viagens já realizadas pelo passageiro (exige ID válido).

---

## Recuperação de Senha

### POST /forgot-password
Solicita o token de redefinição de senha para o e-mail cadastrado.
**Body:**
```json
{ 
  "email": "joao@email.com" 
}
```

### POST /reset-password
Define a nova senha utilizando o token recebido.
**Body:**
```json
{ 
  "token": "TOKEN_RECEBIDO", 
  "newPassword": "nova_senha" 
}
```