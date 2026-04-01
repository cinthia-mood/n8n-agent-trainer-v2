# Blocos de Coleta — Formulário por Segmento

Cada bloco tem destino diferente. Nunca misturar.

| Bloco | Destino |
|-------|---------|
| Bloco 1 — Negócio | RAG (conhecimento-negocio.md) |
| Bloco 2 — Catálogo de serviços | RAG (um PROC_XXX.md por procedimento) |
| Bloco 3 — Regras operacionais | RAG (regras-operacionais.md) + partes no Prompt |
| Bloco 4 — Comportamento | Prompt (prompt-comportamento.md) — NUNCA no RAG |

## Formas de Entrada — Resumo

| Tipo de Insumo | Workflow |
|---|---|
| Formulário preenchido | Extrair por bloco conforme seções abaixo |
| Documento de posicionamento | Leia `references/positioning-integration.md` antes de avançar |
| Tabela CSV de procedimentos | Use como entrada para Bloco 2 — ver instruções no Bloco 2 |
| Áudio transcrito | Tratar como formulário — extrair por bloco |
| Mistura de tipos | Combinar: posicionamento → Bloco 4, CSV → Bloco 2, formulário → demais |

> **Filosofia Mood:** nunca apresentar formulário em branco. Preencha o que já sabe (seja do CSV, do documento de posicionamento ou do segmento). O cliente apenas valida e completa.

---

## Bloco 1 — Informações do Negócio

*Destino: RAG → conhecimento-negocio.md*

- Nome da empresa / marca
- Descrição do negócio (o que faz, há quanto tempo, para quem)
- Endereço físico completo e ponto de referência
- Telefone de atendimento humano
- WhatsApp Business
- E-mail de contato
- Site (se houver)
- Redes sociais (@ de cada uma)
- Horário de funcionamento (dias úteis / sábado / domingo / feriados)
- O assistente virtual atende fora do horário? Quando a equipe retorna?
- Formas de pagamento aceitas (Pix, crédito, débito, dinheiro)
- Chave PIX (se pode divulgar)
- Aceita convênios? Quais? (se não, afirmar que não — dado negativo)
- Profissionais da equipe (nome, CRO/CRM, especialidade, procedimentos exclusivos)
- Diferenciais principais (tecnologias, certificações, pioneirismo na região)
- Estacionamento e acesso
- O que a empresa NÃO oferece / NÃO atende (reduz alucinação — fundamental)

---

## Bloco 2 — Catálogo de Serviços

*Destino: RAG → PROC_001.md, PROC_002.md... (um por procedimento)*

**Formas de entrada aceitas para o catálogo:**

1. **Documento/formulário** — coletar campo a campo com o cliente
2. **Tabela CSV** — extrair colunas e transformar em texto (ver mapeamento abaixo):
   - `PROCEDIMENTO` → nome principal do PROC
   - `VARIAÇÕES_NOMENCLATURA` → sinônimos (campo Sinônimos do PROC)
   - `CATEGORIA` → categoria do PROC
   - `PROFISSIONAL` → campo Profissional do PROC + metadado Supabase (`profissional`)
   - `TEMPO_REALIZAÇÃO` → campo Duração do PROC
   - `TEMPO_MÉDIO_RETORNO` → campo Régua de Retorno do PROC
   - `INDICADO_PARA` → campo "Para quem é indicado" do PROC
   - `VALOR` → campo Valor (verificar se pode divulgar)

> **Atenção:** A tabela CSV é ferramenta de entrada da skill. NÃO sobe para o Supabase.
> O Supabase recebe apenas os arquivos PROC_XXX gerados a partir dela (texto corrido, não tabela).

**Para cada serviço/procedimento, coletar:**

Identificação:
- Nome do procedimento
- Sinônimos (como o paciente/cliente chama — fundamental para busca vetorial)
- Código interno (PROC_XXX — atribuído pela Mood)
- Categoria (cirúrgico / estético / preventivo / clínico / etc.)
- Profissional responsável (exclusivo ou qualquer da equipe?)

