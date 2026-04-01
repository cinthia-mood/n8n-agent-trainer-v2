# Formato dos Arquivos RAG — Regras de Formatação

## Regras Gerais

1. **Afirmações diretas** — nunca instruções condicionais, nunca formato Q&A puro
   - Bom: "O horário de funcionamento é segunda a sexta das 9h às 18h."
   - Ruim: "Quando perguntarem sobre horário, diga que funciona de 9h às 18h."

2. **Um arquivo por tópico** — não misturar negócio + procedimento + regras no mesmo arquivo

3. **Todos os dados juntos** — produto: nome + descrição + valor + duração + duração do resultado no mesmo bloco

4. **Dados negativos obrigatórios** — o que a empresa NÃO faz reduz alucinação drasticamente
   - "A clínica não atende convênios odontológicos."
   - "O agente não informa preço de procedimentos."

5. **Sinônimos no início** — fundamental para busca vetorial recuperar o documento correto

6. **Headers claros** com ## e ### — o modelo usa para navegar o documento

7. **FAQ em P:/R:** quando aplicável — mas apenas no bloco de FAQ, não em todo o documento. Pesquisa de RAG confirma que Q&A em FAQs melhora recuperação semântica (user query = pergunta → match melhor com pergunta indexada). Fora da seção FAQ, usar afirmações diretas.

8. **Scripts de comportamento NUNCA vão no RAG** — qualquer instrução sobre como o agente deve falar, responder ou se comportar vai exclusivamente no `prompt-comportamento.md`. Se estiver no RAG, o agente pode recuperar o script fora de contexto e usá-lo como resposta quando não é adequado.

9. **Frases de contexto antes de listas** — cada seção começa com 1-2 frases antes de dados, bullets ou tabelas
   - Bom: "A Clínica X aceita as seguintes formas de pagamento: Pix, cartão de crédito e débito."
   - Ruim: `## Formas de Pagamento` seguido direto de lista com `-`
   - Por quê: o chunking por tokens corta no meio de seções. Se um chunk começa direto numa lista sem contexto, o modelo não sabe a qual tópico ela pertence. A frase de contexto garante semântica mesmo após o corte.

10. **Tabelas → texto corrido antes de indexar** — tabelas Markdown quebram a busca vetorial
    - Converter linhas de tabela em frases naturais antes de enviar ao Supabase
    - Bom: "O clareamento dura em média 60 minutos e o resultado persiste por 12-18 meses com bons cuidados."
    - Ruim: `| Clareamento | 60 min | 12-18 meses |`
    - Exceção: tabelas são aceitáveis em arquivos que NÃO vão pro Supabase (mapeamento-crm.md, pendencias.md)

---

## Configuração de Chunking (para o nó de indexação no n8n)

| Parâmetro | Valor Recomendado | Por quê |
|---|---|---|
| Chunk size | 300–500 tokens | Grande o suficiente para ter contexto, pequeno o suficiente para precisão |
| Chunk overlap | 40–60 tokens (~10-15% do chunk) | Evita perda de informação no corte entre chunks |
| Embedding model | text-embedding-ada-002 (OpenAI) | Compatível com o campo vector(1536) no Supabase |
| Top K | 5–10 documentos | 5 para consultas simples, 10 para perguntas sobre múltiplos procedimentos |

**Fonte:** AWS Prescriptive Guidance on RAG Best Practices + Anthropic Context Engineering.

> **Nota prática:** O overlap garante que informações no final de um chunk também apareçam no início do próximo. Sem overlap, perguntas sobre detalhes de procedimentos longos podem retornar chunks incompletos — o chunk termina antes da informação relevante começar.

---

## Metadados Obrigatórios por Arquivo (Supabase)

Cada chunk indexado deve ter no campo `metadata`:

```json
{
  "source": "PROC_001_implante-dentario",
  "type": "procedimento",
  "client": "[nome-do-cliente]",
  "version": "1.0",
  "profissional": "dr-luiz"
}
```

| Campo | Valores aceitos | Para que serve |
|---|---|---|
| `source` | nome do arquivo sem .md | Rastrear de onde veio o chunk |
| `type` | procedimento / negocio / regras / sintese | Filtrar por tipo na busca |
| `client` | slug do cliente (ex: aro-odontologia) | Isolamento multi-cliente |
| `version` | 1.0, 1.1... | Controle de versão pós-atualização |
| `profissional` | dr-[nome] / dra-[nome] / ambos | **Crítico:** filtra consultas por profissional |

> **Por que `profissional` é crítico:** Sem esse campo, uma busca por "procedimentos do Dr. X" pode retornar documentos da Dra. Y misturados. Com o campo, a busca vetorial pode filtrar antes de retornar os resultados.

---

## Template: conhecimento-negocio.md

```markdown
# Conhecimento do Negócio: [Nome da Empresa]
**Destino:** RAG (Supabase) | indexar junto com os PROC_XXX

## Sobre a [Empresa]
[Descrição do negócio em 3-5 frases: o que faz, há quanto tempo, para quem, localização]

## Localização e Contato
- **Endereço:** [endereço completo]
- **Telefone:** [telefone]
- **WhatsApp:** [número]
- **E-mail:** [email]
- **Site:** [url]
- **Instagram:** [@perfil] (ou @profissional1 / @profissional2)

## Horário de Funcionamento
- [Dias e horários detalhados]
- [Exceções: sábado, feriados]
- O assistente virtual atende 24/7. Fora do horário comercial, a equipe retorna no próximo dia útil.

## Equipe
**[Nome Profissional 1] ([CRO/CRM XX])**
[Especialidade, posicionamento, procedimentos realizados]

**[Nome Profissional 2] ([CRO/CRM XX])**
[Especialidade, posicionamento, procedimentos realizados]

**Ambos realizam:** [procedimentos compartilhados]

## Diferenciais
[Listar diferenciais concretos como afirmações diretas — não como lista genérica]

## Formas de Pagamento
[Lista de formas aceitas. Incluir o que NÃO é aceito se relevante.]

## O que a [Empresa] NÃO oferece
- [Dado negativo 1]
- [Dado negativo 2]
- [Incluir convênios, outros profissionais, serviços que não fazem]
```

