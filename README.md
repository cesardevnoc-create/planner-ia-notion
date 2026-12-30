# Planner de Metas com IA (Notion)

Assistente de planejamento que transforma qualquer objetivo em um plano de ação, adapta o plano à rotina, antecipa obstáculos e acompanha o progresso semana a semana. É formado por duas partes:

1. **Planner no Notion**: cinco bases de dados ligadas entre si.
2. **Cinco habilidades de IA**: instruções reutilizáveis que ensinam a IA cada etapa do método, para não repetir os prompts a cada conversa.

> Estudo de caso (fictício): lançar a loja online **Oficina Camada**, com camisetas, acessórios e peças impressas em 3D, e chegar a **30 vendas em 90 dias**, usando Instagram para divulgação e Mercado Livre para vender. Todos os dados deste projeto são inventados.

---

## 1. O problema e o diferencial

**Problema:** a maioria dos objetivos fica parada porque a pessoa não sabe por onde começar, o plano não cabe na rotina e ninguém revisa o que travou. Pedir ajuda a uma IA genérica piora isso: cada conversa recomeça do zero, e as respostas variam.

**Diferencial:**

- **Método fixo em cinco etapas**, aplicado sempre na mesma ordem e com o mesmo formato de resposta.
- **Serve para qualquer objetivo** (estudo, carreira ou negócio): as habilidades não citam o objetivo de exemplo.
- **Pergunta antes de planejar:** a IA só monta o plano depois de conhecer prazo, meta, tempo disponível e restrições.
- **O plano fica registrado:** cada etapa grava em uma base do Planner, e a revisão semanal compara o que foi planejado com o que aconteceu.

---

## 2. Recursos utilizados e por quê

| Recurso | Para que usei | Por que escolhi |
|---|---|---|
| Bases de dados do Notion | Objetivos, plano, rotina, obstáculos e acompanhamento | Permitem propriedades tipadas (datas, selects, números) e visões filtradas |
| Relações entre bases | Ligar tudo ao objetivo | Um objetivo reúne seu plano, sua rotina, seus riscos e seu histórico |
| Fórmula | Calcular o percentual da meta | Mostra o avanço sem cálculo manual |
| Habilidades do Notion (Notion Agent) | Guardar o método de cada etapa | Ficam salvas como páginas, são chamadas com `/nome` e evitam repetir prompts |
| Descrição da habilidade | Dizer quando usar cada uma | Ajuda a IA a escolher a habilidade certa para o pedido |
| Chat do Notion Agent | Testar cada habilidade com `/nome` | Tudo roda dentro do Notion, sem copiar e colar entre ferramentas |

---

## 3. Instruções aplicadas

Princípios que todas as habilidades seguem:

1. **Genéricas:** nenhuma instrução cita um produto, um prazo ou um nome específico.
2. **Perguntar antes de agir:** se faltar dado, a IA faz até cinco perguntas e espera.
3. **Não inventar dados:** o que não foi informado fica marcado como "a confirmar".
4. **Passos pequenos:** tarefas de até 2 horas, com prazo e prioridade.
5. **Formato fixo de resposta:** o resultado sai sempre em tabela, pronto para registrar nas bases do Planner.
6. **Pedir confirmação antes de registrar:** a IA mostra o que vai gravar e aguarda o aval.
7. **Tom direto e sem culpa**, especialmente na revisão.

---

## 4. Estrutura do Planner

A base **Objetivos** é o centro. Todas as outras têm uma propriedade **Objetivo** do tipo Relação.

```
Objetivos ──┬── Plano de ação
            ├── Rotina
            ├── Obstáculos
            └── Acompanhamento
```

