# Onboarding automatizado de clientes (CRM + mensageria)

Padrão de integração em **n8n** que automatiza a entrada de um novo cliente: quando o negócio
chega em determinada etapa do CRM, o fluxo cria um grupo de mensagens, convida os contatos,
grava as referências de volta no CRM, confirma quem entrou e dispara a cadência de
boas-vindas. Se alguém não entrar, escala para um responsável humano.

**24 nós · 20 conexões**

Este repositório é um **padrão genérico e reutilizável**. Não está acoplado a nenhum CRM ou
provedor de mensageria específico: as URLs base são parâmetros no nó `Config`.

---

## Fluxo

```
Webhook do CRM
  └─ Config (parâmetros: URLs, etapa-gatilho, tentativas, intervalo)
      └─ É a etapa de onboarding?  ──não──> Ignorado
          └─sim─> Buscar negócio no CRM
              └─ Já tem grupo?  ──sim──> Encerra
                  └─não─> Montar dados do grupo
                      └─ Criar grupo
                          └─ Gravar ID do grupo no CRM
                              └─ Obter link de convite
                                  └─ Gravar link no CRM
                                      └─ Enviar convite no privado
                                          └─ Aguardar entrada ◄──────────┐
                                              └─ Consultar participantes │
                                                  └─ Checar quem entrou  │
                                                      └─ Todos entraram? │
                                             ┌─────────┴──────────┐      │
                                            sim                  não     │
                                             │                    │      │
                                    Cadência de boas-vindas   Excedeu?   │
                                             │              ┌────┴────┐  │
                                    Loop mensagens         sim       não─┘
                                             │              │
                                    Enviar → Aguardar   Avisar responsável
```

---

## Decisões técnicas

**Guard clause no gatilho**
O webhook do CRM dispara em qualquer mudança de etapa. O primeiro `IF` verifica se é a etapa
configurada e encerra silenciosamente caso contrário, em vez de processar tudo e filtrar
depois.

**Idempotência antes de criar**
O nó `Já tem grupo?` consulta o registro no CRM antes de criar qualquer coisa. Se o webhook
disparar duas vezes, o segundo disparo encerra sem criar grupo duplicado. Essa checagem é o
que separa uma automação que aguenta produção de uma que gera bagunça.

**Write-back na origem**
O ID e o link do grupo são gravados de volta no registro do CRM assim que existem. O CRM
continua sendo a fonte da verdade, e a automação não cria um estado paralelo que ninguém
consegue auditar.

**Polling com condição de saída**
Depois do convite, o fluxo espera, consulta os participantes e compara com quem foi
convidado. Se faltar alguém, volta a esperar — até o limite de tentativas do `Config`. Sem
essa condição de desistência o fluxo ficaria preso para sempre em cliente que nunca entra.

**Escalonamento para humano**
Estourado o limite, um responsável é avisado com a lista de quem não entrou. A automação sabe
a hora de parar e chamar uma pessoa, em vez de falhar em silêncio.

**Cadência serializada**
As mensagens de boas-vindas são enviadas uma por vez (`splitInBatches`) com espera entre elas,
em vez de disparar tudo de uma vez no grupo recém-criado.

---

## Stack

`n8n` · `Webhooks` · `API REST` · `JSON` · `JavaScript (Code nodes)` · `Integração com CRM`
· `API de mensageria`

---

## Como usar

1. Importe `onboarding-automatizado.json` no seu n8n (**Workflows → Import from File**)
2. No nó **Config**, ajuste:
   - `crmBaseUrl` — endpoint do seu CRM
   - `msgApiBaseUrl` — endpoint da sua API de mensageria
   - `etapaGatilho` — a etapa do funil que dispara o fluxo
   - `maxTentativas` e `intervaloMin` — política de espera
3. Configure a credencial `httpHeaderAuth` nos nós HTTP
4. Ajuste a lista de mensagens no nó **Cadência de boas-vindas**
5. Adapte os campos do CRM em **Montar dados do grupo** (`nomeCliente`, `contatos`,
   `responsavelTelefone`) para o schema do seu sistema

---

## Observação

Fluxo escrito do zero como referência de arquitetura. Não contém credenciais, endpoints reais,
dados de clientes nem processo de nenhuma empresa específica. As URLs, os campos e as mensagens
são exemplos.
