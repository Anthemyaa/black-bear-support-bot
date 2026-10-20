# Dossiê de recuperação do projeto do bot de suporte Black Bear

**Conteúdo verificado em 13 de outubro de 2026. Cópia organizada em 15 de outubro de 2026.**  
**Finalidade:** preservar o contexto recuperado, distinguir decisões de propostas e indicar o que ainda impede a entrada em operação. Este dossiê não publica conteúdo no Discord ou no GitHub e não altera o código do bot.

## Resumo executivo

O projeto é um bot de suporte para tickets do Discord do Black Bear. A ideia central é automatizar apenas dúvidas recorrentes cobertas por conteúdo oficial aprovado. O sistema deve preservar a identificação obrigatória preenchida pelo jogador, consultar a base antes de acionar a IA, retirar identificadores desnecessários do texto enviado ao Gemini e chamar a equipe quando faltar fonte, houver risco ou o jogador pedir atendimento humano.

Há uma implementação local em Python, com bot Discord, Gemini, SQLite e painel web privado. O README atual descreve esses componentes e há um banco SQLite no projeto. A leitura somente de contagens confirmou que esse banco está vazio: zero artigos de conhecimento, zero sessões, zero encaminhamentos, zero perguntas não resolvidas, zero configurações e zero registros de auditoria. Portanto, “código presente” não significa “base operacional pronta” nem “bot instalado e atendendo no servidor”.

O maior ponto de arquitetura ainda em aberto é a hospedagem. A preferência mais recente documentada é não depender do computador pessoal e não cadastrar cartão. Porém, a resposta automática que lê mensagens de tickets depende de uma conexão persistente ao Gateway do Discord. A conversa exportada não fecha uma opção gratuita, sem cartão e confiável para operação contínua. Mudar para um comando como `/duvida` poderia permitir execução sob demanda, mas mudaria o comportamento solicitado e não deve ser assumido como equivalente.

## Fontes recuperadas e grau de verificação