| Base | Propriedades |
|---|---|
| **Objetivos** | Nome (título), Motivo (texto), Prazo (data), Meta (número), Vendas atuais (número), Status (Planejando, Em andamento, Concluído), % da meta (fórmula) |
| **Plano de ação** | Tarefa (título), Objetivo (relação), Etapa (Produto, Loja, Divulgação, Vendas), Prazo (data), Prioridade (Alta, Média, Baixa), Status (A fazer, Fazendo, Feito) |
| **Rotina** | Atividade (título), Objetivo (relação), Dia da semana (multisseleção), Horário (texto), Duração em minutos (número), Canal (Instagram, Mercado Livre, Produção) |
| **Obstáculos** | Risco (título), Objetivo (relação), Probabilidade (Baixa, Média, Alta), Impacto (Baixo, Médio, Alto), Sinal de alerta (texto), Alternativa (texto), Status (Monitorando, Ocorreu, Resolvido) |
| **Acompanhamento** | Semana (título), Objetivo (relação), Data (data), Vendas na semana (número), O que avançou (texto), O que travou (texto), Ajuste para a próxima (texto) |

**Fórmula de % da meta:** `prop("Vendas atuais") / prop("Meta")`, formatada como porcentagem.

![Painel do Planner com as visões de cada base](images/01-planner-painel.png)

![Base Acompanhamento do Planner](images/01b-planner-painel.png)

![Estrutura das bases e relações](images/02-estrutura-bases.png)

---

## 5. As cinco habilidades

Cada habilidade tem um **nome** (usado no `/` do chat), uma **descrição** (quando usar) e **instruções** (como responder).

### Habilidade 1: `esclarecer-objetivo`

**Descrição:** Use quando a pessoa apresentar um objetivo vago ou pedir ajuda para começar um plano. Faz perguntas para esclarecer o objetivo e o registra na base Objetivos do Planner de Metas.

**O que faz:** transforma uma ideia solta em um objetivo específico, mensurável e com prazo.

**Instruções:**

```text
REGRA PRINCIPAL: nesta etapa, apenas pergunte. NÃO crie, edite nem registre nenhuma página ou base antes de o usuário responder "confirmo". Só depois da confirmação, grave na base "Objetivos" do Planner de Metas.

1. Identifique no pedido o que a pessoa já disse: o que quer, por quê, até quando, como saber que deu certo, tempo e dinheiro disponíveis.
2. Se faltar informação, faça no máximo 5 perguntas numeradas, de uma só vez, cobrindo: meta, prazo, orçamento, tempo disponível e público. Não proponha plano antes das respostas.
3. Com as respostas, reescreva o objetivo em uma frase específica, mensurável e com prazo.
4. Monte o registro para a base Objetivos: Nome, Motivo, Prazo, Meta, Status = Planejando.
5. Mostre o registro em uma tabela e peça confirmação antes de gravar.

Regras: não invente dados (use "a confirmar"); se a meta estiver vaga, ofereça 2 opções de meta; evite jargão.
```

![Habilidade esclarecer-objetivo respondendo](images/03-skill-esclarecer-objetivo.png)

### Habilidade 2: `plano-de-acao`

**Descrição:** Use quando o objetivo já estiver registrado e a pessoa pedir um plano ou os próximos passos. Divide o objetivo em etapas e tarefas pequenas, com prazo e prioridade.

**O que faz:** gera o plano de ação a partir do objetivo registrado.

**Instruções:**

```text
1. Leia o objetivo registrado (nome, meta, prazo, restrições). Se não houver, use a habilidade esclarecer-objetivo primeiro.
2. Divida o caminho em 3 a 5 etapas, em ordem lógica.
3. Quebre cada etapa em tarefas de até 2 horas. No máximo 15 tarefas no total.
4. Para cada tarefa, indique Etapa, Prazo (dentro do prazo do objetivo) e Prioridade.
5. Destaque a primeira tarefa a ser feita hoje.
6. Apresente em tabela com as colunas da base Plano de ação e peça confirmação antes de gravar.
Regras: tarefas começam com verbo; não crie tarefas que dependam de dados que a pessoa não informou.
```

![Habilidade plano-de-acao respondendo](images/04-skill-plano-de-acao.png)

### Habilidade 3: `adaptar-rotina`

**Descrição:** Use quando o plano de ação já existir e a pessoa precisar encaixá-lo no tempo real que tem. Distribui as tarefas em blocos semanais.

