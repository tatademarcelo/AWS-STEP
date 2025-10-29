# 🌀 AWS Step Functions - Desafio DIO

Repositório desenvolvido como parte do **Desafio de Workflows Automatizados com AWS Step Functions** da [Digital Innovation One (DIO)](https://www.dio.me).  
O objetivo é aplicar os conceitos aprendidos em aula, criar um fluxo orquestrado na AWS e documentar toda a experiência de forma técnica e clara.

---

## 🎯 Objetivo do Desafio

- Aplicar os conhecimentos de **Step Functions**, **Lambda** e **integração de serviços AWS**;  
- Consolidar boas práticas de documentação técnica no GitHub;  
- Demonstrar a compreensão sobre workflows automatizados e orquestração de processos serverless.

---

## 🧠 Conceitos Aplicados

- AWS Step Functions (State Machines)
- AWS Lambda
- IAM Roles e Policies
- CloudWatch Logs
- Integração com S3 e/ou DynamoDB (opcional)
- Tratamento de erros, Choice States e Parallel States

---

## ⚙️ Estrutura do Workflow

> Exemplo de arquitetura criada no laboratório.

![Diagrama Step Functions](./images/stepfunctions-diagrama.png)

### Exemplo de definição JSON (State Machine)

```json
{
  "Comment": "Exemplo de workflow orquestrado com AWS Lambda",
  "StartAt": "ValidarDados",
  "States": {
    "ValidarDados": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:CONTA:function:validaDados",
      "Next": "ProcessarDados"
    },
    "ProcessarDados": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:CONTA:function:processaDados",
      "End": true
    }
  }
}
