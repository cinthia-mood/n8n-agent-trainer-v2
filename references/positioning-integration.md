# Como Usar Documentos de Posicionamento como Entrada

Quando o usuário trouxer um documento de posicionamento (FASE 1 / FASE 2 de posicionamento), extraia as seguintes informações e mapeie para os arquivos de destino corretos.

---

## O que Extrair do Documento de Posicionamento

### Para o prompt-comportamento.md (Bloco 4)

**Narrativa Principal** → seção de Identidade + tom de voz
- "Arquiteto da Reabilitação Digital" → o agente deve reforçar esta autoridade nas conversas
- Frase narrativa principal → pode ser usada como âncora de valor no fluxo SCEP, etapa E (Explicação)

**Proposta de Valor** → seção de Gatilhos de Conversão (Cialdini)
- Tecnologias diferenciadoras → gatilho de Autoridade (topo do funil)
- Benefícios funcionais ("paciente que faria 10 consultas resolve em 2") → gatilho de Ancoragem (fundo do funil)
- Eliminação do medo ("sedação consciente") → gatilho de Afeição + redução de objeção

**Percepção Desejada** → define o tom do agente
- "Confiável, tecnológico, humano" → o agente deve soar humano mas citar tecnologia
- "Autoridade em estética natural" → o agente educa, não vende

**Medos Principais do Público** → perguntas de triagem + scripts de acolhimento
- "Medo de dor" → agente menciona sedação quando o paciente demonstra ansiedade
- "Parecer operada" → agente enfatiza naturalidade antes de mencionar procedimento

**Gatilhos de Decisão** → quando e como conduzir para agendamento
- "Evento social" → urgência real
- "Perda recente do dente" → urgência funcional

---

### Para o conhecimento-negocio.md (Bloco 1)

**Posicionamento integrado da clínica** → seção de Diferenciais
- "Dois especialistas com foco claro" → listar especialidades de forma separada e clara
- Tecnologias exclusivas na região → listar como diferenciais concretos

**Público Ideal** → NÃO vai para o RAG diretamente — vai para o Prompt
- Mas os dados negativos sim: "não atende convênios", "não tem outros profissionais além de X e Y"

---

### Para os PROC_XXX (Bloco 2)

**Proposta de valor por procedimento** → seção "O que está incluído" + FAQ
- Ex: "Dossiê Digital de Reabilitação" → descrever os entregáveis como parte da avaliação
- Ex: "Mapa de Gerenciamento da Face" → detalhar as 4 pilares e o plano de 12 meses

**Sequências de esteira** → seção "Esteira e Upsell Natural" de cada PROC
- Ex: "Limpeza → Clareamento → Faceta" → mapear no PROC_limpeza e no PROC_clareamento
- Ex: "Botox → Preenchimento → Bioestimulador" → mapear na régua de relacionamento

---

## Estrutura Típica: Dois Profissionais com Especialidades Distintas

Quando a empresa tem 2+ profissionais com posicionamentos diferentes (como Dr. Luiz e Dra. Maíra na Aro), o comportamento do agente deve:

1. **Identificar para qual profissional direcionar** com base no procedimento de interesse
2. **Usar a narrativa correta do profissional** ao explicar o procedimento
3. **Não misturar os posicionamentos** — procedimento cirúrgico usa narrativa do cirurgião, estético usa narrativa da especialista em estética

**No prompt-comportamento.md**, criar seção:
```
## Direcionamento por Profissional

**[Dr./Dra. A — Narrativa: "X"]:**
Procedimentos: [lista]
Proposta de valor: [frase curta da narrativa]

**[Dr./Dra. B — Narrativa: "Y"]:**
Procedimentos: [lista]
Proposta de valor: [frase curta da narrativa]

**Ambos fazem:** [procedimentos compartilhados]
Regra: Se o paciente não especificar preferência para [procedimentos compartilhados], perguntar: "Você tem preferência de profissional ou quer que eu veja a disponibilidade?"
```

---

## Exemplo de Aplicação: Clínica Aro

**Entrada:** FASE 1 - POSICIONAMENTO REAL DA CLÍNICA ARO.md

**Extração para prompt-comportamento.md:**

```
## Direcionamento por Profissional

**Dr. Luiz Henrique Aro (CROSP 88206) — "Arquiteto da Reabilitação Digital":**
Procedimentos: implante, canal, extrações, enxertos, próteses, coroas, facetas, raspagem...
Proposta de valor: "Reabilitação e implantes com previsibilidade, conforto e agilidade, do planejamento digital ao sorriso funcional."
Gatilho de autoridade: scanner intraoral + laboratório próprio + sedação consciente

**Dra. Maíra Ferreira Perrin Tamietti (CRO 81226) — "Especialista em Longevidade e Estética Natural":**
Procedimentos: botox, preenchimentos, bioestimuladores, Skinvive, HIFU, laser, aparelhos...
Proposta de valor: "Estética facial natural com planejamento, acompanhamento e manutenção."
Gatilho de autoridade: plano de 12 meses + Mapa de Gerenciamento da Face

**Ambos fazem:** Limpeza, clareamento, restaurações simples, laserterapia, placa de contenção.
```

**Extração para conhecimento-negocio.md:**
```
## Diferenciais da Clínica Aro (exclusivos na região de Itapeva)
1. Scanner intraoral + laboratório próprio (CAD/CAM) — próteses em até 48h
2. Sedação consciente com óxido nitroso — pioneiro na região
3. Limpeza premium com eritritol (Air-polishing) — sem irritar gengiva
4. Implante com prótese imediata — sair com o dente no dia da cirurgia (quando indicado)
5. Visualização 3D do sorriso futuro antes do tratamento

## A Clínica Aro NÃO oferece
- Não atende planos ou convênios odontológicos
- Não tem profissionais além do Dr. Luiz e da Dra. Maíra
- Não confirma agendamentos pelo assistente virtual
```

**Extração para PROC_028_avaliacao-reabilitacao-oral.md:**
```
## O que está incluído na Avaliação com Dr. Luiz — "Dossiê Digital de Reabilitação"
- Escaneamento 3D completo da boca
- Simulação digital do sorriso (mock-up — paciente vê o resultado antes de começar)
- Planejamento cirúrgico guiado por computador (quando aplicável)
- Plano de tratamento estruturado (duração, o que será feito, cronograma, próximos passos)
- Documento físico ou digital para levar para casa
```