**O que faz:** cria uma semana-tipo que cabe na disponibilidade da pessoa.

**Instruções:**

```text
1. Pergunte a disponibilidade: dias da semana, horários e minutos por dia, além de compromissos fixos. Faça no máximo 4 perguntas.
2. Some o tempo semanal disponível e compare com o tempo das tarefas do plano.
3. Distribua as tarefas em blocos, deixando cerca de 20% de folga para imprevistos.
4. Monte a semana-tipo em tabela: Dia, Horário, Atividade, Duração, Canal.
5. Se o plano não couber, avise e proponha duas saídas: reduzir o escopo ou ampliar o prazo.
6. Peça confirmação antes de gravar na base Rotina.
Regras: não ocupe 100% do tempo; respeite os horários que a pessoa disse estar indisponível.
```

![Habilidade adaptar-rotina respondendo](images/05-skill-adaptar-rotina.png)

### Habilidade 4: `antecipar-obstaculos`

**Descrição:** Use quando a pessoa quiser saber o que pode dar errado ou preparar alternativas. Lista os riscos mais prováveis e define um plano B para cada um.

**O que faz:** transforma medos vagos em riscos com sinal de alerta e alternativa.

**Instruções:**

```text
1. Com base no objetivo, no plano e na rotina, liste até 5 riscos prováveis.
2. Para cada risco, informe: Probabilidade (baixa, média, alta), Impacto (baixo, médio, alto), Sinal de alerta e Alternativa (plano B).
3. Destaque os 3 riscos mais importantes (probabilidade e impacto altos).
4. Apresente em tabela com as colunas da base Obstáculos e peça confirmação antes de gravar.
Regras: os riscos devem ser específicos para este objetivo, não genéricos; cada alternativa deve ser uma ação possível com os recursos informados.
```

![Habilidade antecipar-obstaculos respondendo](images/06-skill-antecipar-obstaculos.png)

### Habilidade 5: `revisar-progresso`

**Descrição:** Use no fim de cada semana, ou quando a pessoa perguntar como está indo. Compara o planejado com o realizado e propõe ajustes.

**O que faz:** faz a revisão semanal e prepara a semana seguinte.

**Instruções:**

```text
1. Leia as bases Plano de ação e Acompanhamento. Se faltarem dados da semana, pergunte: o que foi feito, o resultado da semana (ex.: vendas) e o que travou.
2. Calcule: tarefas feitas em relação ao total, e resultado atual em relação à meta proporcional ao tempo que passou.
3. Resuma em três blocos: o que avançou, o que travou e a causa provável.
4. Sugira no máximo 3 ajustes para a próxima semana, em ordem de prioridade.
5. Registre uma linha na base Acompanhamento (Semana, Resultado, O que avançou, O que travou, Ajuste) após confirmação.
Regras: tom direto e sem culpa; baseie-se nos números registrados; se o ritmo estiver abaixo da meta, diga isso com clareza e proponha ajuste de plano ou de prazo.
```

![Habilidade revisar-progresso respondendo](images/07-skill-revisar-progresso.png)

---

## 6. Demonstração prática

Objetivo (fictício): **Oficina Camada**. Os dados abaixo foram inventados. As respostas foram geradas pelo Notion AI com as habilidades acima e transcritas dos prints. Em todas, a IA pediu confirmação antes de gravar nas bases.

### Passo 1: `/esclarecer-objetivo`

**Pedido:**

```text
Quero abrir uma loja online com camisetas, acessórios e peças impressas em 3D. Vou vender pelo Instagram e pelo Mercado Livre. Quero fazer minhas primeiras vendas em 3 meses.
```

**Resposta da IA:**

> Você quer fazer as primeiras vendas em até 3 meses, pelo Instagram e pelo Mercado Livre. Para esclarecer o objetivo:
>
> 1. Quantas vendas você gostaria de alcançar nesse prazo? Por exemplo, 5 ou 10 vendas?
> 2. Por que abrir essa loja é importante para você?
> 3. Qual orçamento você tem disponível para começar?
> 4. Quanto tempo por semana poderá dedicar à loja?
> 5. Para qual público você quer vender?

