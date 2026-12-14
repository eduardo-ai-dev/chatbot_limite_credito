# Chatbot de Limite de Crédito

Webhook em Python (Flask) no formato do Dialogflow que calcula um limite de crédito sugerido a partir de idade, salário e score informados pelo usuário na conversa.

## Como funciona
- `POST /webhook` recebe o JSON do Dialogflow e lê os parâmetros `idade`, `salario` e `score` de `queryResult.parameters`.
- O limite é calculado por uma fórmula fixa: `limite = 0,40 × salário + score × 5 + idade × 10`
- A resposta volta no campo `fulfillmentText`, com o valor formatado em reais. Em caso de erro, responde pedindo para tentar novamente.
- `GET /` responde um texto simples de status (health check).

> Projeto de estudo: a fórmula simula a decisão de crédito sem um modelo de machine learning.

## Exemplo de requisição
```json
{
  "queryResult": {
    "parameters": {
      "idade": 30,
      "salario": 5000,
      "score": 700
    }
  }
}
```

## Tecnologias
Python · Flask · Gunicorn

## Como rodar
```bash
pip install -r requirements.txt
python app.py
```
O servidor sobe em `0.0.0.0`, na porta da variável de ambiente `PORT` ou 5000 por padrão. Para deploy: `gunicorn app:app`.
