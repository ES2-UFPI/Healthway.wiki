# [Vídeo aula (Iury)](https://drive.google.com/file/d/1nC9ifb6HwTEW4vcHyxAKbzXWu1w0hJRt/view?usp=drive_link)
## Introdução
Para testar aplicações Node.js com Express.js, as seguintes ferramentas são utilizadas:

1. **Jest** - Framework de testes completo.
2. **Supertest** - Para testes de endpoints HTTP.

## 1. Configuração do Ambiente de Teste

### Passo 1: Instalar as dependências

Execute os comandos abaixo para instalar o Express, o Jest e o Supertest no seu projeto:

```bash
npm install express
npm install -D jest supertest
```

### Passo 2: Configurar o Jest

No package.json, adicione scripts para rodar os testes, com e sem cobertura:

```json
"scripts": {
  "test": "jest",
  "coverage": "jest --coverage"
}
```

## 2. Criar uma API Simples com Express

Crie um arquivo `app.js` com uma API básica para exemplificar os testes, incluindo um endpoint para soma e uma função separada para testes unitários:

```javascript
// app.js
const express = require('express');
const app = express();

app.use(express.json());

// Função para soma (pode ser testada separadamente)
function soma(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new Error('Os valores precisam ser números');
  }
  return a + b;
}

// Rota básica para teste
app.get('/api', (req, res) => {
  res.status(200).json({ message: 'API funcionando!' });
});

// Rota de soma
app.post('/api/soma', (req, res) => {
  const { a, b } = req.body;
  try {
    const resultado = soma(a, b);
    res.status(200).json({ resultado });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

module.exports = { app, soma };
```

## 3. Escrever Testes

Crie uma pasta chamada `tests` e, dentro dela, um arquivo `app.test.js` para os testes.

#### Teste Unitário e de Integração com Jest e Supertest

```javascript
// tests/app.test.js
const request = require('supertest');
const { app, soma } = require('../app');

describe('Testando API com Jest e Supertest', () => {
  
  // Teste do endpoint GET /api
  it('Deve retornar uma mensagem de sucesso', async () => {
    const response = await request(app).get('/api');
    expect(response.status).toBe(200);
    expect(response.body.message).toBe('API funcionando!');
  });

  // Teste do endpoint POST /api/soma com dados corretos
  it('Deve retornar a soma dos números', async () => {
    const response = await request(app)
      .post('/api/soma')
      .send({ a: 5, b: 10 });
    expect(response.status).toBe(200);
    expect(response.body.resultado).toBe(15);
  });

  // Teste do endpoint POST /api/soma com dados inválidos
  it('Deve retornar um erro ao enviar dados inválidos', async () => {
    const response = await request(app)
      .post('/api/soma')
      .send({ a: 'cinco', b: 10 });
    expect(response.status).toBe(400);
    expect(response.body.error).toBe('Os valores precisam ser números');
  });
});

describe('Testando a função soma', () => {

  // Teste da função soma com valores válidos
  it('Deve somar dois números corretamente', () => {
    expect(soma(5, 3)).toBe(8);
  });

  // Teste da função soma com valores inválidos
  it('Deve lançar um erro se os valores não forem números', () => {
    expect(() => soma('5', 3)).toThrow('Os valores precisam ser números');
  });
});
```

## 4. Executar os Testes

Execute o comando para rodar os testes:

```bash
npm test
```

Para gerar cobertura de testes:

```bash
npm run coverage
```

O Jest irá processar os arquivos de teste e fornecer um relatório dos resultados.

## Explicação dos Testes

- **`GET /api`**: Verifica se o endpoint `/api` retorna uma mensagem de sucesso.
- **`POST /api/soma`**: Testa o cálculo da soma dos números fornecidos.
- **Teste de Erro no Endpoint**: Valida a resposta ao enviar dados inválidos, garantindo que a API responde com o código de erro correto e uma mensagem adequada.
- **Testes Unitários da Função `soma`**: Testa a função separadamente para verificar a soma e os erros ao receber entradas inválidas.