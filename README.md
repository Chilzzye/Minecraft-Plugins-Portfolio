# Plugins Customizados (Minecraft Paper/Purpur)

Lista dos 23 plugins próprios desenvolvidos para servidor Survival (**Purpur 1.21.11 / Java 21**, com suporte para **Java + Bedrock**).

> Esse repositório é só para mostrar os sistemas — o código e os `.jar` não ficam disponíveis para download.

---

### Economia e Mercado

1. **ChiCentral:** É a loja principal do servidor (`/loja` e `/lojacash`) e o hub de menus. Além de comprar e vender itens, ele grava toda a movimentação em um banco SQLite. Pra staff, tem o `/loja painel`, que mostra o que mais está sendo comprado ou vendido por período, gera ranking de jogadores, exporta CSV e avisa quando alguma farm está gerando dinheiro fora do normal.
2. **ChiEconomia:** É a base financeira do servidor, ligada direto no Vault. Controla o saldo de todo mundo (`/saldo`, `/banco`, `/money`), pagamentos entre jogadores, criação de cheques (`/cheque`), cobrança de impostos, trabalhos e os rankings de mais ricos (`/tops`).
3. **ChiEncomendas:** Funciona como um sistema de pedidos de compra (`/encomenda`). Se você precisa de 500 blocos de um material, cria a ordem e o dinheiro já fica travado nela como garantia. Quem tiver os itens entrega direto no menu e recebe na hora — e em pedidos grandes, vários jogadores podem entregar aos poucos e receber o valor proporcional. Os itens vão pro armazém virtual do comprador.
4. **ChiEmprestimos:** Permite que jogadores emprestem dinheiro uns pros outros (`/emprestar`) de forma segura. Os dois lados fecham um contrato com juros, prazo e um item de garantia. No vencimento, o plugin tenta cobrar sozinho; se o devedor der calote, o sistema penhora 40% das vendas dele nas lojas até quitar a dívida. Também tem travas contra golpe (tempo mínimo de jogo, limite de dívidas e bloqueio no mesmo IP).
5. **ChiLeilaoApreensao:** Leilão controlado pela staff pra colocar à venda itens apreendidos de jogadores punidos. Tem pedestais 3D pra exibir os itens no mapa, prévia do lote antes de dar lance, aviso quando alguém cobre sua oferta e sistema anti-sniping (se alguém der lance nos últimos segundos, o tempo sobe mais 30s). Só entra quem tem Honra acima do mínimo.
6. **ChiLeilao:** A casa de leilões normal entre jogadores. Qualquer um pode anunciar um item por tempo limitado pra vender por um preço fixo ou disputar lance com outros players.

---

### Segurança, Moderação e Justiça

7. **ChiGuard:** Plugin de punições integrado ao DiscordSRV pra registrar bans, mutes e avisos. O diferencial dele é a trava nos terrenos: quando alguém leva punição, o sistema bloqueia os `/trust` daquela pessoa nos claims do GriefPrevention3D e a staff consegue revisar ou liberar tudo por um menu.
8. **ChiJail (ou JailChi):** Sistema de cadeia ligado direto às punições. Controla o tempo que o jogador precisa cumprir preso e guarda os itens apreendidos dele em uma sacola separada, que depois pode ser devolvida ou ir pro leilão de apreensão.
9. **ChiJustica:** Funciona como um painel central da parte de conduta do servidor. Ele puxa e organiza num lugar só os dados de confiança, reputação, procurados e processos do tribunal.
10. **ChiConfianca:** Calcula e exibe o nível de confiança de cada jogador. Ele olha o histórico do cara no servidor — como comportamento em clãs, liga e reputação — pra outros players saberem se dá pra confiar antes de fazer troca ou dar permissão em terreno.
11. **ChiReputacao:** Sistema de Honra e reputação do jogador. Essa pontuação não é só enfeite: ela serve de trava pra liberar ou bloquear o acesso a sistemas sensíveis, como leilões de apreensão, empréstimos e trocas.
12. **ChiProcurados:** Mural de recompensas (bounties). Jogadores ou a própria staff podem colocar um valor pela cabeça de alguém, e quem conseguir abater o alvo leva o prêmio.
13. **ChiTribunal:** Sistema de denúncias e julgamentos feito direto dentro do jogo. Permite abrir casos, registrar provas ou votos e aplicar o resultado sem precisar resolver tudo fora do servidor.
14. **StaffVanish (ou ChiVanish):** Vanish feito pra equipe moderar sem ser vista. Evita que o staff acione placas de pressão, pegue itens do chão ou apareça no chat local sem querer, além de controlar por cargo quem consegue ver quem está invisível.

---

### Gameplay, Clãs, Eventos e VIP

15. **ChiClans:** Sistema completo de clãs com guerras, alianças, mural de recados, upgrades e compatibilidade com SimpleClans. Também tem um cofre compartilhado com extrato de depósitos e saques pra evitar briga interna por dinheiro sumindo.
16. **ChiEventos:** Cuida dos eventos automáticos e manuais do servidor. Já vem com vários modos de minijogo, arenas, placar, modo espectador, pódio, editor visual pra staff criar ou testar eventos e entrega pendente de prêmios caso o vencedor saia do jogo.
17. **ChiTorneios:** Competições periódicas por objetivo (`/torneio`), como quem minera mais, pesca mais ou faz mais abates. Roda em ciclos diários, semanais e mensais, com menu próprio e ranking automático.
18. **ChiLiga:** Liga competitiva de clãs por temporada (`/liga`). Os clãs acumulam pontos em eventos e atividades, mas também têm um sistema de conduta: se um membro toma punição, o clã perde pontos e leva penalidade.
19. **ChiMetaDiaria:** Meta coletiva pro servidor inteiro bater junto todo dia (`/meta`). Mostra o progresso numa BossBar e em um display 3D, exibe o Top 10 de quem mais ajudou e, quando bate 100%, ativa um bônus de 2 horas de 2x na mineração (com trava contra pistão e Silk Touch) e entrega recompensas mesmo pra quem estiver offline.
20. **ChiEnquetes:** Sistema de votações dentro do jogo (`/votar`) pra comunidade decidir mudanças ou eventos. Tem painel admin, histórico, recompensa em XP ou dinheiro pra incentivar participação e trava por UUID + IP pra ninguém votar com conta secundária.
21. **ChiMissoes:** Quadro de missões diárias e de progressão. Dá objetivos claros pro jogador no Survival e paga com coins e pontos de reputação.
22. **ChiPass:** Passe de temporada com recompensas desbloqueadas por nível conforme o jogador vai jogando e completando objetivos.
23. **ChiVIP:** Gerenciador completo de VIPs (`/vip`, `/usarchave`, `/corchat`). Controla tempo de duração, pausa, troca de plano, teste grátis, sequência diária, efeitos e chaves de ativação. Pra staff, tem o `/agendarvip` com fila cadenciada pra programar ativações sem pesar no servidor.
