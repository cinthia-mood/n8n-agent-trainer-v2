# Régua de Relacionamento — Framework Completo

## Lógica de Prioridade

A régua funciona em camadas. A camada mais específica tem prioridade:

```
1. Lembrete de retorno específico do procedimento (ciclo do PROC)
   └→ Se não reagendou em 7 dias → segunda tentativa
      └→ Se não reagendou em 30 dias → reengajamento
         └→ D+60 / D+90 / D+120 → reativação genérica (só se os anteriores não converteram)
```

**Regra crítica:** Os follow-ups padrão (D+60, D+90, D+120) NÃO substituem o ciclo do procedimento — complementam. Nunca sobrepor mensagens no mesmo dia para o mesmo cliente.

---

## Pré-Atendimento (para todos os procedimentos)

| Timing | Mensagem | Gatilho |
|--------|----------|---------|
| D-2 | Confirmação com detalhes do agendamento | Agendamento confirmado no CRM |
| D-1 | Lembrete com política de cancelamento | Automático |
| 2h antes | Aviso de horário próximo | Automático |

**Script D-2:**
"Olá, [Nome]! Passando pra confirmar sua [procedimento] amanhã, [data], às [hora]. Qualquer dúvida, é só chamar. 😊"

**Script D-1:**
"Olá! Só lembrando do seu agendamento amanhã às [hora]. Se precisar cancelar ou remarcar, avise com pelo menos [X horas] de antecedência, tá?"

---

## Pós-Atendimento Imediato (para todos os procedimentos)

| Timing | Mensagem | Objetivo |
|--------|----------|---------|
| 2h após | Cuidados pós-procedimento | Retenção + educação |
| D+1 | NPS / satisfação | Feedback + identificar problemas cedo |

**Script 2h após:**
Conteúdo específico do campo "Cuidados Após" do PROC correspondente. Máx 200 chars. Sem bullet points.

**Script D+1 (NPS):**
"Oi, [Nome]! Como você se sentiu depois do [procedimento]? Alguma dúvida sobre os cuidados? 😊"

Se resposta negativa → tag `nps-negativo` + escalar para humano imediatamente.

---

## Lembretes de Retorno por Procedimento

O timing vem do campo "Ciclo de retorno" do PROC correspondente.

**Lógica de disparo:** D + (ciclo em dias - X dias de antecedência)

Exemplo: Ciclo de 6 meses (180 dias) → disparar em D+172 (8 dias antes)

**Template de mensagem de retorno:**
"[Nome], faz [X] que você fez [procedimento] aqui com a gente. Já está na hora de agendar a manutenção — [benefício concreto de manter em dia]. Quer verificar a agenda?"

**Gatilho de Cialdini recomendado por tipo de procedimento:**
- Profilaxia / Limpeza → Compromisso ("já está na hora de manter o que você alcançou")
- Botox / Preenchimento → Escassez real ("a agenda da [profissional] para [mês] está fechando")
- Aparelho ortodôntico → Consistência ("manter a contenção garante o resultado do seu tratamento")
- Bioestimulador → Prova social ("a maioria das pacientes faz manutenção a cada [X]")

---

## Segunda Tentativa (7 dias após lembrete sem resposta)

"[Nome], tentei falar com você semana passada sobre seu retorno de [procedimento]. Ficou alguma dúvida? A agenda de [mês próximo] já está abrindo — posso verificar um horário pra você?"

Tag CRM: `retorno-pendente`

---

## Reengajamento (D+[ciclo+30] sem reagendamento)

"[Nome], quanto tempo! Faz um tempinho desde seu [procedimento]. Como você está? Se quiser conversar sobre a manutenção, é só chamar — sem compromisso. 😊"

Gatilho: Reciprocidade (tom leve, sem pressão)

---

## Reativação Genérica (cliente sem nenhum agendamento)

Só entra se o cliente não reagiu a nenhum dos fluxos anteriores.

**D+60:**
"Oi, [Nome]! Passando pra saber se você ficou com alguma dúvida depois da nossa conversa. Alguma novidade por aqui que pode te interessar — quer que eu te conte?"

**D+90:**
"[Nome], que tal uma [procedimento de entrada / limpeza / avaliação] para começar o [mês]? É uma boa forma de a gente ver como você está e planejar os próximos passos."

**D+120:**
"[Nome], última vez que passo por aqui. Se quiser conversar sobre cuidados, estamos por aqui. 😊"

Após D+120 sem resposta → tag `cliente-inativo`, parar automações por 90 dias.

---

## Aniversário

Disparo: dia do aniversário, às 9h.

"Feliz aniversário, [Nome]! 🎉 Para celebrar, [benefício real e concreto — ex: 'a primeira sessão de [procedimento de entrada] este mês com condição especial']. É uma forma nossa de comemorar junto com você."

**Regra:** nunca aniversário simbólico sem benefício concreto. "Feliz aniversário, estamos à disposição" não converte.

---

## Upsell Natural Após Procedimentos Âncora

Disparar apenas quando:
1. O cliente completou o procedimento âncora
2. Passou o tempo adequado (campo "quando sugerir" do PROC)
3. O NPS foi positivo

**Template:**
"[Nome], muitas [pacientes/clientes] que fizeram [procedimento âncora] também perguntam sobre [próximo procedimento]. Faz sentido pensar nisso pra você. Quer que eu te explique como funciona?"

Gatilho: Prova Social + pergunta aberta (não lista, não empurra)

---

## Configuração no HighLevel

### Tags de Controle da Régua

| Tag | Quando aplicar | O que faz |
|-----|----------------|-----------|
| `retorno-pendente` | Lembrete de retorno disparado | Aguardando resposta |
| `retorno-confirmado` | Cliente agendou após lembrete | Remove do fluxo de reengajamento |
| `cliente-inativo` | D+120 sem resposta | Pausa automações por 90 dias |
| `nps-positivo` | NPS D+1 positivo | Habilita upsell |
| `nps-negativo` | NPS D+1 negativo | Escala para humano imediatamente |

### Verificação de Sobreposição

Antes de disparar qualquer mensagem, verificar:
- O cliente tem outro agendamento nos próximos 3 dias? → Não disparar
- O cliente respondeu nas últimas 24h? → Aguardar 48h
- O cliente está com tag `nps-negativo`? → Escalar para humano, não disparar automático
