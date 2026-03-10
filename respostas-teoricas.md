# Respostas Teóricas

## JavaScript

1. Operador de negação
Resposta: !

2. Adicionar elemento no final de um array
Resposta: push()

3. Array.map()
Mapeia elementos de um array para um novo array.

4. Array.filter()
Filtra elementos baseado em uma condição.

5. async/await
Permite trabalhar com operações assíncronas de forma mais legível.

## Funções

### somaImpares

```javascript
function somaImpares(n) {
  let soma = 0;

  for (let i = 1; i <= n; i++) {
    if (i % 2 !== 0) {
      soma += i;
    }
  }

  return soma;
}
```

### inverterPalavra

```javascript
function inverterPalavra(palavra) {
  return palavra.split("").reverse().join("");
}
```

## SQL

SELECT * → Seleciona todos os registros

WHERE → Filtra registros

ORDER BY → Ordena resultados

INSERT → Insere dados

UPDATE → Atualiza dados

## Integração de Sistemas

API → Interface de comunicação entre sistemas

Webhook → URL que recebe eventos automáticos

JSON → Formato leve para troca de dados