# Roteiro de fala — Apresentação oral (10 minutos)

**III Congresso UniSENAI-SP** · Sessão Oral Remota // Tecnologia da Informação · 04/12/2026, 19h10–19h20
**Slides:** [`Apresentacao_IC_Arquitetura_Orientada_a_Eventos.pptx`](Apresentacao_IC_Arquitetura_Orientada_a_Eventos.pptx)

> **Tempo total de fala: cerca de 9 minutos**, o que deixa 1 minuto de folga. Se atrasar, encurte os slides 6 e 8 (marcados com ✂). O texto entre colchetes é indicação de ação e não deve ser lido.

---

## Slide 1 — Abertura (≈ 30 s)

"Boa noite a todos. Meu nome é Pedro Vitor Ribeiro Silva, sou aluno de Tecnologia em Análise e Desenvolvimento de Sistemas do SENAI Gaspar Ricardo Júnior, em Sorocaba. Vou apresentar meu projeto de Iniciação Científica, *Arquitetura Orientada a Eventos em Nuvem: uma proposta baseada em serviços AWS para aplicações escaláveis*, com orientação do professor Deivison Takatu e coorientação do professor Glauco Todesco.

A ideia central é simples: uma parte do sistema avisa que algo aconteceu, e as outras partes reagem a esse aviso."

## Slide 2 — O problema e a pergunta de pesquisa (≈ 1 min)

"Para entender o problema, pense no jeito tradicional de construir sistemas: o monolito, em que tudo é um bloco só. Isso traz três problemas.

Primeiro: qualquer mudança, mesmo pequena, obriga a publicar o sistema inteiro de novo. Segundo: uma falha em uma parte pode derrubar tudo. Terceiro: quando os acessos aumentam, numa Black Friday por exemplo, é preciso aumentar o sistema inteiro, e isso custa caro.

O que se busca é o contrário: um sistema **escalável**, que cresce só onde precisa; **resiliente**, em que uma falha fica isolada; e **desacoplado**, em que cada parte evolui sem quebrar as outras.

Daí vem a pergunta da pesquisa: [ler o destaque] *como montar, na nuvem, um sistema que aguente muitos acessos, resista a falhas e tenha partes independentes, sem dar muito trabalho de manutenção para a equipe?*"

## Slide 3 — Como funciona um evento (≈ 1 min)

"Antes de mostrar a arquitetura, um exemplo do que é um evento. Imagine uma loja virtual. Quando o cliente faz um pedido, o sistema de pedidos, que é o **produtor**, só publica um aviso: 'pedido criado'. Ele não chama ninguém diretamente.

Esse aviso vai para um **intermediário**, que na AWS são dois serviços: o SNS, que distribui o aviso, e o SQS, que são filas que guardam as mensagens. O intermediário entrega o aviso para quem se inscreveu, os **consumidores**: o estoque dá baixa nos produtos, o e-mail avisa o cliente e a nota fiscal é emitida.

É como um grupo de avisos: quem publica não precisa saber quem vai ler. Se amanhã surgir uma nova necessidade, basta colocar um novo consumidor no grupo, sem mexer no sistema de pedidos."

## Slide 4 — Objetivo e metodologia (≈ 1 min)

"O objetivo da pesquisa foi **propor e descrever uma arquitetura orientada a eventos, usando serviços gerenciados da AWS, que seja escalável e resista a falhas**.

A pesquisa é aplicada, qualitativa e exploratória, e foi feita em quatro etapas. Primeiro, um levantamento bibliográfico, em que comparei seis trabalhos parecidos. Segundo, defini cinco requisitos que a solução precisa atender, que estão aqui embaixo: aguentar picos de acesso, permitir que cada parte evolua de forma independente, ter pouca dependência entre as partes, exigir pouco trabalho de operação, e garantir segurança e registro. Terceiro, projetei a arquitetura, avaliando alternativas e justificando cada escolha. E, por último, fiz uma análise qualitativa, comparando essas decisões com o que a literatura recomenda."

## Slide 5 — A arquitetura em cinco camadas (≈ 1 min 30 s)

"Este é o resultado principal: a arquitetura organizada em cinco camadas.

[apontar a camada 1] Na camada de **apresentação** fica o que o usuário vê: o site é guardado no S3, entregue rapidamente pelo CloudFront, e o WAF funciona como um firewall que bloqueia acessos maliciosos.

[camada 2] Na camada de **entrada**, o API Gateway é a porta de acesso que recebe as requisições, e o Cognito cuida do login dos usuários.

[camada 3] A camada de **mensageria** é o coração da proposta: o SNS publica os eventos e as filas SQS guardam cada mensagem até ela ser processada. A DLQ é uma fila especial para mensagens que deram erro, para que possam ser analisadas e reprocessadas.

[camada 4] No **processamento**, funções Lambda executam as tarefas. Elas só rodam quando chega um evento; não existe servidor ligado esperando.

[camada 5] E na **persistência e observabilidade**, os dados são guardados no DynamoDB, no RDS ou no S3, conforme o tipo, enquanto o CloudWatch e o X-Ray monitoram tudo.

Embaixo de cada camada estão os requisitos que ela atende. E o ponto mais importante: tudo é serviço gerenciado, então a equipe não precisa instalar nem manter servidores."

## Slide 6 — O caminho de uma requisição (≈ 1 min) ✂

