# 📄 Workflow de Ingestão de Documentos — World Fantasy RAG

<div align="center">

![n8n](https://img.shields.io/badge/n8n-Workflow-orange?style=for-the-badge&logo=n8n)
![OpenAI](https://img.shields.io/badge/OpenAI-Embeddings-412991?style=for-the-badge&logo=openai)
![Supabase](https://img.shields.io/badge/Supabase-pgvector-3ECF8E?style=for-the-badge&logo=supabase)

**Processa PDFs do Supabase Storage, divide em chunks e gera embeddings vetoriais para alimentar o sistema RAG.**

</div>

---

## 📌 Visão Geral

Este workflow é responsável pela **ingestão de documentos** no sistema RAG da World Fantasy. Ele deve ser executado sempre que um novo documento for adicionado ou atualizado no Supabase Storage. O resultado é a tabela `document_chunks` populada com os trechos do documento e seus respectivos vetores semânticos, prontos para busca por similaridade.

---

## 🔁 Fluxo Completo

```
[Trigger Manual]
      ↓
[HTTP Request] — Baixa o PDF do Supabase Storage
      ↓
[Extract from File] — Extrai o texto do PDF
      ↓
[Code in JavaScript] — Divide o texto em chunks
      ↓
[HTTP Request1] — Gera embedding de cada chunk (OpenAI)
      ↓
[Create a row] — Salva chunk + embedding no Supabase
```

---

## 🧩 Nós do Workflow

---

### 1. `When clicking 'Execute workflow'` — Trigger Manual

**Tipo:** `manualTrigger`

Dispara o workflow manualmente. Não possui parâmetros — basta clicar em **Execute Workflow** no n8n para iniciar o processamento.

> ⚠️ Este workflow não tem trigger automático por design. A ingestão é feita sob demanda, sempre que um novo documento for adicionado ao bucket.

---

### 2. `HTTP Request` — Download do PDF

**Tipo:** `httpRequest`  
**Método:** `GET`

```
URL: https://jhkdcwzpxsvdsdyjnixp.supabase.co/storage/v1/object/public/
     Informacoes%20da%20World%20Fantasy/World_Fantasy_Completo.pdf
```

**Configuração especial:**
```json
"response": {
  "responseFormat": "file"
}
```

Baixa o PDF diretamente do bucket público do Supabase Storage como **dados binários**. O formato `file` é essencial — sem ele o n8n tentaria interpretar o PDF como texto e falharia.

**Output:** Arquivo binário do PDF no campo `data`.

---

### 3. `Extract from File` — Extração de Texto

**Tipo:** `extractFromFile`  
**Operação:** `pdf`

Nó nativo do n8n que extrai o conteúdo textual de arquivos PDF. Utiliza a biblioteca `pdfjs` internamente, suportando PDFs com texto nativo (não OCR).

**Input:** Arquivo binário no campo `data`  
**Output:** Objeto JSON com os campos:
- `text` — texto completo extraído do PDF
- `numpages` — número de páginas
- `numrender` — páginas renderizadas
- `info` — metadados do PDF (versão, autor, data de criação etc.)

> ℹ️ Não funciona com PDFs escaneados (imagens). Para esses casos seria necessário um serviço de OCR.

---

### 4. `Code in JavaScript` — Chunking do Texto

**Tipo:** `code`  
**Mode:** `Run Once for All Items`

```javascript
const fullText = $input.first().json.text;

const chunkSize = 500;  // Tamanho máximo de cada chunk em caracteres
const overlap = 50;     // Sobreposição entre chunks consecutivos
const chunks = [];

let start = 0;
while (start < fullText.length) {
  const end = Math.min(start + chunkSize, fullText.length);
  const chunk = fullText.slice(start, end).trim();
  
  // Ignora chunks muito pequenos (ruído ou espaços)
  if (chunk.length > 50) {
    chunks.push({
      json: {
        content: chunk,                              // Texto do chunk
        chunk_index: chunks.length,                  // Posição sequencial
        page_number: 1,                              // Página (simplificado)
        token_count: Math.floor(chunk.length / 4)   // Estimativa de tokens
      }
    });
  }
  
  // Avança garantindo que nunca trava em loop infinito
  const nextStart = start + chunkSize - overlap;
  if (nextStart <= start) break;
  start = nextStart;
}

return chunks;
```

**Parâmetros de chunking:**

| Parâmetro | Valor | Descrição |
|-----------|-------|-----------|
| `chunkSize` | 500 | Máximo de caracteres por chunk |
| `overlap` | 50 | Caracteres compartilhados entre chunks adjacentes |
| Mínimo para salvar | 50 | Chunks menores são descartados |

**Por que usar overlap?**

O overlap garante que informações que aparecem na fronteira entre dois chunks não sejam perdidas. Exemplo: se uma frase começa no final do chunk 1 e termina no início do chunk 2, o overlap faz com que ambos os chunks contenham parte dessa frase, evitando respostas incompletas.

```
Texto:    [====chunk 0====][====chunk 1====][====chunk 2====]
Overlap:              [--][--]         [--][--]
```

**Output:** Array de itens — um por chunk — cada um contendo `content`, `chunk_index`, `page_number` e `token_count`.

> ℹ️ A estimativa de tokens usa a fórmula `caracteres / 4`, que é uma aproximação válida para textos em português. O modelo `text-embedding-3-small` suporta até 8.191 tokens por requisição.

---

### 5. `HTTP Request1` — Geração de Embeddings

**Tipo:** `httpRequest`  
**Método:** `POST`  
**Autenticação:** OpenAI API (credencial salva no n8n)

```
URL: https://api.openai.com/v1/embeddings
```

**Body:**
```json
{
  "model": "text-embedding-3-small",
  "input": {{ JSON.stringify($json.content) }}
}
```

> O `JSON.stringify` é necessário para escapar corretamente caracteres especiais, quebras de linha e aspas que existem no texto do chunk. Sem ele, o JSON ficaria malformado e a requisição falharia.

**Modelo utilizado:** `text-embedding-3-small`
- Dimensões do vetor: **1536**
- Custo: ~$0.02 por 1 milhão de tokens
- Relação custo-benefício ideal para RAG

**Execução:** Este nó roda **uma vez para cada chunk** — se o documento gerou 8 chunks, serão feitas 8 chamadas à API da OpenAI.

**Output:** Objeto com o campo `data[0].embedding` — array de 1536 números float representando o significado semântico do chunk.

---

### 6. `Create a row` — Persistência no Supabase

**Tipo:** `supabase`  
**Operação:** `Create Row`  
**Tabela:** `document_chunks`

**Campos salvos:**

| Campo | Expressão | Descrição |
|-------|-----------|-----------|
| `content` | `$('Code in JavaScript').item.json.content` | Texto do chunk atual |
| `embedding` | `JSON.stringify($json.data[0].embedding)` | Vetor serializado como string |
| `chunk_index` | `$('Code in JavaScript').item.json.chunk_index` | Índice sequencial do chunk |
| `token_count` | `$('Code in JavaScript').item.json.token_count` | Estimativa de tokens |

> **Por que `.item` e não `.first()`?**  
> O `.item` referencia o **item atual da iteração**, enquanto `.first()` sempre retornaria o primeiro chunk. Como o nó anterior (HTTP Request1) processa cada chunk individualmente, precisamos de `.item` para que cada linha salva no banco corresponda ao chunk correto.

**Autenticação:** Supabase API com `service_role` key, que tem permissão de escrita irrestrita nas tabelas.

---

## 📊 Exemplo de Execução

Para um PDF de 2 páginas com ~3.500 caracteres:

```
Texto extraído: 3.500 caracteres
Chunks gerados: 8 chunks (500 chars cada, overlap 50)
Chamadas OpenAI: 8 requisições de embedding
Linhas inseridas: 8 registros na tabela document_chunks
```

---

## ⚠️ Observações Importantes

**Antes de rodar o workflow, limpe a tabela para evitar duplicatas:**
```sql
DELETE FROM document_chunks;
```

**Para verificar se a ingestão foi bem-sucedida:**
```sql
SELECT chunk_index, LEFT(content, 80) as preview, 
       (embedding IS NOT NULL) as has_embedding
FROM document_chunks
ORDER BY chunk_index;
```

**O workflow não verifica duplicatas automaticamente.** Rodar duas vezes sem limpar a tabela vai duplicar todos os chunks, prejudicando a qualidade das buscas.

---

## 🔧 Credenciais Necessárias

| Credencial | Nó | Tipo |
|------------|-----|------|
| `OpenAi account` | HTTP Request1 | OpenAI API Key |
| `Supabase account` | Create a row | Supabase URL + Service Role Key |

---

## 🔗 Relação com o Workflow de Chat

Este workflow **alimenta** o workflow de chat. Sem executá-lo, a tabela `document_chunks` fica vazia e a função `match_chunks` não retorna contexto algum, fazendo a IA responder "não encontrei essa info nos meus documentos".

```
Workflow de Ingestão → document_chunks → Workflow de Chat
```
