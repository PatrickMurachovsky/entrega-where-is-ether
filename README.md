# entrega-where-is-ether
# Where is the Ether? — README

## 1) Objetivo da atividade

Implementar a função `findEther(address)` para **encontrar todos os endereços que receberam ether** a partir de um endereço específico (o remetente).

Nos testes, existem **3 blocos minerados**, cada um com várias transações. Os endereços de destino (`to`) são gerados aleatoriamente, então precisamos buscar isso diretamente na blockchain.

---

## 2) O que a função deve fazer

A função recebe:

- `address` → endereço do remetente (quem enviou ether)

E deve retornar:

- Um **array de endereços** que **receberam** ether desse remetente.

---

## 3) Passo a passo do que foi feito na solução

### Passo 1 — Normalizar o endereço do remetente
Os endereços Ethereum podem vir com letras maiúsculas/minúsculas (checksum).
Para evitar erro na comparação, convertemos o endereço para minúsculo:

- `sender = address.toLowerCase()`

---

### Passo 2 — Criar uma estrutura para guardar os destinatários sem repetição
Como o mesmo endereço pode receber ether mais de uma vez, usamos `Set` para evitar duplicatas:

- `const recipients = new Set();`

---

### Passo 3 — Descobrir o último bloco minerado
Precisamos saber até onde percorrer:

- `const latestBlock = await provider.getBlockNumber();`

---

### Passo 4 — Percorrer todos os blocos do 0 até o último
Laço para visitar cada bloco:

- `for (let i = 0; i <= latestBlock; i++) { ... }`

---

### Passo 5 — Em cada bloco, pegar as transações completas
Usamos `getBlockWithTransactions(i)` para já receber as transações como objetos completos:

- `const block = await provider.getBlockWithTransactions(i);`

---

### Passo 6 — Percorrer cada transação do bloco
Para cada transação, verificamos:

- se existe `tx.from` e `tx.to`
- se `tx.from` é igual ao `sender` (remetente informado)

Quando bater, adicionamos `tx.to` no Set:

- `recipients.add(tx.to)`

Também ignoramos casos onde `tx.to` é `null` (criação de contrato).

---

### Passo 7 — Converter o Set para Array e retornar
O exercício pede um array, então:

- `return Array.from(recipients);`

---

## 4) Código final

```js
const { providers } = require('ethers');
const { ganacheProvider } = require('./config');

const provider = new providers.Web3Provider(ganacheProvider);

/**
 * Recebe um endereço e encontra todos os endereços
 * que receberam ether dele
 * @param {string} address - Endereço de quem enviou o ether
 * @returns {Array} Lista de endereços que receberam ether
 */
async function findEther(address) {
  // Deixa o endereço em minúsculo para evitar erro de comparação
  const sender = address.toLowerCase();

  // Usamos Set para não repetir endereços
  const recipients = new Set();

  // Pega o número do último bloco minerado
  const latestBlock = await provider.getBlockNumber();

  // Percorre todos os blocos desde o início
  for (let i = 0; i <= latestBlock; i++) {
    // Pega o bloco com todas as transações completas
    const block = await provider.getBlockWithTransactions(i);

    // Percorre cada transação do bloco
    for (const tx of block.transactions) {
      // Verifica se a transação saiu do endereço informado
      // e se existe um destinatário (tx.to)
      if (tx.from && tx.to && tx.from.toLowerCase() === sender) {
        // Adiciona o endereço que recebeu o ether
        recipients.add(tx.to);
      }
    }
  }

  // Converte o Set para array e retorna
  return Array.from(recipients);
}

module.exports = findEther;
