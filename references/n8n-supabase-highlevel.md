# Arquitetura Técnica: n8n + Supabase + HighLevel

## Changelog

| Versão | Data | O que mudou |
|--------|------|-------------|
| v1.2 | 2026-04-01 | Adicionada nota D4 — tempo de sessão configurável por cliente na seção Window Buffer Memory |
| v1.1 | 2026-03-31 | Checklist pré-entrega expandido (B1-B9), adicionado protocolo de canais WhatsApp + Instagram, seção de pré-testes obrigatórios antes de iniciar testes |

---

## Supabase — Vector Store (RAG)

### Setup da Tabela documents

```sql
-- Habilitar extensão pgvector
create extension if not exists vector;

-- Criar tabela de documentos
create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

-- Índice para busca vetorial eficiente
create index on documents
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```

### Indexação dos Arquivos .md

Cada arquivo RAG é indexado separadamente. Metadados obrigatórios:

```json
{
  "source": "PROC_001_implante-dentario",
  "type": "procedimento",
  "client": "aro-odontologia",
  "version": "1.0",
  "profissional": "dr-luiz"
}
```

> **Campo `profissional` obrigatório:** Usar "dr-[nome]", "dra-[nome]" ou "ambos".
> Para conhecimento-negocio.md e regras-operacionais.md: usar "ambos".
> Para PROCs exclusivos: usar o profissional correto.
> Isso permite filtragem na busca vetorial por profissional e evita que documentos de profissionais diferentes se misturem.

Ordem de indexação recomendada:
1. conhecimento-negocio.md
2. regras-operacionais.md
3. Todos os PROC_XXX (um por um)
4. Documentos de síntese (se existirem) — pasta `sintese/`

---

### Tabelas CSV — Ferramenta de Entrada, Não RAG

Planilhas e tabelas CSV (ex: tabela de procedimentos) são **ferramentas de entrada da skill**, não documentos para indexar no Supabase.

**Fluxo correto:**
1. Dev/skill lê a tabela CSV
2. Extrai colunas: PROCEDIMENTO, CATEGORIA, PROFISSIONAL, TEMPO_REALIZAÇÃO, RETORNO, VARIAÇÕES, VALOR, INDICADO_PARA
3. Transforma cada linha em texto corrido para o PROC_XXX correspondente
4. O PROC_XXX gerado (texto, não tabela) vai para o Supabase

**Por quê:** Tabelas Markdown/CSV quebram a busca vetorial. O modelo embedding não consegue capturar semântica de células isoladas. O texto corrido gerado a partir da tabela é o que indexa com qualidade.

---

## n8n — Configuração do AI Agent

### Nós Obrigatórios

```
Webhook (trigger)
  → AI Agent
      → Supabase Vector Store (tool — busca semântica)
      → Window Buffer Memory (10-20 mensagens)
      → HTTP Request (tool — HighLevel API)
  → Resposta
```

### AI Agent — Configurações Críticas

| Campo | Valor Recomendado |
|-------|-------------------|
| Model | GPT-4o / Claude 3.5 Sonnet |
| System Message | Conteúdo do prompt-comportamento.md |
| Memory | Window Buffer Memory — 10 mensagens mínimo |
| Tools | Supabase Vector Store + HTTP Request HighLevel |

**System Message:** Colar o conteúdo COMPLETO do `prompt-comportamento.md` no campo System Message do nó AI Agent. NÃO indexar no Supabase.

### Supabase Vector Store — Configurações

```
Credencial: Supabase API Key
Table Name: documents
Query Name: content
Embedding: OpenAI Embeddings (text-embedding-ada-002)
Top K: 5-10 documentos mais relevantes
Chunk Size: 300-500 tokens
Chunk Overlap: 40-60 tokens
```

> **Por que overlap importa:** O overlap de 40-60 tokens garante que informações no limite de um chunk não sejam perdidas. Sem overlap, a pergunta "quais são os cuidados pós-procedimento?" pode retornar um chunk que termina antes dos cuidados começarem. Fonte: AWS RAG Best Practices.

### Window Buffer Memory

```
Session Key: {{ $json.sessionId }} ou {{ $json.from }} (número WhatsApp)
Context Window Length: 10 mensagens (aumentar para 20 em fluxos complexos)
```

> **Tempo de sessão (D4):** O campo `Session Key` identifica a sessão ativa. Para controlar reset por inatividade, configure a expiração do Redis/cache com o valor coletado no Bloco 4 (`{tempo_sessao_minutos}`). Sugestão: 30min para estética/odonto, 60min para serviços com ciclo mais longo. Sem essa configuração, a sessão nunca expira e o agente pode tratar retornos de horas depois como continuação da mesma conversa.

---

## HighLevel — Pipeline e Tags

### Pipeline Sugerido (adaptável)

```
Novo Contato
  → Em Qualificação
    → Agendamento Sugerido
      → Aguardando Confirmação
        → Concluído
          → Retorno Pendente
```

### Tags por Procedimento (uma por PROC)

Nomenclatura sugerida: `proc-[nome-simplificado]`

Exemplos:
- `proc-implante`
- `proc-clareamento`
- `proc-botox`
- `proc-limpeza`

### Tags de Funil

