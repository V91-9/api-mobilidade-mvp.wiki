# 🚗 API de Mobilidade Urbana (MVP)

Bem-vindo à documentação oficial da API de Mobilidade Urbana. Este sistema foi desenvolvido em Node.js e simula o backend completo de um aplicativo estilo Uber/99.

## 🚀 Principais Funcionalidades
- **Gestão de Usuários:** Autenticação e perfis separados para Passageiros e Motoristas.
- **Match Inteligente:** Ciclo de vida completo da corrida (solicitação, aceite, embarque, conclusão).
- **Geocoding Integrado:** Conversão automática de endereços em texto para GPS (OpenStreetMap).
- **Precificação Automática:** Cálculo seguro de distância (Haversine) rodando direto no servidor.
- **Pagamentos:** Fluxo simulado de PIX com liberação automática de corridas e estornos.

## 📦 Como Rodar Localmente
1. `git clone https://github.com/V91-1/api-mobilidade-mvp.git`
2. `cd api-mobilidade-mvp`
3. `npm install`
4. `node src/server.js`

A API estará rodando em `http://localhost:3000`.

**Navegue pelo menu lateral para ver os detalhes de cada endpoint da API.**