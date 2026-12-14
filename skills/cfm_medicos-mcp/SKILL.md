---
name: cfm_medicos-mcp
description: Skill da REST API do CFM Cadastro de Médicos na MCP.AI: 1 endpoint em /api/cfm_medicos. Consulta o registro de um médico no Conselho Federal de Medicina a partir do número do CRM e da UF: situação, especialidades, graduação e inscrições em outros estados. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# CFM Cadastro de Médicos — REST API skill

Você tem acesso à **CFM Cadastro de Médicos** REST API na MCP.AI.

> Consulta o registro de um médico no Conselho Federal de Medicina a partir do número do CRM e da UF: situação, especialidades, graduação e inscrições em outros estados. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/cfm_medicos
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/cfm_medicos/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"CRM":"...","UF":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/cfm_medicos/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `cfm_medicos_consultar`

Consulta o registro de um médico no Conselho Federal de Medicina a partir do número do CRM e da UF: situação, especialidades, graduação e inscrições em outros estados. _(POST /api/cfm_medicos/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `CRM` | string | Sim | Número de inscrição do médico no CRM (só números). |
| `UF` | string | Sim | Sigla da UF do CRM (ex.: SP). |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_cfm_medicos` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