---

## Template: regras-operacionais.md

```markdown
# Regras Operacionais: [Nome da Empresa]
**Destino:** RAG (Supabase)

## Agendamento
[Descrever o processo completo — quem sugere, quem confirma, como funciona]

## Taxa de Avaliação
- **Valor:** R$[X]
- **O que inclui:** [descrever entregáveis]
- **Desconto:** [política de desconto no tratamento]
- **O crédito é pessoal:** [se aplicável]

## Sinal para Reserva de Horário
- **Valor:** R$[X] via Pix (incluso no valor da avaliação)
- **Pix [Profissional 1]:** [chave]
- **Pix [Profissional 2]:** [chave]
- **Após pagamento:** [o que acontece]

## Cancelamento e Remarcação
- **Prazo mínimo:** [X horas/dias]
- **Se cancelar dentro do prazo:** [política]
- **No-show:** [política]

## Formas de Pagamento dos Procedimentos
[Lista — se o agente não pode informar detalhes, deixar claro]

## Situações que Sempre Passam para Humano
1. [Situação 1]
2. [Situação 2]
[...]

## O [Agente] PODE Informar
- [Lista do que pode responder]

## O [Agente] NUNCA PODE Informar
- [Lista de restrições]
```

---

## Template: PROC_XXX_[nome].md

```markdown
# [Nome do Procedimento]
**Destino:** RAG (Supabase) | **Profissional:** [nome] | **Categoria:** [categoria]

**Sinônimos:** [como o cliente chama — lista separada por vírgula — FUNDAMENTAL para busca vetorial]

---

## O que é
[Explicação simples, sem jargão, 2-4 frases. Linguagem de WhatsApp.]

## Para quem é indicado
[Perfis e situações — afirmações diretas]

## Diferenciais na [Empresa]
[O que diferencia este procedimento aqui especificamente]

## Avaliação com [Profissional]
Duração: [X] minutos.
O paciente/cliente recebe: [lista do que está incluído na avaliação]
Valor: R$[X]. [Política de desconto].

## Como Funciona
[Passo a passo simples — máx 5 etapas, linguagem leiga]

## O que está incluído
[Lista do que faz parte do procedimento/pacote]

## O que NÃO está incluído
[O que o paciente pode pensar que está mas não está]

## Duração
- Procedimento: [X min/horas]
- Resultado dura: [X dias/meses/anos — usar "em média" ou "varia conforme os cuidados"]

## Perguntas de Triagem
[Perguntas específicas que o agente deve fazer ANTES de sugerir agendamento]

## Cuidados Antes do Procedimento
[Se aplicável]

## Cuidados Após o Procedimento
[Pós-cuidados específicos]

## Contraindicações
**Absolutas (não agendar sem consulta médica/especialista):**
- [contraindicação]

**Requerem avaliação humana antes:**
- [situação — ex: diabetes descompensada, uso de anticoagulantes]

## Perguntas Frequentes
P: [Pergunta mais comum]
R: [Resposta direta]

P: [Segunda pergunta]
R: [Resposta]

[Repetir até 5-7 perguntas]

## Objeções Comuns
**"[Objeção típica]"**
→ [Como o agente responde — sem prometer resultado, sem desvalorizar]

## Régua de Retorno
- Ciclo de retorno recomendado: [X dias/meses]
- Lembrete disparar em: D+[ciclo-X dias] — para dar tempo de agendar
- Mensagem de retorno: "[texto humanizado, máx 300 chars, sem bullet points]"
- Gatilho de Cialdini: [Escassez real / Compromisso / Prova Social / Reciprocidade]

> **Nota:** A régua de retorno informa o AGENTE sobre o ciclo para que ele possa responder perguntas do paciente. A **execução das automações** (disparo dos lembretes em D+X) é configurada no CRM (HighLevel ou similar) — não é responsabilidade do agente.

## Esteira e Upsell Natural
⏳ [PENDENTE — mapear após catálogo completo]

Quando sugerir: [após Xª visita / quando cliente mencionar Y]
Procedimento seguinte natural: [PROC_XXX]

> **Nota:** O script de como sugerir o upsell (fraseado, abordagem, pergunta aberta) vai no `prompt-comportamento.md`, não aqui. O RAG informa O QUÊ sugerir; o System Prompt define COMO sugerir.

## Notas para o Desenvolvedor (NÃO indexar no Supabase)

> **Atenção:** Tags de CRM, pipeline stages e sequências de automação pós-procedimento NÃO fazem parte do conhecimento do agente. Criar um documento separado (ex: `mapeamento-crm.md`) exclusivamente para o desenvolvedor, fora do RAG.
```

---

## Regras de Qualidade — Checklist por Arquivo

Antes de marcar um PROC como concluído, verificar:

- [ ] Sinônimos preenchidos (como o CLIENTE chama, não como o profissional chama)
- [ ] "O que é" está em linguagem leiga (sem jargão)
- [ ] Contraindicações específicas do procedimento (não genéricas)
- [ ] Perguntas de triagem definidas
- [ ] Pós-cuidados preenchidos (⏳ se pendente de validação)
- [ ] Régua de retorno com timing real (⏳ se pendente)
- [ ] Dados negativos incluídos quando necessário
- [ ] Valor: informar se pode divulgar ou redirecionar para avaliação
