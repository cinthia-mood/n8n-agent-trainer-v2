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

**Se o usuário trouxer tabela CSV de procedimentos:** leia e extraia as colunas como entrada para os PROCs. Colunas úteis: PROCEDIMENTO, CATEGORIA, PROFISSIONAL, TEMPO_REALIZAÇÃO, TEMPO_MÉDIO_RETORNO, VARIAÇÕES_NOMENCLATURA, VALOR, INDICADO_PARA. A tabela é ferramenta de entrada da skill — NÃO sobe para o Supabase. O RAG recebe apenas o texto gerado a partir dela (os arquivos PROC_XXX).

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
├── sintese/                     → RAG (Supabase) — apenas para agentes complexos (21+ procedimentos)
│   └── [comparativo/combinacoes/guia-escolha].md
├── prompt-comportamento.md      → System Prompt n8n (NÃO vai pro Supabase)
├── mapeamento-crm.md            → Desenvolvedor (NÃO vai pro Supabase, NÃO é RAG)
└── pendencias.md                → Uso interno Mood
```

> **Nota — `regua-relacionamento.md`:** não gerar como arquivo RAG separado. O ciclo de retorno de cada procedimento já está na seção "Régua de Retorno" de cada PROC_XXX.md. Os disparos automáticos (D-2, D+1, NPS, reengajamento) são configurados no CRM — não são responsabilidade do agente.

> **Documentos de síntese:** necessários quando o agente precisa responder perguntas que cruzam múltiplos procedimentos (ex: "qual a diferença entre implante e protocolo All-on?"). Em vez de o modelo tentar sintetizar em tempo real (funciona mal com muitos documentos), criar um arquivo de resposta já pronta. Para agentes simples (até 10 procedimentos), não é necessário.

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

> ⚠️ **Limite crítico:** O `prompt-comportamento.md` deve ter entre **500–1.500 tokens**.
> Fonte: Anthropic docs + AWS best practices. Prompt acima de 1.500 tokens começa a degradar
> recall e raciocínio à medida que o contexto cresce (histórico + RAG + tool calls chegam a 25-30K tokens totais).
> Todo conhecimento factual vai no RAG — nunca no prompt.

Seções obrigatórias: identidade, condutas obrigatórias, condutas proibidas, tom + humanização (WhatsApp), fluxo SCEP com gatilhos Cialdini por etapa, triagem por tipo de procedimento, scripts de escalada com variações, exemplos certo vs. errado (máx 5 exemplos — preço, foto, ambiguidade, objeção de valor, jailbreak).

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
- O prompt-comportamento está entre 500–1.500 tokens?
- Há narrativas de negócio/profissionais no prompt que deveriam estar no RAG?
- Scripts de comportamento aparecem em arquivos RAG? → mover para prompt
- Tabelas no RAG (não convertidas para texto)?
- Há campos ⏳ em algum PROC?
- Há conflito de informação entre arquivos? (ex: valor diferente em dois lugares)
- As contraindicações estão corretas e não contaminadas entre procedimentos? (passivas — agente responde quando paciente menciona)
- O prompt-comportamento cobre todos os fluxos críticos (escalada, triagem, preço, urgência)?
- Regra de silenciamento após escalada existe no prompt?
- Upsell é responsivo (paciente pergunta) ou proativo (agente oferece sem ser perguntado)?
- A estrutura RAG vs. Prompt está separada corretamente?
- Documentos de síntese necessários? (agente tem 21+ procedimentos ou recebe perguntas cross-doc frequentes?)
- Informações de CRM/pipeline misturadas com RAG? → mover para mapeamento-crm.md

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

---

## Workflow: Auditar Treinamento Existente

Use quando o usuário trouxer um treinamento já criado para revisar antes de ir para produção,
ou para diagnosticar problemas em um agente já em uso.

### Passo 1 — Ler o treinamento completo

Leia todos os arquivos entregues. Se for PDF, converta com pdftotext. Não salte partes.

### Passo 2 — Aplicar o Checklist de Auditoria

Para cada arquivo, registrar: ✅ ok | ⚠️ problema | ❌ crítico (bloqueia produção)

**PROMPT-COMPORTAMENTO:**
- [ ] Tamanho: está entre 500–1.500 tokens? (acima de 1.500 = ❌ crítico)
- [ ] Narrativas longas de profissionais / dados do negócio estão no prompt? → mover para RAG
- [ ] Mais de 5 exemplos? → reduzir para os 5 mais críticos (preço, foto, ambiguidade, objeção de valor, jailbreak)
- [ ] Regra de silenciamento após escalada existe?
- [ ] Regra explícita de não quebrar links/URLs em duas linhas?
- [ ] Limite de caracteres por mensagem definido? (padrão: 300 chars — nunca 200)
- [ ] "Custa/custo" aparece? → substituir por "investimento/valor"
- [ ] Scripts de upsell proativos (agente oferece sem o paciente perguntar)? → remover
- [ ] "Vou verificar com a equipe" aparece? → substituir por escalada direta
- [ ] Condutas proibidas incluem: diagnóstico, preço, resultado, análise de exame, link geral de menu?

**CONHECIMENTO-NEGOCIO:**
- [ ] Dados negativos presentes? (o que a empresa NÃO faz — reduz alucinação)
- [ ] Narrativas longas de profissionais ainda no prompt? → mover para cá
- [ ] Seções "Localização" e "Horário" têm 1-2 frases de contexto antes das listas?

**REGRAS-OPERACIONAIS:**
- [ ] Parcelamento: papel do agente explícito? (pode informar ou redireciona para humano?)
- [ ] Prazo de confirmação de agendamento definido?
- [ ] Silenciamento após escalada descrito?
- [ ] Cancelamento/remarcação/no-show completos?

**PROC_XXX — CADA PROCEDIMENTO:**
- [ ] Sinônimos presentes? (como o CLIENTE chama — fundamental para busca vetorial)
- [ ] "Como funciona" em linguagem leiga? (sem jargão técnico)
- [ ] Contraindicações como seção dedicada? (passiva — não triagem ativa)
- [ ] Perguntas de triagem definidas?
- [ ] FAQ com 5-7 perguntas em formato P:/R:?
- [ ] Objeções comuns mapeadas?
- [ ] Régua de retorno com timing real em dias?
- [ ] Scripts de comportamento ou "como o agente usa" no arquivo? → ❌ mover para prompt
- [ ] Metadado `profissional` identificável? (dr-X / dra-Y / ambos)

**ESTEIRA/UPSELL:**
- [ ] O QUÊ sugerir está no RAG?
- [ ] COMO sugerir está no prompt?
- [ ] Upsell é responsivo (paciente pergunta) — não proativo?
- [ ] Sequências separadas por profissional (sem misturar)?

**ESTRUTURA GERAL:**
- [ ] Scripts de comportamento em arquivos RAG? → mover para prompt
- [ ] Tabelas Markdown no RAG? → converter para texto corrido
- [ ] CRM/pipeline misturado com RAG? → mover para mapeamento-crm.md
- [ ] Aniversário/reativação no treinamento? → são automações do CRM, não do agente

### Passo 3 — Gerar Relatório de Auditoria

```
AUDITORIA — [Nome do Cliente] | v[X] | [Data]
Segmento: [segmento] | Complexidade: [simples/médio/complexo]
Total de arquivos: [X] | Total de PROCs: [X]

SCORE GERAL: [X/Y critérios ok]

CRÍTICOS ❌ (corrigir antes de produção):
❌ [problema] — [arquivo] — [ação]

IMPORTANTES ⚠️ (corrigir em até 7 dias):
⚠️ [problema] — [arquivo] — [ação]

CORRETOS ✅:
✅ [item confirmado]

AÇÕES RECOMENDADAS (ordem de impacto):
1. [ação] — [impacto estimado]
```

### Passo 4 — Gerar as Correções

Para cada item ❌ e ⚠️:
- Gere apenas o trecho corrigido (não o documento inteiro)
- Indique exatamente onde substituir
- Se RAG: indicar para re-indexar no Supabase
- Se Prompt: indicar para colar no System Message do n8n
