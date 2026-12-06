# Rastreador de Despesas

Aplicação web para controlar suas finanças de forma simples: registre rendas e despesas, acompanhe o saldo e veja o histórico de transações em uma interface moderna e responsiva.

Desenvolvido com **Vue 3** e **Vite**.

<!-- Adicione uma captura de tela do projeto aqui:
![Rastreador de Despesas](./docs/screenshot.png)
-->

## Funcionalidades

- Saldo atual, total de renda e total de despesas sempre visíveis
- Adição de transações pelo sinal do valor: `+` para renda e `-` para despesa
- Histórico de transações com indicação visual de renda (verde) e despesa (vermelho)
- Exclusão de transações
- Notificações de feedback com [Vue Toastification](https://github.com/Maronato/vue-toastification)
- Layout responsivo e modo escuro automático

## 🛠️ Tecnologias

| Tecnologia | Uso |
| --- | --- |
| [Vue 3](https://vuejs.org/) | Interface e reatividade |
| [Vite](https://vitejs.dev/) | Ambiente de desenvolvimento e build |
| [Vue Toastification](https://github.com/Maronato/vue-toastification) | Notificações |
| CSS | Estilização (Bricolage Grotesque e DM Sans via Google Fonts) |

## Pré-requisitos

- [Node.js](https://nodejs.org/) `^22.18.0` ou `>=24.12.0`
- npm (já vem com o Node.js)

## Como executar

```bash
# 1. Clone o repositório
git clone https://github.com/gabrielgomessds/rastreador-de-despesas-vue.git

# 2. Entre na pasta do projeto
cd rastreador-de-despesas-vue

# 3. Instale as dependências
npm install

# 4. Inicie o servidor de desenvolvimento
npm run dev
```

Depois, abra o endereço exibido no terminal (normalmente `http://localhost:5173`).

## Como usar

1. Digite o nome do item (ex.: `Mercado`).
2. Digite o valor com sinal:
   - `-49,90` para registrar uma **despesa**
   - `+3000` para registrar uma **renda**
3. Clique em **Adicionar transação**.
4. Acompanhe o saldo e o histórico atualizados na hora.
<br/>
<img width="1870" height="929" alt="rastreador-de-desésas-novo-final" src="https://github.com/user-attachments/assets/93323019-eee7-4aa6-bea5-ea6e08026857" />