Conhecimento básico:
- O que é / para que serve (linguagem simples, sem jargão)
- Para quem é indicado
- Contraindicações absolutas (quem NUNCA pode fazer)
- Contraindicações que exigem avaliação humana antes
- Como funciona (passo a passo simples, máx 5 etapas)
- O que está incluído no procedimento / avaliação
- O que NÃO está incluído (o que o paciente pode pensar que está mas não está)
- Duração do procedimento
- Durabilidade / frequência recomendada / ciclo de retorno (em dias)
- Cuidados antes do procedimento
- Cuidados após o procedimento

Comercial:
- Valor do procedimento (ou "informar que o valor é definido na avaliação")
- O valor pode ser divulgado pelo agente? (sim / não / "a partir de")
- Variações disponíveis (ex: clareamento consultório vs. caseiro)

Educação:
- Perguntas frequentes sobre este procedimento (5-7 mínimo)
- Objeções mais comuns e como responder
- Perguntas de triagem obrigatórias antes de sugerir agendamento

Esteira (coletar após catálogo completo):
- Este procedimento faz parte de uma esteira ou combo?
- Qual é a sequência natural? (ex: limpeza → clareamento → faceta)
- Existe upsell natural a partir deste procedimento?
- Quando sugerir: [após Xª visita / quando cliente mencionar Y / nunca ativamente]

---

## Bloco 3 — Regras Operacionais e Comerciais

*Destino: RAG → regras-operacionais.md + trechos de escalada no Prompt*

Agendamento:
- Como funciona (sistema próprio? WhatsApp? presencial?)
- Quem confirma o horário definitivo (agente ou equipe humana?)
- Existe taxa de avaliação? Valor? O que está incluído? Pode ser descontada?
- Existe sinal para reserva? Valor? Chave PIX? O que acontece após pagamento?
- O crédito da avaliação é pessoal ou pode ser transferido?
- Prazo mínimo para cancelar sem cobrança
- Política de no-show (perde o sinal? Cobra taxa?)
- Pacientes antigos pagam o sinal novamente?
- Como funciona encaixe de urgência

Pagamento:
- Formas aceitas (confirmar com o Bloco 1)
- Parcelamento: até quantas vezes, com ou sem juros
- Desconto para pagamento à vista (pode divulgar o percentual?)
- Condições especiais (informar ou redirecionar para humano?)

Escalada — sempre para humano:
- Urgência / dor intensa
- Contraindicação crítica detectada
- Reclamação ou insatisfação
- Análise de exame, foto ou radiografia
- Confirmação final de agendamento
- Negociação de preço ou condições especiais
- Parcelamento específico
- Questões jurídicas ou ameaças
- Paciente com comorbidades complexas
- Pedido de falar com pessoa específica

O agente PODE informar:
- [lista explícita do que o agente pode responder sem escalar]

O agente NUNCA pode informar:
- Preço de procedimentos (exceto se liberado explicitamente)
- Percentuais de desconto
- Diagnóstico ou indicação de procedimento
- Resultado esperado ou garantia
- CPF, RG, dados bancários, dados sensíveis do paciente

---

## Bloco 4 — Comportamento e Identidade do Agente

*Destino: Prompt (prompt-comportamento.md) — NUNCA vai para RAG*

Identidade:
- Nome do agente
- Gênero da persona (masculino / feminino / neutro)
- Tom de voz (formal / semiformal / descontraído)
- Usa emojis? Quais? Máximo por mensagem?
- Tamanho das respostas (curto / médio / contextual)
- Palavras e expressões PROIBIDAS (específicas do cliente)
- Palavras e expressões que devem ser EVITADAS em geral (diminutivos, "barato", "em conta", "poxa")

Condutas obrigatórias:
- Como se apresenta na primeira mensagem (saudação padrão)
- O que sempre faz antes de explicar (ex: perguntar se é para si ou outra pessoa)
- O que nunca faz (diagnóstico, promessa de resultado, preço de procedimento)
- Como reage a reclamações
- Quando e como escala para humano
- Frases padrão de escalada (ter variações — não repetir sempre a mesma)

Exemplos de tom (obter do cliente):
- Mensagem que o cliente GOSTA (exemplo real ou descrito)
- Mensagem que o cliente NÃO GOSTA (exemplo real ou descrito)

Posicionamento (se documento de posicionamento disponível):
- Narrativa principal do profissional / da empresa
- Público ideal (necessidade + desejo, não apenas faixa etária)
- Percepção desejada pelo paciente/cliente
- Tom que reflete o posicionamento
