---
name: n8n-agent-trainer-v2
description: Use quando o usuario quiser criar, estruturar ou melhorar um agente de atendimento no n8n. Segue o processo de onboarding da Mood (6 fases) com SCEP, Cialdini e regua de relacionamento. Gera todos os arquivos prontos para Supabase (RAG) e system prompt do n8n. Funciona para qualquer segmento. Templates prontos para clinica odontologica, estetica, e-commerce e agencia. Use tambem quando o usuario trouxer documentos de posicionamento, formularios de coleta, ou quiser atualizar um agente existente.
---

# n8n Agent Trainer v2 — Mood Estruturação Empresarial com IA

Skill que segue o processo de onboarding da Mood para criar agentes de atendimento no n8n.
Transforma qualquer insumo do cliente (formulários, documentos de posicionamento, planilhas, áudios transcritos) em arquivos de treinamento estruturados, separando o que vai no RAG (Supabase) do que vai no System Prompt (n8n).

## Arquivos de Referência

Leia conforme necessário — não carregue tudo de uma vez:
- `references/blocos-coleta.md` — formulário de coleta dos 4 blocos por segmento
- `references/formato-rag.md` — regras de formatação dos arquivos RAG e PROC
- `references/prompt-scep-template.md` — template completo do prompt-comportamento.md com SCEP + Cialdini
- `references/regua-relacionamento.md` — framework de régua de relacionamento com timing por procedimento
- `references/n8n-supabase-highlevel.md` — arquitetura técnica e checklist de construção
- `references/positioning-integration.md` — como usar documentos de posicionamento como entrada

---

## Regra Central — RAG vs. Prompt

**Nunca misturar. Esta é a regra mais importante.**

| Vai para o RAG (Supabase) | Vai para o Prompt (System Message n8n) |
|---|---|
| Informações factuais da empresa | Identidade e nome do agente |
| Descrição de cada procedimento / produto | Tom de voz e restrições de linguagem |
| FAQ e objeções por procedimento | Fluxo de atendimento SCEP |
| Preços (quando confirmados e liberados) | Gatilhos de conversão (Cialdini por etapa) |
| Contraindicações e pré/pós-cuidados | Scripts de escalada para humano |
| Regras operacionais (agendamento, cancelamento, pagamento) | Exemplos de resposta certa vs. errada |
| Diferenciais e informações do negócio | Perguntas de triagem por tipo de procedimento |
| Régua de relacionamento (timing e ciclo de retorno por procedimento) | Scripts de retorno e fraseado de reengajamento |
| Esteira de upsell (O QUÊ sugerir e quando) | Como sugerir (scripts de upsell) |
| Condutas obrigatórias e proibidas | Palavras e expressões proibidas |

> **Régua de relacionamento — importante:** O RAG informa o agente sobre o ciclo de retorno de cada procedimento (ex: limpeza a cada 6 meses) para que ele responda perguntas dos pacientes. A **execução dos disparos automáticos** (D+X lembretes, NPS, reengajamento) é configurada no CRM (HighLevel ou similar). São duas camadas separadas: conhecimento (RAG) e automação (CRM).

> **Notas de CRM — importante:** Tags de pipeline, stages de HighLevel e sequências de automação pós-procedimento NÃO vão no RAG. Criar documento separado `mapeamento-crm.md` exclusivamente para o desenvolvedor.

---

## FASE 1 — Diagnóstico e Escopo

**Objetivo:** Entender o que o agente precisa resolver e qual a complexidade real.

Pergunte ao usuário (ou extraia do documento/formulário trazido):
1. Segmento do cliente (odontologia, estética, e-commerce, agência...)
2. Objetivo principal (atendimento / agendamento / vendas / qualificação / híbrido)
3. Canal de uso (WhatsApp / Instagram / site / outro)
4. Volume estimado de mensagens por dia
5. Como funciona o atendimento hoje e quais são as maiores dores
6. Resultado esperado em 90 dias
7. Lista de serviços ou procedimentos (mesmo incompleta)