A habilidade fez perguntas em vez de montar o plano e não gravou nada antes da resposta.

### Passo 2: `/plano-de-acao`

**Pedido:**

```text
Objetivo confirmado: chegar a 30 vendas em 90 dias com a Oficina Camada. Monte o plano de ação.
```

**Resposta da IA:** a meta registrada é de 30 vendas até 30 de março de 2027. A IA propôs 4 etapas e 13 tarefas de até 2 horas, cada uma com prazo, prioridade e status:

| Tarefa | Etapa | Prazo proposto | Prioridade | Status proposto |
|---|---|---|---|---|
| Definir 3 produtos iniciais (até 2 h) | Produto | Hoje | Alta | Fazendo |
| Escrever uma descrição curta para cada produto (1 h) | Produto | Próxima quarta-feira | Alta | A fazer |
| Fotografar os 3 produtos (1 h) | Divulgação | Próximo sábado | Alta | A fazer |
| Editar as fotos selecionadas (1 h) | Divulgação | 11/01/2027 | Alta | A fazer |
| Criar o anúncio do primeiro produto no Mercado Livre (2 h) | Loja | 13/01/2027 | Alta | A fazer |
| Criar os anúncios dos outros 2 produtos (2 h) | Loja | 16/01/2027 | Alta | A fazer |
| Revisar as informações e fotos dos anúncios (1 h) | Loja | 18/01/2027 | Alta | A fazer |
| Preparar e publicar 3 posts iniciais no Instagram (2 h) | Divulgação | 27/01/2027 | Média | A fazer |
| Registrar as vendas realizadas e comparar com a meta (30 min) | Vendas | 05/02/2027 | Alta | A fazer |
| Revisar anúncios e posts a partir dos resultados (1 h) | Vendas | 06/02/2027 | Média | A fazer |
| Atualizar o registro de vendas e identificar o que falta para 30 (30 min) | Vendas | 05/03/2027 | Alta | A fazer |
| Revisar os anúncios dos produtos com base no retorno recebido (1 h) | Vendas | 06/03/2027 | Média | A fazer |
| Conferir o total de vendas e registrar o resultado (30 min) | Vendas | 30/03/2027 | Alta | A fazer |

> **Comece hoje:** avance na definição dos três produtos iniciais.
>
> Você confirma este plano para eu registrá-lo na base Plano de ação, ajustando as tarefas existentes para evitar duplicações?

### Passo 3: `/adaptar-rotina`

**Pedido:**

```text
Tenho 1 hora por dia de segunda a sexta e 3 horas no sábado. Adapte o plano à minha rotina.
```

A IA perguntou os horários, os compromissos fixos e as durações. **Resposta do usuário:**

```text
Segunda a sexta, das 19h às 20h. Sábado, das 9h às 12h. Não tenho compromissos fixos nesses horários. Use as durações que você sugerir.
```

**Resposta da IA:**

> Você tem 8 horas por semana. Proponho usar 6h25 e deixar 1h35 de folga, cerca de 20%.

| Dia | Horário | Atividade | Duração | Canal |
|---|---|---|---|---|
| Segunda | 19h–19h50 | Definir os 3 produtos iniciais | 50 min | Produção |
| Terça | 19h–19h50 | Concluir a definição dos produtos | 50 min | Produção |
| Quarta | 19h–19h50 | Fotografar os produtos | 50 min | Produção |
| Quinta | 19h–19h50 | Preparar os anúncios | 50 min | Mercado Livre |
| Sexta | 19h–19h50 | Preparar e programar 3 posts | 50 min | Instagram |
| Sábado | 9h–10h | Editar as fotos | 60 min | Produção |
| Sábado | 10h–10h45 | Finalizar os anúncios com as fotos | 45 min | Mercado Livre |
| Sábado | 10h45–11h15 | Produzir ou embalar pedidos, se houver | 30 min | Produção |

