# Plugins da Rede AzureMC

Lista dos plugins próprios que desenvolvemos para o servidor (**Purpur 1.21.11 / Java 21**, com suporte para **Java + Bedrock**).

> Esse repositório é só para mostrar os sistemas do servidor — o código e os `.jar` não ficam disponíveis para download.

---

## Economia e Comércio

- **AzureCentral** — Loja principal do servidor. Tem auditoria em SQLite, painel da staff (`/loja painel`) para acompanhar o que entra e sai de coins e alerta quando alguma farm passa do ponto.
- **AzureEconomia** — Plugin base de dinheiro ligado no Vault, cuidando de saldo, pagamentos e multi-moedas.
- **AzureEncomendas** — Sistema de pedidos de compra (`/encomenda`). O jogador deixa o dinheiro preso na ordem e quem entregar os itens recebe proporcional, até em entregas parciais.
- **AzureEmprestimos** — Empréstimos entre jogadores (`/emprestar`) com contrato, garantia em item, cobrança automática no vencimento e penhora nas vendas se o cara der calote.
- **AzureLeilaoApreensao** — Leilão de itens apreendidos pela staff (`/leilaoapreensao`), com prévia do lote antes do lance, anti-sniping, pedestais 3D e aviso se cobrirem seu lance.
- **AzureLeilao** — Leilão normal entre jogadores para vender itens por tempo limitado.

## Segurança, Moderação e Justiça

- **AzureGuard** — Plugin de punições da rede integrado ao DiscordSRV. Também trava os *trusts* de terrenos (`GriefPrevention3D`) quando alguém é punido e libera pelo `/claimlocks`.
- **JailAzure** — Sistema de cadeia ligado ao `AzureGuard`, com controle de tempo preso e sacola de itens apreendidos.
- **AzureJustica** — Junta os dados de confiança, reputação, procurados e tribunal num lugar só.
- **AzureConfianca** — Mostra o nível de confiança de cada jogador com base no histórico dele com clãs, liga e reputação.
- **AzureReputacao** — Sistema de Honra e reputação usado para liberar ou bloquear acesso a leilões, empréstimos e trocas.
- **AzureProcurados** — Lista de jogadores procurados com recompensa para quem pegar.
- **AzureTribunal** — Sistema de denúncias e julgamentos dentro do servidor.
- **StaffVanish** — Vanish da staff com proteção contra interações sem querer e controle de quem pode ver quem.

## Gameplay, Clãs e Eventos

- **AzureClans** — Sistema de clãs com guerras, alianças, cofre com `/clan extrato`, mural, upgrades e compatibilidade com SimpleClans.
- **AzureEventos** — Eventos automáticos e manuais da rede com arena, placar e premiação.
- **AzureTorneios** — Torneios por objetivo (mineração, pesca, abates etc.) com ranking por ciclo.
- **AzureLiga** — Sistema de ligas e pontuação por temporada ligado aos clãs e eventos.
- **AzureMetaDiaria** — Meta coletiva diária (`/meta`) com BossBar, display 3D, bônus de 2x na mineração quando bate 100% e entrega mesmo offline.
- **AzureEnquetes** — Votações no servidor (`/votar` e `/enqueteadmin`) com trava por UUID e IP.
- **AzureMissoes** — Missões diárias e de progressão que dão coins e reputação.
- **AzurePass** — Passe de temporada com recompensas por nível.

## VIP

- **AzureVIP** — Controle de VIPs, ativações agendadas no horário de Brasília e sincronização com o LuckPerms.
