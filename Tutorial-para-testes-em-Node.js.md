Para testar aplicações Node.js com Express, as seguintes ferramentas são utilizadas:

1. **Jest** - Framework de testes completo.
2. **Supertest** - Para testes de endpoints HTTP.

Vou mostrar um guia básico para configurar e escrever testes unitários e de integração para uma API simples com Node.js e Express usando Jest e Supertest.

### 1. Configuração do Ambiente de Teste

#### Passo 1: Instalar as dependências

Execute os comandos abaixo para instalar o Express, Jest e Supertest no seu projeto:

```bash
npm install express
npm install --save-dev jest supertest
```

#### Passo 2: Configurar o Jest

Adicione um script de teste no seu `package.json`:

```json
"scripts": {
  "test": "jest"
}
```

### 2. Criar uma API Simples com Express

Crie um arquivo `app.js` com uma API básica para exemplificar os testes:

```javascript
// app.js
const express = require('express');
const app = express();

app.use(express.json());

app.get('/api', (req, res) => {
  res.status(200).json({ message: 'API funcionando!' });
});

app.post('/api/soma', (req, res) => {
  const { a, b } = req.body;
  if (typeof a !== 'number' || typeof b !== 'number') {
    return res.status(400).json({ error: 'Os valores precisam ser números' });
  }
  res.status(200).json({ resultado: a + b });
});

module.exports = app;
```

### 3. Escrever Testes

Crie uma pasta chamada `tests` e, dentro dela, um arquivo `app.test.js` para os testes.

#### Teste Unitário e de Integração com Jest e Supertest

```javascript
// tests/app.test.js
const request = require('supertest');
const app = require('../app');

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
```

### 4. Executar os Testes

Para rodar os testes, execute o comando:

```bash
npm test
```

O Jest irá processar os arquivos de teste e fornecer um relatório dos resultados.

### Explicação dos Testes

- **`GET /api`**: Verifica se o endpoint `/api` retorna uma mensagem de sucesso.
- **`POST /api/soma`**: Testa o cálculo da soma dos números fornecidos.
- **Teste de Erro**: Valida a resposta ao enviar dados inválidos, garantindo que a API responde com o código de erro correto e uma mensagem adequada.

### Dicas Adicionais

- **Separação de Arquivos**: Separe o código do servidor do app para facilitar os testes. No exemplo acima, o arquivo `app.js` define o aplicativo, enquanto `server.js` pode ser o ponto de entrada do servidor.
- **Cobertura de Código**: Configure o Jest para gerar relatórios de cobertura executando `jest --coverage`.

### Conclusão

Com Jest e Supertest, você pode escrever testes de forma simples e eficaz para APIs construídas com Node.js e Express. Estes testes garantem que sua API está funcionando conforme esperado e facilitam a detecção de erros conforme a aplicação evolui.