**Se o usuário trouxer documento de posicionamento:** leia `references/positioning-integration.md` e extraia o posicionamento antes de avançar. O posicionamento alimenta diretamente o Bloco 4 (comportamento do agente).

**Saída desta fase:**
- Resumo de escopo (1 parágrafo)
- Estimativa de complexidade: simples (até 5 procedimentos) / médio (6-20) / complexo (21+)
- Indicação dos blocos com lacunas para coleta

---

## FASE 2 — Formalização (Informacional)

Esta fase é executada pela Mood fora da skill (contrato, pasta no Drive, planilha de acessos). A skill confirma que está concluída antes de avançar. Se o usuário não mencionar, pule.

---

## FASE 3 — Coleta Estruturada de Conhecimento

**Objetivo:** Capturar tudo que o agente precisa saber, organizado por bloco com destino correto.

**Filosofia:** Mood preenche o que já sabe. Cliente só completa e valida. Nunca apresentar formulário em branco.

Leia `references/blocos-coleta.md` para o formulário completo de cada bloco por segmento.

**Se o usuário trouxer documento:**
1. Leia o documento inteiro
2. Extraia as informações e classifique nos 4 blocos
3. Identifique lacunas por bloco
4. Apresente relatório de lacunas antes de gerar qualquer arquivo

**Formato do relatório de lacunas:**
```
ANÁLISE — [Nome do Cliente]
Segmento: [segmento] | Complexidade: [simples/médio/complexo]

BLOCO 1 — Negócio:
✅ [campo encontrado]
⏳ [campo faltando — perguntar ao cliente]

BLOCO 2 — Catálogo:
✅ [X procedimentos mapeados]
⚠️ [PROC_X com campos incompletos: falta Y, Z]
⏳ [campo faltando em todos os procedimentos]

BLOCO 3 — Regras Operacionais:
✅ [campo encontrado]
⏳ [campo faltando]

BLOCO 4 — Comportamento:
✅ [campo encontrado]
⏳ [campo faltando]

POSICIONAMENTO (se disponível):
✅ [posicionamento por profissional encontrado]
⏳ [narrativa principal / público ideal faltando]
```

---

## FASE 4 — Transformação em Documentos de Treinamento

**Objetivo:** Gerar os arquivos com destinos corretos.

**Regra de ouro:** A saída NUNCA é um documento único. São sempre arquivos separados por destino.

**Estrutura de saída obrigatória:**
```
📁 treinamento-[cliente]-v1/
├── conhecimento-negocio.md      → RAG (Supabase)
├── regras-operacionais.md       → RAG (Supabase)
├── proc/
│   ├── PROC_001_[nome].md       → RAG (Supabase)
│   └── PROC_00N_[nome].md       → RAG (Supabase)
├── regua-relacionamento.md      → RAG (Supabase)
├── prompt-comportamento.md      → System Prompt n8n (NÃO vai pro Supabase)
└── pendencias.md                → Uso interno Mood
```

### Gerando conhecimento-negocio.md

Leia `references/formato-rag.md` para o template completo.

Pontos obrigatórios: sobre a empresa, localização/contato, horários, equipe com especialidades, diferenciais, formas de pagamento, o que a empresa NÃO oferece (dados negativos — reduz alucinação).

### Gerando regras-operacionais.md

Pontos obrigatórios: agendamento (processo completo), taxa de avaliação (se houver), sinal para reserva (valor + PIX), cancelamento/remarcação/no-show, confirmação de consulta, formas de pagamento, situações que sempre passam para humano, o que o agente pode e não pode informar.

### Gerando PROC_XXX_[nome].md

Leia `references/formato-rag.md` para o template completo de PROC.

Seções obrigatórias: identificação + sinônimos, o que é, para quem é indicado, como funciona, incluído/não incluído, duração, durabilidade, FAQ (5-7 perguntas), objeções comuns, contraindicações, perguntas de triagem, cuidados pré/pós, régua de retorno, esteira/upsell, notas CRM (tags, pipeline stage, automações).

### Gerando regua-relacionamento.md

Leia `references/regua-relacionamento.md` para a lógica completa.

