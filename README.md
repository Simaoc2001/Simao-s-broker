# Simão's Broker

Simulador de investimento em bolsa, full stack. O utilizador cria conta, acompanha um mercado de ações e criptomoedas que se atualiza em tempo real e compra e vende ativos numa carteira virtual, com ordens automáticas de Stop Loss e Take Profit.

## Funcionalidades

- Registo e login com JWT; passwords guardadas com hash (bcrypt)
- Mercado em tempo real (simulado, atualiza a cada 2 segundos): BTC, ETH, MSFT, TSLA, AAPL e NVDA
- Compra e venda de ativos, com carteira, saldo e histórico de transações
- Ordens limite de Stop Loss e Take Profit, executadas automaticamente pelo servidor
- Notificações em tempo real na interface
- Serviço preparado para cotações reais através da API Finnhub

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Front-end | Angular 21, TypeScript, RxJS |
| Back-end | Node.js, Express, JWT, bcryptjs |
| Base de dados | MongoDB (Mongoose), com MongoDB Atlas ou MongoDB local |

## Estrutura

```
portfolio-app/       Front-end em Angular
portfolio-backend/   API REST em Node.js e Express
```

## Como executar

### 1. Back-end

```bash
cd portfolio-backend
npm install
```

Cria um ficheiro `.env` dentro de `portfolio-backend`:

```
MONGODB_URI=mongodb://127.0.0.1:27017/simao-broker
JWT_SECRET=uma_chave_secreta_longa
PORT=3000
```

```bash
npm start
```

A API fica em `http://localhost:3000/api`.

### 2. Front-end

```bash
cd portfolio-app
npm install
npm start
```

Abre `http://localhost:4200` no navegador.

## API

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/api/auth/register` | Criar conta |
| POST | `/api/auth/login` | Iniciar sessão |
| GET | `/api/auth/me` | Dados do utilizador autenticado |
| GET | `/api/wallet` | Carteira e saldo |
| GET | `/api/transactions` | Histórico de transações |
| GET | `/api/orders` | Ordens ativas |
| POST | `/api/wallet/buy` | Comprar ativo |
| POST | `/api/wallet/sell` | Vender ativo |
| POST | `/api/wallet/orders/trigger` | Executar ordens de Stop Loss e Take Profit |
| POST | `/api/wallet/orders/cancel` | Cancelar ordem |
| POST | `/api/wallet/reset` | Repor a carteira |

## Autor

Simão Costa · [GitHub](https://github.com/Simaoc2001)