> Essas durações são estimativas. A proposta prioriza a definição dos produtos e os anúncios, que têm os primeiros prazos. A rotina atual tinha blocos às 20h e de 90 minutos às 19h, fora da disponibilidade informada.
>
> Você confirma que devo ajustar a base Rotina para refletir essa proposta? Não fiz alterações ainda.

### Passo 4: `/antecipar-obstaculos`

**Pedido:**

```text
Quais obstáculos podem atrapalhar esse plano e o que eu faço se acontecerem?
```

**Resposta da IA:**

> O risco que merece atenção imediata é atrair poucas visitas aos anúncios: ele já está registrado com probabilidade e impacto altos. Também identifiquei um conflito de tempo: a rotina prevê 90 minutos de produção na segunda e na quarta, mas você informou ter uma hora nesses dias.

| Risco | Probabilidade | Impacto | Sinal de alerta | Alternativa / plano B |
|---|---|---|---|---|
| Poucas visitas aos anúncios | Alta | Alto | Menos de 20 visitas por semana | Revisar título e foto do anúncio e divulgar os produtos nos posts já previstos |
| Produto que não vende | Média | Alto | Nenhuma venda do produto em três semanas | Testar outra foto ou título; se não houver melhora, testar outro produto |
| Atraso na impressão 3D | Média | Médio | Pedidos aguardando mais de três dias | Reorganizar os blocos de produção e avisar o comprador sobre o prazo antes de aceitá-lo |
| Rotina de produção não cabe nos dias úteis | Alta | Médio | Os blocos de 90 minutos são interrompidos ao completar uma hora | Reduzir cada bloco para uma hora e transferir parte da produção para o sábado |
| Edição das fotos atrasa os anúncios | Média | Alto | Fotos prontas continuam sem edição ou o anúncio não é concluído | Usar uma hora do sábado para editar as fotos já tiradas e publicar primeiro o anúncio de um produto |

> As classificações dos dois riscos novos são estimativas para você revisar, não previsões certas. Você confirma que eu atualize os três riscos existentes e registre os dois novos na base Obstáculos?

### Passo 5: `/revisar-progresso`

**Pedido:**

```text
Semana 1: terminei as fotos de 2 produtos e criei 1 anúncio no Mercado Livre. Vendas: 0. Travei na edição das fotos. Faça a revisão.
```

**Resposta da IA:**

> **Revisão da Semana 1**
>
> **Avançou:** você concluiu as fotos de 2 produtos e criou 1 anúncio no Mercado Livre. Foram 0 vendas, de uma meta total de 30.
>
> **Travou:** a edição das fotos. Ela parece ser o principal gargalo para preparar mais anúncios, mas ainda não sabemos o que especificamente dificultou a edição.
>
> **Ritmo:** no Plano de ação, 0 de 4 tarefas estão marcadas como concluídas. Se a Semana 1 representar sete dias completos desse prazo, um ritmo uniforme seria de aproximadamente 2,3 vendas até aqui; com zero, você estaria abaixo dessa referência. A data de início precisa ser confirmada para calcular o ritmo efetivamente decorrido.
>
> **Ajustes para a próxima semana:**
> 1. Reservar 1 hora para editar as fotos, como já anotado no acompanhamento.
> 2. Usar uma edição simples e repetitiva; depois, preparar o próximo anúncio com as fotos prontas.
> 3. Verificar as visitas ao anúncio existente para orientar o próximo ajuste.
>
> A Semana 1 já está registrada com seus resultados, então não criei uma linha duplicada. Quer que eu atualize o ajuste dessa linha com as três prioridades acima?

---

## 7. Como reproduzir

1. Crie as cinco bases de dados e as relações descritas na seção 4.
2. Crie as cinco habilidades (seção 5), copiando as instruções e preenchendo a descrição de cada uma.
3. No chat do Notion Agent, chame cada habilidade com `/nome-da-habilidade` e use o seu próprio objetivo.

---

## Aviso

Todos os dados deste projeto (loja, produtos, metas e resultados) são fictícios. Nenhum print contém informação pessoal ou confidencial.