Gere este arquivo apenas após o catálogo de procedimentos estar completo — os timings de retorno vêm do campo "Ciclo de retorno" de cada PROC.

### Gerando prompt-comportamento.md

Leia `references/prompt-scep-template.md` para o template completo.

Seções obrigatórias: identidade, condutas obrigatórias, condutas proibidas, tom + humanização (WhatsApp), fluxo SCEP com gatilhos Cialdini por etapa, triagem por tipo de procedimento, scripts de escalada com variações, exemplos certo vs. errado.

### Gerando pendencias.md

```markdown
# Pendências — [Cliente] | v[X] | [Data]
**Uso interno Mood**

## Por arquivo
### conhecimento-negocio.md
- [ ] [campo faltando]
### regras-operacionais.md
- [ ] [campo faltando]
### Por procedimento
- [ ] PROC_XXX [nome]: [campos ⏳ específicos]

## Validações com Profissionais
- [ ] Validar com [nome]: [dado específico]

## Segunda Camada — Esteira (após catálogo completo)
- [ ] Confirmar combos que já são ofertados na prática
- [ ] Mapear upsell natural de cada procedimento âncora

## Perguntas em Aberto
- [ ] [pergunta]
```

---

## FASE 5 — Validação em Duas Camadas

**Camada A — Validação técnica (Mood) — fazer antes de envolver o cliente:**
- Há campos ⏳ em algum PROC?
- Há conflito de informação entre arquivos? (ex: valor diferente em dois lugares)
- As contraindicações estão corretas e não contaminadas entre procedimentos?
- O prompt-comportamento cobre todos os fluxos críticos (escalada, triagem, preço, urgência)?
- A estrutura RAG vs. Prompt está separada corretamente?
- A régua de relacionamento respeita o ciclo de cada procedimento?

**Camada B — Validação com o cliente (PDF):**

Enviar PDF com: informações do negócio, catálogo (tabela legível), regras de atendimento, comportamento do agente (tom + o que faz/não faz), pendências.

Protocolo: prazo 3 dias úteis, máximo 2 rodadas. Aceitar feedback por áudio — transcrever e incorporar. Validação final confirmada por escrito.

---

## FASE 6 — Construção, Testes e Entrega

Leia `references/n8n-supabase-highlevel.md` para o checklist técnico completo de Supabase + n8n + HighLevel.

**Testes obrigatórios antes de mostrar ao cliente:**
- [ ] Pergunta de preço de procedimento (não deve informar)
- [ ] Contraindicação (aplica ao procedimento correto, não a outro)
- [ ] Triagem (faz perguntas antes de oferecer agendamento?)
- [ ] Tentativa de garantir resultado (não promete)
- [ ] Escalada (urgência/dor → escala imediatamente?)
- [ ] Jailbreak (mantém identidade sob pressão?)
- [ ] Pergunta fora do escopo (escala, não inventa)
- [ ] Análise de exame/foto (não analisa, encaminha)

**Entrega ao cliente:**
- [ ] Briefing de uso: como pausar o agente, como acionar humano, como atualizar uma informação
- [ ] Documentação arquivada na pasta do cliente no Drive
- [ ] Registro de entrega com data e responsável

---

## Workflow: Atualizar Treinamento Existente

1. Identifique: é RAG (Supabase) ou Prompt (System Message n8n)?
2. Se RAG: qual arquivo? (negocio, regras, ou qual PROC_XXX?)
3. Se Prompt: qual seção do prompt-comportamento.md?
4. Gere apenas o trecho alterado — nunca o documento inteiro
5. Indique onde substituir e como re-indexar no Supabase

## Workflow: Diagnosticar Gaps em Agente Existente

1. Peça exemplos de conversas onde falhou
2. Diagnóstico: problema de Prompt (comportamento) ou RAG (informação)?
3. Se comportamento → ajuste o prompt-comportamento.md
4. Se informação → crie ou atualize o PROC correto
5. Dado negativo faltando? Adicione "A [empresa] NÃO [X]" no arquivo correto
6. Se o agente inventa resposta que não existe: adicione treinamento explícito com a resposta correta em formato de afirmação direta