1. **Exportação da conversa migrada do Work** — [Texto colado.txt](fontes/historico-bot-work.txt). Arquivo com 414.368 bytes e 7.487 linhas. Foi lido em partes relevantes para recuperar a sequência de decisões, mudanças e estado reportado do código. A exportação contém mensagens e resumos de ferramentas, não um registro independente de execução em produção.
2. **Arquitetura inicial em Word** — [arquitetura-bot-suporte-ia-black-bear.docx](originais/arquitetura-inicial.docx). Arquivo existente, datado de 19 de setembro de 2026. Seu conteúdo foi extraído. Ele registra a proposta inicial de Supabase, antes das decisões posteriores sobre Neon e SQLite.
3. **Especificação funcional detalhada do dashboard** — [Texto colado.txt da arquitetura funcional](fontes/especificacao-dashboard.txt). 1.125 linhas. Foi consultada nas seções sobre tickets, conhecimento, escalonamento, auditoria e prioridades. É uma especificação de referência, não prova de aprovação de cada tela ou de implementação.
4. **Projeto local atual** — [pasta do bot](https://github.com/Anthemyaa/black-bear-brain/tree/7208474eed86f8c5921d1c1e8cfc0dd38b8fde70/arquivo/bot/codigo). Foram conferidos a listagem de arquivos, o README e as contagens do banco em modo somente leitura. O código não foi testado novamente nesta recuperação e a implantação real não foi verificada.
5. **Documentação existente para Alan** — [documentacao-black-bear-bot-para-alan.docx](originais/documentacao-alan.docx). O arquivo existe na pasta do projeto. Este dossiê não revalida visualmente cada página dele.

O anexo exportado cita um DOCX original no Desktop que não existe mais naquele caminho. A cópia recuperada do item 2 é a versão que pôde ser localizada nesta revisão. Não há base suficiente para afirmar que todo texto anexado tenha sido originalmente escrito no Claude; o que está confirmado é que a usuária migrou uma conversa/documentação de outro ambiente identificado no histórico como Work.

## Objetivo e limites funcionais

### O bot pode fazer

- Monitorar as categorias de tickets configuradas.
- Entender a pergunta e procurar artigos ativos, aprovados e com fonte identificada.
- Responder dúvidas simples com base somente no conteúdo recuperado.
- Fazer, no máximo, uma pergunta objetiva de esclarecimento quando isso bastar para resolver a ambiguidade.
- Registrar uma pergunta sem resposta para revisão da equipe.
- Encaminhar o ticket à staff com o motivo e um resumo curto do que já ocorreu.

### O bot não deve decidir

- Denúncias, culpa, provas ou conflitos entre jogadores.
- Banimentos, advertências, recursos, punições ou exceções administrativas.
- Reembolsos, cobranças ou outras decisões financeiras.
- Problemas que dependam de logs, investigação ou mudança no servidor.
- Qualquer situação sem fonte suficiente, com informações contraditórias ou em que o jogador peça uma pessoa.

Em falha do Gemini, da base ou da integração Discord, o bot deve parar de improvisar e chamar a equipe. A IA é uma camada de interpretação e redação; a fonte de verdade continua sendo o conteúdo aprovado pelo Black Bear.

## Identificação do jogador e privacidade

A caixa/campos de identificação no ticket são obrigatórios e devem permanecer. O pedido da usuária corrigiu expressamente qualquer leitura que pudesse sugerir a remoção da identificação. Nome, IDs, servidor de origem e demais campos continuam no ticket para a equipe e para a organização do atendimento.

O controle de privacidade ocorre no envio à IA: preservar o ticket original e reduzir/sanitizar a cópia enviada ao Gemini, omitindo Discord ID, Steam ID, IP, e-mail, dados financeiros e identificadores que não sejam necessários à resposta. O nome do servidor, a categoria, o erro e os fatos técnicos pertinentes podem ser enviados quando necessários. As regras exatas de sanitização devem ser confirmadas contra o código antes da ativação.

## Decisões e mudanças de arquitetura

| Momento registrado | Decisão ou proposta | Situação correta |
|---|---|---|
| 19 set. 2026, DOCX inicial | Bot na máquina do servidor, Supabase gratuito e Gemini gratuito; quatro tabelas planejadas para artigos, sessões, encaminhamentos e dúvidas sem resposta. | Proposta inicial. Foi superada por decisões posteriores; não criar o banco assumindo que continua sendo a escolha final. |
| Conversa migrada, comparação de banco | Neon foi recomendado em vez de Supabase por suspensão/reativação automática e branches gratuitas, para aquele desenho em PostgreSQL. | Recomendação intermediária; não chegou a ser a decisão final porque foi considerado um banco local. |
| Conversa migrada, decisão simplificada | A usuária aceitou começar com Python + SQLite local na máquina controlada por Alan, sem banco em nuvem. | Decisão registrada para a primeira entrega. O banco local hoje encontrado está vazio. |
| Conversa migrada, edição da base | A usuária pediu uma página web para cadastrar/editar respostas sem acessar arquivos. Foi desenhado um painel local acessível por Tailscale. | Pedido funcional implementado segundo o README atual; acesso e implantação na rede não foram verificados aqui. |
| Conversa migrada, acesso administrativo | A usuária disse que não precisava de tela de login, pois só Alan e ela acessariam. O plano passou a depender de acesso privado pelo Tailscale. | Preferência registrada. Segurança depende de configurar a rede Tailscale apenas para dispositivos/contas autorizados. |
| Conversa migrada, hospedagem | Mais tarde, a usuária disse que não conseguiria hospedar no próprio computador e não queria cadastrar cartão. | Necessidade atual documentada; solução 24/7 sem cartão permanece em aberto. Oracle Always Free foi cogitado, mas exigiria cartão de verificação, portanto conflita com a preferência. |
| Conversa migrada, modo de resposta | A proposta `/duvida` foi apresentada como alternativa de hospedagem sob demanda. A conversa já estabelecia resposta automática dentro dos tickets. | Não aprovada como substituição; mudaria o produto e depende de escolha explícita. |

### Síntese da escolha de banco

Com a decisão de manter o bot e o banco na mesma máquina de hospedagem, SQLite foi escolhido pela simplicidade e custo zero. Neon e Supabase ficam como opções futuras se surgirem necessidades reais de edição remota multiusuário, mais de uma instância, acesso à base quando o servidor estiver desligado ou relatórios mais amplos. Não há uma decisão de usar Supabase ou Neon na implementação atual; o README atual e o banco existente confirmam SQLite.

## Fluxo operacional consolidado

1. O jogador abre o ticket e preenche a identificação exigida pelo fluxo atual. O bot não altera nem remove esses campos.
2. O bot observa somente as categorias configuradas e ignora mensagens próprias e da equipe.
3. O sistema verifica se o assunto pode ser automatizado e recupera artigo oficial ativo.
4. Se faltar apenas um dado simples, pode fazer uma pergunta objetiva, uma vez.
5. A mensagem sanitizada e os trechos oficiais relevantes seguem ao Gemini para redigir uma resposta, não para inventar a regra.
6. Se houver fonte suficiente e nenhuma regra de escalonamento, o bot responde e registra qual artigo/fonte usou.
7. Se não houver resposta segura, se o assunto exigir decisão humana ou se o jogador pedir atendente, o bot menciona a equipe, resume o contexto e não volta a responder automaticamente naquele ticket até a equipe assumir/retomar conforme as regras configuradas.
8. A dúvida pode virar uma sugestão de conhecimento. Somente uma pessoa autorizada revisa e publica a resposta como fonte oficial.

## Dashboard: o que é essencial e o que pode esperar

A especificação detalhada descreve um painel maior, mas também recomenda evitar gráficos decorativos, excesso de configurações técnicas, chatbot genérico e recursos sem ação operacional. Para uma primeira operação enxuta, o núcleo útil é:

- **Base de conhecimento:** criar, editar, buscar, categorizar e publicar artigos com fonte e status; rascunhos/inativos nunca alimentam a IA.
- **Dúvidas não resolvidas:** revisar perguntas encaminhadas e criar ou atualizar um artigo manualmente.
- **Configuração mínima:** categorias de ticket, cargos de staff, credenciais protegidas, ligar/pausar automação e backup.
- **Registro administrativo:** saber quem mudou conteúdo/configuração e quando, sem guardar conversas completas indefinidamente.
- **Estado do serviço:** diferenciar indisponibilidade técnica de “não encontrei resposta”.

A especificação também propõe tela de histórico e ações completas de tickets, fila de conhecimento automática, laboratório de testes da IA, revisão, versões dos artigos, permissões por níveis e analytics. São possibilidades de evolução, não requisitos todos prontos. A prioridade sugerida pela própria especificação é primeiro controle seguro das respostas, base estruturada, escalonamento, histórico/fontes, logs e permissões; depois fila/revisão/testes/versionamento/analytics/resumo para staff. Métricas como “resolução automática” só devem existir se o sistema registrar de fato que o ticket foi resolvido sem staff.

## Estado recuperado do código e da operação

### Encontrado agora na pasta local

- Aplicação Python com módulos de Discord, busca, privacidade, Gemini, banco e painel web.
- Telas de artigos, dúvidas não resolvidas, configurações, dashboard e histórico administrativo.
- Scripts de instalação, execução, backup e importação CSV; testes automatizados presentes.
- README diz que o painel fica em `127.0.0.1:8787`, sem login próprio, com acesso remoto previsto por Tailscale; recomenda não expor a porta publicamente nem usar Tailscale Funnel.
- Banco `data/blackbear-support.db` tem seis tabelas, mas todas estão vazias, conforme contagens somente leitura.

### Reportado no histórico, mas não revalidado nesta revisão

- Uma primeira versão foi descrita como tendo seis testes aprovados em uma etapa.
- Em uma revisão posterior, foram aprovados testes rápidos de dashboard, busca e privacidade, mas a suíte completa não rodou por bloqueio de pastas temporárias.
- O código não foi instalado na máquina final do bot. A configuração real do Discord, Gemini e categorias/cargos dependia de acesso, IDs e segredos.
- FAQ inicial aprovada pela equipe ainda era uma pendência. A base local vazia confirma que não há conteúdo operacional carregado no banco recuperado.
- Um painel local foi validado no computador de desenvolvimento em momento anterior, mas isso não confirma acesso remoto, conexão real ao Discord, Gemini em produção, execução automática, backups externos ou disponibilidade 24/7.

O arquivo exportado também registra uma correção posterior de métrica: uma contagem de itens revisados não podia ser chamada de “taxa de resolução”. O dashboard passou a mostrar sessões respondidas pela IA, o que não prova resolução do ticket. Esse é o padrão correto para métricas futuras: nomear somente o resultado que o sistema realmente mede.

## Pendências que realmente bloqueiam o piloto

1. **Hospedagem:** decidir uma máquina que possa permanecer conectada ao Gateway do Discord, respeitando a preferência de não usar o PC pessoal e não cadastrar cartão. Não há opção gratuita sem cartão confirmada como confiável no material recuperado.
2. **FAQ aprovada:** reunir poucas perguntas de alto volume com resposta oficial, fonte e exceções de encaminhamento. Não preencher essa base por inferência.
3. **Configuração Discord:** definir categorias de ticket, cargo de suporte, permissões e ativar Message Content Intent, caso o modo seja leitura automática de mensagens.
4. **Credenciais:** inserir tokens/chaves somente na máquina/instalação autorizada; não compartilhar segredos no chat nem no repositório.
5. **Privacidade e retenção:** confirmar quais campos são sanitizados, o que o banco registra e por quanto tempo retém dados operacionais.
6. **Teste controlado:** usar categoria privada ou ambiente de teste; conferir resposta com fonte, identificação preservada, escalonamento, pedido de humano, falha de Gemini/DB e prevenção de resposta após escalonar.
7. **Operação:** configurar início automático, backup com cópia separada e verificação de restauração antes de atender jogadores.

## Referências locais

- Conversa migrada: `C:\Users\Izabella Villar\.codex\attachments\db095bc0-be89-4447-9792-4657bb5a2a0b\Texto colado.txt`
- Especificação de dashboard anexada: `C:\Users\Izabella Villar\.codex\attachments\1264bcb6-8bcc-4b7e-a75b-9df5c66ccb58\Texto colado.txt`
- DOCX inicial de arquitetura: `C:\Users\Izabella Villar\Documents\Codex\2026-09-18\chat-eu-preciso-saber-se-voc\outputs\arquitetura-bot-suporte-ia-black-bear.docx`
- Projeto: `C:\Users\Izabella Villar\Documents\Codex\2026-09-23\files-mentioned-by-the-user-arquitetura\outputs\black-bear-support-bot`
- README do projeto: `C:\Users\Izabella Villar\Documents\Codex\2026-09-23\files-mentioned-by-the-user-arquitetura\outputs\black-bear-support-bot\README.md`
- Documentação para Alan: `C:\Users\Izabella Villar\Documents\Codex\2026-09-23\files-mentioned-by-the-user-arquitetura\outputs\black-bear-support-bot\documentacao-black-bear-bot-para-alan.docx`