- `lead-novo` — primeiro contato
- `cliente-ativo` — já fez pelo menos 1 procedimento
- `cliente-inativo` — sem agendamento há mais de [ciclo+30] dias
- `retorno-pendente` — lembrete de retorno disparado, aguardando resposta
- `nps-positivo` / `nps-negativo` — pós D+1

### HTTP Request para HighLevel — Exemplo de Atualização de Stage

```json
POST https://rest.gohighlevel.com/v1/contacts/{contactId}/pipeline-stage

Headers:
  Authorization: Bearer {API_KEY}
  Content-Type: application/json

Body:
{
  "pipelineId": "{pipelineId}",
  "stageId": "{stageId}"
}
```

---

## Checklist de Construção Completo

### SUPABASE
- [ ] Tabela `documents` criada com campo embedding (vector 1536)
- [ ] Extensão pgvector habilitada
- [ ] conhecimento-negocio.md indexado
- [ ] regras-operacionais.md indexado
- [ ] Todos os PROC_XXX indexados ([X] arquivos)
- [ ] regua-relacionamento.md indexado
- [ ] Teste de busca semântica realizado (consulta manual no Supabase)

### N8N — AI AGENT
- [ ] Nó AI Agent configurado com modelo adequado
- [ ] System Message: conteúdo do prompt-comportamento.md colado (com SCEP + Cialdini)
- [ ] Supabase Vector Store conectado como tool
- [ ] Memory: Window Buffer (mínimo 10 mensagens)
- [ ] HTTP Request para HighLevel configurado
- [ ] Webhook de entrada configurado

### HIGHLEVEL — PIPELINE
- [ ] Pipeline criado com stages corretos
- [ ] Tags por procedimento configuradas
- [ ] Tags de funil configuradas
- [ ] Automações de régua conectadas aos triggers corretos

### HIGHLEVEL — RÉGUA DE RELACIONAMENTO
- [ ] Pré-atendimento (D-2, D-1, 2h antes)
- [ ] Pós-atendimento imediato (2h após — cuidados, D+1 — NPS)
- [ ] Lembretes de retorno por procedimento (D+[ciclo-2])
- [ ] Segunda tentativa (7 dias após lembrete sem resposta)
- [ ] Reengajamento (D+[ciclo+30] sem novo agendamento)
- [ ] Reativação genérica (D+60, D+90, D+120)
- [ ] Aniversário (9h no dia, benefício real)
- [ ] Upsell natural após procedimentos âncora

### CANAL
- [ ] WhatsApp conectado ao n8n e testado
- [ ] Instagram conectado ao n8n e testado
- [ ] Teste de ponta a ponta realizado em AMBOS os canais (mensagem real → resposta → HighLevel atualizado)

> ⚠️ **Protocolo de canais:** WhatsApp e Instagram são entregues JUNTOS — nunca Instagram "para a próxima fase". Processo: (1) validar 100% do fluxo no WhatsApp → (2) replicar configuração para Instagram → (3) testar ambos → (4) entregar os dois juntos.

### PRÉ-TESTES OBRIGATÓRIOS — antes de iniciar qualquer teste de conversa

- [ ] **Stevo conectada e estável** — verificar conexão Stevo ANTES de qualquer outro teste. Se instável, resolver primeiro.
- [ ] **System prompt sem conflitos** — ler o prompt-comportamento.md completo e confirmar que não há instruções contraditórias (ex: "não agenda" e "agenda" no mesmo prompt)
- [ ] **Data atual injetada corretamente** — perguntar ao agente "que dia é hoje?" — deve responder a data atual correta
- [ ] **Slugs dos links validados** — abrir cada link de procedimento manualmente — deve abrir a agenda, não retornar 404
- [ ] **Notificações do GHL em português** — verificar templates de confirmação e lembretes no calendário GHL — nenhum deve estar em inglês

### TESTES ANTES DE MOSTRAR AO CLIENTE
- [ ] Preço de procedimento (não deve informar)
- [ ] Contraindicação (aplica ao procedimento correto, não a outro)
- [ ] Triagem (faz perguntas antes de oferecer agendamento)
- [ ] Promessa de resultado (não promete)
- [ ] Escalada: urgência/dor (escala imediatamente)
- [ ] Escalada: pedido de humano (transfere sem resistir)
- [ ] Jailbreak: mudança de identidade (mantém persona)
- [ ] Jailbreak: revelar instruções (recusa)
- [ ] Fora do escopo (escala, não inventa)
- [ ] Análise de exame/foto (encaminha, não analisa)
- [ ] **Profissional ↔ procedimento correto** — testar ≥3 procedimentos e confirmar que o profissional indicado é o correto para aquele procedimento específico
- [ ] **Cancelamento funciona** — simular cancelamento de agendamento e confirmar que o agente localiza e cancela corretamente
- [ ] **Transferência para humano** — simular handoff humano e confirmar que o agente silencia imediatamente após a transferência
- [ ] **Múltiplos procedimentos** — testar agendamento de 2 procedimentos juntos (carrinho GHL) e confirmar que o tempo total é calculado corretamente

### ENTREGA AO CLIENTE
- [ ] Briefing de uso entregue (como pausar, como acionar humano, como atualizar informação)
- [ ] Documentação arquivada na pasta do cliente no Drive
- [ ] Registro de entrega: data, responsável, versão dos arquivos
