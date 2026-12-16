# Consulta de protocolo por webhook

Fluxo em n8n, usado em produção, que consulta o andamento de um protocolo em um serviço de registro e devolve a resposta na mesma requisição.

```mermaid
flowchart LR
    W[Webhook] --> C[Tratamento dos dados] --> A[Consulta à API] --> R[Resposta]
```

## O que ele resolve

A requisição pode chegar com o corpo mal formatado. Antes de consultar a API, um nó de código normaliza os dados e extrai o protocolo e a senha, seja o corpo um objeto, um JSON com erros ou texto.

## Entrada

```json
{ "protocolo": "000000", "senha": "00000000" }
```

## Saída

```json
{ "Mensagem": "Texto do andamento", "Observacao": "Detalhes do andamento" }
```

## Minha participação

Planejei, desenvolvi, testei e liberei o projeto.

## Sobre o arquivo

O `workflow.json` mostra apenas a estrutura do fluxo. Ele não é a versão funcional: a regra de tratamento, a consulta e a resposta foram substituídas por exemplos.

*Endereços, usuários, senhas, identificadores e dados reais foram removidos.*
