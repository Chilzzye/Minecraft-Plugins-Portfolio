# Portfólio de Plugins Minecraft (Purpur 1.21+ / Java 21)

Coleção de **23 plugins autorais** desenvolvidos para servidores Survival/Factions com suporte completo a **Java + Bedrock (Floodgate/Geyser)**, persistência em **SQLite/MariaDB** e menus em GUI pensados para funcionar sem depender apenas de chat clicável.

> **Código-fonte privado.** Este repositório funciona como vitrine técnica e documentação dos sistemas.
>
> **Versões DEMO para teste:** todos os 23 plugins estão disponíveis na aba [**Releases (`v1.0-demo`)**](https://github.com/nerfas2/Minecraft-Plugins-Portfolio/releases/tag/v1.0-demo). Veja como funciona, requisitos e o que vem em cada arquivo no [**Guia das Versões DEMO (`DEMOS.md`)**](DEMOS.md).
>
> **Quer testar ao vivo?** Todos esses plugins rodam em produção no servidor **AzureMC** — IP: `jogar.azure.com.br` (Java & Bedrock).

---

## Índice Rápido

- **Economia e Mercado:** [ChiCentral](#1-chicentral) · [ChiEconomia](#2-chieconomia) · [ChiEncomendas](#3-chiencomendas) · [ChiEmprestimos](#4-chiemprestimos) · [ChiLeilaoApreensao](#5-chileilaoapreensao) · [ChiLeilao](#6-chileilao)
- **Segurança, Moderação e Justiça:** [ChiGuard](#7-chiguard) · [ChiJail](#8-chijail) · [ChiJustica](#9-chijustica) · [ChiConfianca](#10-chiconfianca) · [ChiReputacao](#11-chireputacao) · [ChiProcurados](#12-chiprocurados) · [ChiTribunal](#13-chitribunal) · [ChiVanish](#14-chivanish)
- **Gameplay, Clãs, Eventos e VIP:** [ChiClans](#15-chiclans) · [ChiEventos](#16-chieventos) · [ChiTorneios](#17-chitorneios) · [ChiLiga](#18-chiliga) · [ChiMetaDiaria](#19-chimeta-diaria) · [ChiEnquetes](#20-chienquetes) · [ChiMissoes](#21-chimissoes) · [ChiPass](#22-chipass) · [ChiVIP](#23-chivip)

---

## Prints dos Menus

| ChiClans (Início) | ChiClans (Menu do Clã) | ChiClans (Painel Staff) |
| :---: | :---: | :---: |
| ![ChiClans Início](screenshots/chiclans-inicio.png) | ![ChiClans Menu](screenshots/chiclans-menu.png) | ![ChiClans Staff](screenshots/chiclans-staff.png) |

| ChiLiga (Central) | ChiLiga (Ranking) | ChiLiga (Regras) | ChiGuard (Central Staff) |
| :---: | :---: | :---: | :---: |
| ![ChiLiga Central](screenshots/chiliga-central.png) | ![ChiLiga Ranking](screenshots/chiliga-ranking.png) | ![ChiLiga Regras](screenshots/chiliga-regras.png) | ![ChiGuard Staff](screenshots/chiguard-staff.png) |

| ChiCentral (Loja) | ChiCentral (Loja Cash) | ChiCentral (Auditoria) | ChiCentral (Histórico) |
| :---: | :---: | :---: | :---: |
| ![ChiCentral Loja](screenshots/chicentral-loja.png) | ![ChiCentral Loja Cash](screenshots/chicentral-lojacash.png) | ![ChiCentral Auditoria](screenshots/chicentral-auditoria.png) | ![ChiCentral Histórico](screenshots/chicentral-historico.png) |

| ChiCentral (Editor Loja) | ChiCentral (Editor Cash) | ChiEventos (Menu) | ChiEventos (Central Staff) |
| :---: | :---: | :---: | :---: |
| ![ChiCentral Editor Loja](screenshots/chicentral-editor-loja.png) | ![ChiCentral Editor Cash](screenshots/chicentral-editor-cash.png) | ![ChiEventos Menu](screenshots/chieventos-menu.png) | ![ChiEventos Staff](screenshots/chieventos-staff.png) |

| ChiEventos (Próximos 1/3) | ChiEventos (Próximos 2/3) |
| :---: | :---: |
| ![ChiEventos Próximos 1](screenshots/chieventos-proximos-1.png) | ![ChiEventos Próximos 2](screenshots/chieventos-proximos-2.png) |

---

## Economia e Mercado

### 1. ChiCentral
Loja principal do servidor e hub de menus. Além de comprar e vender itens, grava toda a movimentação em um banco `auditoria.sqlite`. Para a equipe, traz o `/loja painel` com aba de saúde econômica (saldo circulante, dinheiro travado em *escrow*, empréstimos em aberto e balanço de geração/queima), ranking de jogadores, exportação CSV, alerta automático de farm quebrada e opção de preço dinâmico com piso mínimo.

**Comandos:**
- `/loja [categoria | abrir <categoria> | buscar <item>]` — abre a loja principal, vai direto para uma categoria ou pesquisa itens.
- `/loja editor` / `/loja entrada [valor]` — edição visual de itens e preços na loja (staff).
- `/loja historico` / `/loja relatorio` — consulta movimentação recente e relatórios de vendas.
- `/loja painel [jogador | exportar [período] | limpar <jogador> [confirmar]]` — painel de auditoria econômica, saúde da economia e exportação CSV (staff).
- `/loja <reload|ligar|desligar>` — recarrega configurações ou alterna estado da loja.
- `/lojacash [editor|entrada|reload|ligar|desligar]` *(alias: `/cashshop`)* — loja exclusiva para compras com Cash.
- `/menu`, `/ajuda`, `/kits`, `/mundos` *(aliases: `/mundo`, `/worlds`)*, `/warps`, `/duels` *(alias: `/duelo`)* — menus de navegação rápida integrados ao hub.

---

### 2. ChiEconomia
Base financeira do servidor ligada diretamente ao Vault. Gerencia saldo de coins e Cash, transferências estilo Pix, emissão de cheques físicos, cobrança de impostos, sistema de trabalhos e rankings de mais ricos.

**Comandos:**
- `/banco` *(alias: `/saldo`)* — abre a carteira, consulta saldo e configura preferências de recebimento.
- `/money` / `/coins` — consulta saldo, ranking, pagamentos e histórico de movimentação.
- `/carteira` — mostra saldo detalhado, pontos, impostos aplicados e extrato.
- `/pix <jogador> <valor>` / `/pix historico` — envia coins para outro jogador ou abre o histórico de transferências.
- `/cheque` — emite, lista, resgata ou cancela cheques físicos de coins.
- `/meucash` *(alias: `/cash`)* — consulta saldo de Cash ou transfere via `/cash pay <jogador> <quantidade>`.
- `/trabalhos` *(aliases: `/trabalho`, `/empregos`)* — menu de profissões e ganhos por atividade.
- `/tops` *(alias: `/hubtops`)* e `/rankeconomia` *(aliases: `/topcoins`, `/topcash`, `/cashrank`)* — rankings de maiores saldos de coins e Cash.
- `/azureeco` *(aliases: `/tesouraria`, `/ecostaff`)* — administração geral da economia (staff).

---

### 3. ChiEncomendas
Mercado reverso para pedidos de compra. O jogador cria uma ordem pedindo X unidades de um material e o dinheiro fica travado em *escrow* como garantia. Outros jogadores entregam os itens direto pela GUI e recebem na hora — em pedidos maiores, vários players podem fazer entregas parciais recebendo o valor proporcional exato em centavos, enquanto os itens vão para o armazém virtual do comprador.

**Comandos:**
- `/encomenda` *(aliases: `/encomendas`, `/ordem`, `/ordens`, `/buyorder`)* — abre o menu do mercado reverso para visualizar e entregar pedidos.
- `/encomenda criar <material|mao> <qtd> <preco>` — cria uma nova ordem de compra travando o valor no *escrow*.
- `/encomenda retirar` — resgata itens entregues que estão aguardando no armazém virtual.
- `/encomenda cancelar <id>` — cancela uma ordem aberta e devolve o saldo restante do *escrow*.
- `/encomenda reload` — recarrega as configurações (staff).

---

### 4. ChiEmprestimos
Sistema de empréstimos entre jogadores com contrato formal de juros, prazo e item de garantia. Na data de vencimento tenta cobrar automaticamente; em caso de calote, ativa penhora de 40% das vendas do devedor nas lojas até quitar a dívida. Conta com travas anti-golpe (tempo mínimo de jogo, limite de dívidas ativas e bloqueio no mesmo IP).

**Comandos:**
- `/emprestar` *(aliases: `/emprestimo`, `/emprestimos`, `/loan`, `/divida`)* — abre o menu de contratos e dívidas.
- `/emprestar <jogador> <valor> <juros%> <dias>` — envia uma proposta de empréstimo com prazo e taxa definidos.
- `/emprestar listar` — lista empréstimos ativos, recebidos e concedidos.
- `/emprestar pagar <id>` — quita ou amortiza um contrato específico.
- `/emprestar retirar` — retira valores pagos ou garantias liberadas.

---

### 5. ChiLeilaoApreensao
Leilão controlado pela staff para colocar à venda itens apreendidos de jogadores punidos. Possui pedestais 3D no mapa, prévia somente-leitura do lote antes de dar lance, aviso sonoro/visual quando alguém cobre sua oferta (e aviso no login se estiver offline), sistema anti-sniping (+30s nos últimos segundos) e trava de acesso por Honra mínima.

**Comandos:**
- `/leilaoapreensao` *(aliases: `/lap`, `/apreensao`, `/leilaoapreendido`)* — abre a GUI principal com os lotes apreendidos ativos (clique direito no item abre a prévia do lote).
- `/leilaoapreensao lance <id> <valor>` — dá um lance via comando (compatível com Bedrock/atalho rápido).
- `/leilaoapreensao retirar` — resgata itens arrematados ou lances superados.
- `/leilaoapreensao reload` — recarrega as configurações do leilão (staff).

---

### 6. ChiLeilao
Casa de leilões tradicional entre jogadores. Qualquer player pode anunciar itens por tempo limitado para venda direta por preço fixo ou disputa de lances.

**Comandos:**
- `/ah` *(aliases: `/leilao`, `/mercado`, `/auction`)* — abre o catálogo do leilão.
- `/ah vender` — coloca o item da mão à venda no leilão.
- `/ah buscar` — filtra itens anunciados por nome ou categoria.
- `/ah meus` — lista seus anúncios ativos.
- `/ah retirar` — resgata itens comprados ou não vendidos.
- `/ah ajuda` — mostra o guia rápido de uso.

---

## Segurança, Moderação e Justiça

### 7. ChiGuard
Plugin de moderação integrado ao DiscordSRV para registrar bans, mutes, kicks e avisos. O diferencial é a trava automática de terrenos: ao punir um jogador, bloqueia os `/trust` dele nos claims do GriefPrevention3D e permite à equipe revisar ou liberar tudo por um hub visual. Também inclui telagem (freeze), inspeção de risco/IP e quarentena de faixa `/24`.

**Comandos:**
- `/ban`, `/mute`, `/warn`, `/kick`, `/banip` — aplica punições padrão com registro no banco e envio ao Discord.
- `/punir` *(alias: `/punish`)* — aplica punição progressiva usando templates configurados.
- `/aghub` *(aliases: `/hub`, `/modhub`, `/punicoes`, `/modgui`)* — abre a Central da Staff (GUI) de moderação.
- `/inspecionar` *(aliases: `/inspect`, `/dossie`)* — exibe dossiê completo de segurança, IPs, quarentena e risco de evasão.
- `/quarentena` *(alias: `/quarantine`)* — lista ou remove quarentenas inteligentes de faixa `/24`.
- `/freeze` *(aliases: `/ss`, `/congelar`, `/telagem`)* e `/unfreeze` *(alias: `/descongelar`)* — congela jogador para telagem com auto-ban ao deslogar.
- `/claimlocks` *(aliases: `/claimhub`, `/claimsbloqueadas`, `/devolverclaims`)* — abre o hub de claims bloqueadas para devolver uma ou todas.
- `/azureguard` *(aliases: `/ag`, `/mg`, `/modguard`)* — acesso geral aos utilitários do plugin.

---

### 8. ChiJail
Sistema de prisão conectado às punições. Controla o tempo que o jogador precisa cumprir na cadeia e armazena os itens apreendidos dele em uma sacola separada, que pode ser devolvida após a pena ou encaminhada ao leilão de apreensão.

**Comandos:**
- `/jail` *(aliases: `/cadeia`, `/prisao`)* — abre os menus da prisão e gerencia penas, sacolas de itens apreendidos e averiguações.
- `/jail ajuda` — lista os subcomandos disponíveis para jogadores e staff.

---

### 9. ChiJustica
Painel unificado de conduta do servidor. Centraliza em uma interface os dados de confiança, reputação, procurados e processos do tribunal para consulta rápida.

**Comandos:**
- Integra-se via menus e API aos módulos de justiça (`ChiConfianca`, `ChiReputacao`, `ChiProcurados` e `ChiTribunal`), centralizando a exibição de status e histórico pelo `/justica` e menus interligados.

---

### 10. ChiConfianca
Calcula e exibe o nível de confiança comercial e social de cada jogador, cruzando histórico de elogios, selos e comportamento no servidor antes de outros players fazerem trocas ou liberarem permissão em terreno.

**Comandos:**
- `/confianca [jogador | ranking]` *(aliases: `/reputacaoloja`, `/selos`)* — mostra o perfil de confiança de um jogador ou o ranking dos mais confiáveis.
- `/elogiar <jogador> [categoria] [comentário]` *(aliases: `/avaliar`, `/praise`)* — registra um elogio em categoria específica para outro jogador.
- `/elogios [jogador]` *(alias: `/avaliacoes`)* — lista os elogios e selos recebidos.

---

### 11. ChiReputacao
Sistema de Honra e reputação do jogador. A pontuação funciona como pré-requisito real para desbloquear sistemas sensíveis (como leilões de apreensão, empréstimos e trocas), além de oferecer níveis, salário por boa conduta e reabilitação.

**Comandos:**
- `/reputacao` *(aliases: `/rep`, `/indole`, `/honra`)* — abre/consulta seu resumo de reputação.
- `/reputacao <ver|status|historico|top|niveis|elogiar|reabilitar|resgatar|ajuda>` — consulta detalhes de outro jogador, histórico de pontos, ranking, faixas de nível, resgate de salário e opções de reabilitação.

---

### 12. ChiProcurados
Mural de recompensas (*bounties*). Jogadores ou a própria staff colocam um valor pela cabeça de alguém, e quem abater o alvo recebe a recompensa. Inclui sistema de serviço comunitário para criminosos recuperarem reputação.

**Comandos:**
- `/procurados` *(aliases: `/bounty`, `/cacador`, `/recompensas`)* — abre o mural de procurados.
- `/procurados adicionar <jogador> <valor>` — coloca uma recompensa pela cabeça de um jogador.
- `/procurados rastrear <jogador>` — ativa rastreamento do alvo procurado.
- `/procurados top` / `/procurados ajuda` — ranking de caçadores/procurados e ajuda.
- `/servico` *(aliases: `/comunitario`, `/servicos`, ou `/procurados servico`)* — abre a Central de Serviço Comunitário para recuperar reputação.

---

### 13. ChiTribunal
Sistema de denúncias, apelações e julgamentos dentro do jogo, com júri comunitário, sistema de títulos/auras por mérito e aliança comercial para PlayerWarps confiáveis.

**Comandos:**
- `/tribunal` *(aliases: `/julgamento`, `/apelar`, `/juri`)* — abre o Tribunal Comunitário.
- `/tribunal apelar [defesa]` — abre uma apelação com texto de defesa.
- `/tribunal votar <favor|contra>` — vota como jurado em um caso em julgamento.
- `/honrarias [cadastrar <id> <score_minimo> <preco>|ajuda]` *(aliases: `/merito`, `/titulos`, `/auras`)* — abre a Loja de Mérito, Títulos e Auras (com suporte ao ItemsAdder).
- `/alianca [anunciar <warp> <descrição>|recomendar <warp>|remover <warp>|ajuda]` *(aliases: `/warpsseguras`, `/mercadoseguro`)* — gerencia selos de confiança na Aliança Comercial de PlayerWarps.

---

### 14. ChiVanish
Vanish pensado para a equipe moderar sem ser notada. Impede acionamento de placas de pressão, coleta acidental de itens do chão ou vazamento no chat local, com controle hierárquico de quem pode ver quem está invisível, além de utilitários de `god` e `fly`.

**Comandos:**
- `/vanish [on|off|toggle|menu|status|list|check|reload]` *(aliases: `/v`, `/sv`)* — alterna invisibilidade, abre menu de preferências ou checa quem está em vanish.
- `/god [on|off|toggle|status] [jogador]` / `/god menu` — ativa ou desativa proteção contra dano.
- `/fly [on|off|toggle|status] [jogador]` / `/fly speed <0.5|1|2|3|4>` / `/fly menu` — controla modo voo e velocidade.

---

## Gameplay, Clãs, Eventos e VIP

### 15. ChiClans
Sistema completo de clãs com guerras, alianças, mural de recados, upgrades, compatibilidade com SimpleClans e cofre compartilhado com extrato de depósitos e saques.

**Comandos:**
- `/clan [subcomando]` *(aliases: `/cla`, `/clans`, `/clas`)* — abre o hub principal do clã e gerencia membros, banco, upgrades e extrato (`/clan extrato`).
- `/cc <mensagem|entrar|sair|silenciar>` *(alias: `/clanchat`)* — chat exclusivo do clã.
- `/ally <mensagem|entrar|sair|silenciar>` *(aliases: `/alianca`, `/ac`)* — chat da aliança entre clãs.
- `/aceitar` *(alias: `/accept`)* e `/recusar` *(alias: `/deny`)* — aceita ou recusa convites pendentes de clã.
- `/mais` *(alias: `/more`)* — exibe a próxima página de listagens no chat.
- `/global` — retorna o foco do chat para o canal global.

---

### 16. ChiEventos
Gerenciador de eventos automáticos e manuais com múltiplos minijogos, arenas, placar, modo espectador, pódio, editor visual para a staff e entrega pendente de prêmios caso o vencedor desconecte.

**Comandos:**
- `/evento` *(aliases: `/eventos`, `/ev`)* — abre o menu principal de eventos.
- `/evento entrar` / `/evento sair` — entra ou sai do evento em andamento.
- `/evento assistir` — entra no modo espectador da arena.
- `/evento top` — mostra o ranking de vitórias em eventos.

---

### 17. ChiTorneios
Competições periódicas por objetivo (mineração, pesca, abates e afins) rodando em ciclos diários, semanais e mensais, com menu próprio e ranking automático.

**Comandos:**
- `/torneio` *(alias: `/torneios`)* — abre a interface com os torneios ativos e progresso.
- `/torneio top <torneio>` — mostra a classificação detalhada de um torneio específico.

---

### 18. ChiLiga
Liga competitiva de clãs por temporada. Os clãs somam pontos em eventos e atividades, mas sofrem penalidade quando membros recebem punições, incentivando disciplina interna.

**Comandos:**
- `/liga` — abre o painel da temporada atual, pontuação dos clãs, penalidades e classificação geral.

---

### 19. ChiMetaDiaria
Meta coletiva diária para todo o servidor bater junto. Exibe progresso em BossBar e display 3D, mostra Top 10 contribuidores e, ao atingir 100%, ativa bônus de 2 horas de 2x na mineração (com trava contra pistão e Silk Touch) e entrega recompensas mesmo offline.

**Comandos:**
- `/meta` *(aliases: `/metadiaria`, `/goal`, `/dailygoal`)* — abre o painel com o progresso atual da meta e Top 10.
- `/meta toggle` — ativa ou oculta a BossBar da meta na sua tela.
- `/meta resgatar` — resgata recompensas pendentes de metas batidas.
- `/meta reload` — recarrega as metas configuradas (staff).

---

### 20. ChiEnquetes
Sistema de votações dentro do jogo para decisões da comunidade, com histórico, recompensa configurável em XP/dinheiro e trava por UUID + IP contra votos duplicados.

**Comandos:**
- `/votar` *(aliases: `/enquete`, `/poll`)* — abre o menu da enquete ativa para registrar seu voto.
- `/enqueteadmin <criar|encerrar|reload>` *(aliases: `/enqadmin`, `/polladmin`)* — cria novas enquetes, encerra votações ou recarrega o plugin (staff).

---

### 21. ChiMissoes
Quadro de missões diárias, semanais e contratos de redenção de clã, recompensando com coins e pontos de reputação/honra.

**Comandos:**
- `/missoes [semanais|ranking|redencao]` *(aliases: `/tarefas`, `/quests`, `/missao`)* — abre o quadro de missões diárias/semanais e ranking.
- `/redencao` *(aliases: `/claredencao`, `/contratocla`)* — abre ou acompanha o contrato de redenção do clã.

---

### 22. ChiPass
Passe de temporada com níveis, trilha de recompensas, coleção e loja interna integrada.

**Comandos:**
- `/pass [menu|top|colecao|loja|admin]` *(aliases: `/passe`, `/battlepass`)* — abre o Passe de Batalha, ranking de níveis, coleção de recompensas, loja do passe ou painel administrativo.

---

### 23. ChiVIP
Gerenciador completo de VIPs com duração, pausa de tempo, troca de plano, teste grátis, sequência diária, efeitos, chaves de ativação e agendamento cadenciado pela staff para evitar gargalos.

**Comandos:**
- `/vip` *(alias: `/vips`)* — abre o menu principal de benefícios, status e duração do VIP.
- `/usarchave` *(aliases: `/ativarvip`, `/chave`)* — ativa uma chave de VIP no inventário ou via código.
- `/corchat` *(aliases: `/chatcor`, `/cordochat`)* — escolhe a cor das mensagens no chat.
- `/agendarvip` *(aliases: `/vipagendar`, `/agendamentos`)* — painel da equipe para agendar ativações em fila cadenciada.
