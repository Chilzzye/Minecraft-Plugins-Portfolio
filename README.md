# Plugins Customizados (Minecraft Paper/Purpur)

Lista dos plugins próprios que desenvolvemos para servidor Survival (**Purpur 1.21.11 / Java 21**, com suporte para **Java + Bedrock**).

> Esse repositório é só para mostrar os sistemas — o código e os `.jar` não ficam disponíveis para download.

---

## Economia e Comércio

- **CentralShop** — Loja principal do servidor. Tem auditoria em SQLite, painel da staff para acompanhar o que entra e sai de coins e alerta quando alguma farm passa do ponto.
- **CoreEconomy** — Plugin base de dinheiro ligado no Vault, cuidando de saldo, pagamentos e multi-moedas.
- **BuyOrders** — Sistema de pedidos de compra. O jogador deixa o dinheiro preso na ordem e quem entregar os itens recebe proporcional, até em entregas parciais.
- **PlayerLoans** — Empréstimos entre jogadores com contrato, garantia em item, cobrança automática no vencimento e penhora nas vendas em caso de calote.
- **SeizedAuctions** — Leilão de itens apreendidos pela staff, com prévia do lote antes do lance, anti-sniping, pedestais 3D e aviso se cobrirem seu lance.
- **PlayerAuctions** — Leilão tradicional entre jogadores para vender itens por tempo limitado.

## Segurança, Moderação e Justiça

- **ModGuard** — Plugin de punições integrado ao DiscordSRV. Também trava os *trusts* de terrenos (`GriefPrevention3D`) quando alguém é punido e libera via menu.
- **PrisonSync** — Sistema de cadeia ligado ao plugin de punições, com controle de tempo preso e sacola de itens apreendidos.
- **JusticeHub** — Junta os dados de confiança, reputação, procurados e tribunal num lugar só.
- **TrustScore** — Mostra o nível de confiança de cada jogador com base no histórico dele com clãs, liga e reputação.
- **HonorSystem** — Sistema de Honra e reputação usado para liberar ou bloquear acesso a leilões, empréstimos e trocas.
- **BountyBoard** — Lista de jogadores procurados com recompensa para quem pegar.
- **ServerCourt** — Sistema de denúncias e julgamentos dentro do servidor.
- **StaffStealth** — Vanish da staff com proteção contra interações sem querer e controle de quem pode ver quem.

## Gameplay, Clãs e Eventos

- **ClanWars** — Sistema de clãs com guerras, alianças, cofre com extrato, mural, upgrades e compatibilidade com SimpleClans.
- **AutoEvents** — Eventos automáticos e manuais com arena, placar e premiação.
- **CycleTournaments** — Torneios por objetivo (mineração, pesca, abates etc.) com ranking por ciclo.
- **SeasonLeague** — Sistema de ligas e pontuação por temporada ligado aos clãs e eventos.
- **DailyGoal** — Meta coletiva diária com BossBar, display 3D, bônus de 2x na mineração quando bate 100% e entrega mesmo offline.
- **ServerPolls** — Votações in-game com trava por UUID e IP.
- **QuestBoard** — Missões diárias e de progressão que dão coins e reputação.
- **SeasonPass** — Passe de temporada com recompensas por nível.

## VIP

- **VipScheduler** — Controle de VIPs, ativações agendadas no horário de Brasília e sincronização com o LuckPerms.