"Aqui está o diagrama completo e, à esquerda, o caminho de uma requisição, passo a passo. O usuário acessa a aplicação pelo CloudFront, o Cognito confere quem ele é e o API Gateway recebe o pedido. Se a tarefa for demorada, ela não é feita na hora: vira um evento publicado no SNS. Cada fila SQS recebe só o tipo de evento que lhe interessa (pedidos, notificações ou arquivos), e uma função Lambda processa esse evento e salva o resultado no banco adequado.

Assim, o usuário recebe a resposta rápido e o trabalho pesado acontece em segundo plano."

> *Versão curta:* "Aqui está o diagrama completo: o pedido entra pelo CloudFront e pelo API Gateway, vira um evento no SNS, cada fila recebe o seu tipo de evento e uma Lambda processa e salva no banco."

## Slide 7 — O diferencial da proposta (≈ 1 min)

"Para mostrar o que esta proposta traz de diferente, comparei seis trabalhos brasileiros parecidos, usando seis critérios. Na tabela, verde significa que o trabalho atende, laranja que atende em parte e cinza que não atende.

O diferencial é que **nenhum dos trabalhos analisados junta, ao mesmo tempo**, comunicação por eventos, serviços serverless gerenciados e o tratamento de três problemas práticos: mensagens duplicadas, mensagens fora de ordem e consistência dos dados.

Mas quero ser transparente: existe uma lacuna comum. Nenhum desses trabalhos, inclusive o meu, fez medições de desempenho. Isso fica como trabalho futuro."

## Slide 8 — Benefícios esperados e desafios (≈ 1 min 15 s) ✂

"Com base na literatura, os benefícios esperados são quatro: o sistema **cresce sozinho**, porque Lambda, DynamoDB e as filas acompanham a demanda; as **falhas ficam isoladas**, porque a mensagem fica guardada na fila e é tentada de novo; a **segurança é feita em camadas**, com WAF, Cognito, IAM e criptografia; e o **custo acompanha o uso**, já que se paga por execução.

Mas toda escolha tem desafios, e a proposta já prevê como tratar cada um. A mesma mensagem pode chegar duas vezes: por isso, cada evento tem um ID único e o consumidor ignora repetições. Eventos podem chegar fora de ordem: usamos filas FIFO ou número de versão. Dois bancos podem ficar desalinhados: usamos os padrões outbox e saga, com conferência periódica. E existe a dependência da AWS, que fica como estudo futuro.

Reforço: esses ganhos são **esperados** com base na literatura; ainda não foram medidos."

> *Versão curta:* "Os benefícios esperados são crescer sozinho, isolar falhas, segurança em camadas e custo por uso. Os desafios, como mensagens duplicadas, fora de ordem e bancos desalinhados, têm solução prevista na tabela. E esses ganhos ainda não foram medidos."

## Slide 9 — Conclusões e próximos passos (≈ 1 min)

"Concluindo. O objetivo foi atendido no **plano conceitual**: a arquitetura foi proposta e documentada. A principal **limitação** é que os ganhos ainda não foram medidos na prática. E a **contribuição** é uma referência aberta e rastreável, que pode ser útil para equipes pequenas e para o ensino.

Os próximos passos são: construir um protótipo funcional; medir custo, tempo de resposta e vazão, comparando com um sistema monolítico; testar outros provedores de nuvem; e aplicar práticas de FinOps para otimizar os custos."

## Slide 10 — Encerramento (≈ 20 s)

"Agradeço ao SENAI Gaspar Ricardo Júnior e aos professores Deivison e Glauco pela orientação. As referências completas estão no resumo expandido e no repositório do projeto, cujo endereço está na tela. Muito obrigado pela atenção. Fico à disposição para perguntas."

---

## Perguntas prováveis e respostas curtas

**Por que AWS e não outra nuvem?**
"É o provedor com a maior oferta de serviços gerenciados para eventos e serverless, e com bastante documentação. Mas a ideia vale para outras nuvens: Azure e Google têm serviços equivalentes, e testar isso está nos próximos passos."

**Vocês chegaram a implementar?**
"Ainda não. A pesquisa está no plano conceitual: a arquitetura foi proposta e documentada. O próximo passo é um protótipo para medir desempenho e custo."

**Qual a diferença entre SNS e SQS?**
"O SNS distribui um aviso para vários inscritos ao mesmo tempo, no modelo publica e assina. O SQS é uma fila que guarda a mensagem até alguém processar. Juntos, o SNS espalha o evento e cada fila SQS guarda a sua cópia para o seu consumidor."

**Quando *não* vale a pena usar arquitetura orientada a eventos?**
"Em sistemas pequenos e simples, ou que precisam de resposta imediata e consistência forte em tudo. Eventos trazem mais complexidade, consistência eventual e necessidade de monitoramento. Nesses casos, um monolito bem feito pode ser a melhor escolha."

**E o custo?**
"Como se paga por uso, com pouco acesso tende a ser barato. Com volume muito alto e constante, pode ficar mais caro que servidores próprios. Por isso FinOps está nos próximos passos."

**E a dependência da AWS (vendor lock-in)?**
"É uma limitação real. Dá para reduzir separando a regra de negócio dos serviços da AWS e usando padrões abertos. Avaliar outras nuvens é trabalho futuro."

---

### Checklist antes de entrar (19h00)

- [ ] Testar microfone, câmera e o compartilhamento de tela na plataforma
- [ ] Abrir o `.pptx` (ou o PDF) e deixar no slide 1
- [ ] Água por perto; cronômetro visível
- [ ] Meta: começar o slide 5 por volta de 3 min 30 s e o slide 9 por volta de 8 min
