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

## CÓDIGO DE NORMALIZAÇÃO DO JSON ##

/**
 * n8n Function node (multi-item)
 * Normalizes malformed webhook body into:
 * { protocolo: string|null, senha: string|null }
 */
return items.map(item => {
  const body = item.json?.body;

  function extractFromString(s) {
    const clean = String(s)
      .replace(/[\n\r]/g, ' ')
      .replace(/{{|}}/g, '') // remove placeholders do n8n
      .trim();

    const protocoloMatch = clean.match(/"?(?:protocolo)"?\s*:\s*"?([^",}]+)"?/i);
    const senhaMatch = clean.match(/"?(?:senha)"?\s*:\s*"?([^",}]+)"?/i);

    return {
      protocolo: protocoloMatch ? String(protocoloMatch[1]).trim() : null,
      senha: senhaMatch ? String(senhaMatch[1]).trim() : null,
    };
  }

  function safeJsonParse(str) {
    try {
      return JSON.parse(str);
    } catch {
      return null;
    }
  }

  let result = { protocolo: null, senha: null };

  if (body && typeof body === 'object') {
    result = {
      protocolo: body.protocolo ? String(body.protocolo) : null,
      senha: body.senha ? String(body.senha) : null,
    };
  } else if (typeof body === 'string') {
    // Corrige aspas e estrutura
    let clean = String(body)
      .replace(/{{|}}/g, '')
      .replace(/(\w+)\s*:/g, '"$1":') // adiciona aspas nas chaves
      .replace(/'/g, '"') // troca aspas simples por duplas
      .replace(/,\s*}/g, '}') // remove vírgulas finais
      .trim();

    if (!clean.startsWith('{')) clean = `{${clean}}`;
    if (!clean.endsWith('}')) clean = `${clean}}`;

    const parsed = safeJsonParse(clean);

    if (parsed && (parsed.protocolo || parsed.senha)) {
      result = {
        protocolo: parsed.protocolo ? String(parsed.protocolo) : null,
        senha: parsed.senha ? String(parsed.senha) : null,
      };
    } else {
      result = extractFromString(clean);
    }
  }

  return { json: result };
});


## Saída

```json
{ "Mensagem": "Texto do andamento", "Observacao": "Detalhes do andamento" }
```

## Minha participação

Planejei, desenvolvi, testei e liberei o projeto.

## Sobre o arquivo

O `workflow.json` mostra apenas a estrutura do fluxo. Ele não é a versão funcional: a regra de tratamento, a consulta e a resposta foram substituídas por exemplos.

*Endereços, usuários, senhas, identificadores e dados reais foram removidos.*
