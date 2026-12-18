# Guia das Versões DEMO

Esta página explica exatamente o que vem nos arquivos `.jar` de demonstração, como instalar no seu servidor de testes e como funciona o modo de avaliação.

> **Onde baixar:** todos os 23 arquivos ficam na aba [**Releases (`v1.0-demo`)**](https://github.com/nerfas2/Minecraft-Plugins-Portfolio/releases/tag/v1.0-demo).
> **Lista completa de comandos:** veja a documentação detalhada na [**página principal (`README.md`)**](README.md).

---

## Como funciona o modo DEMO

- **Funcionalidades liberadas:** os menus, GUIs, sistemas de economia, bancos SQLite, integrações e mecânicas vêm completos e sem limite de uso para você testar tudo na prática.
- **Identificação:** no console e no `/plugins`, os plugins aparecem com sufixo `-DEMO` e tag `[DEMO]`.
- **Proteção:** os `.jar` são compilados e protegidos contra engenharia reversa, destinados exclusivamente para testes em ambiente local/homologação.

---

## Requisitos do servidor de testes

- **Plataforma:** Purpur ou Paper **1.21+**
- **Java:** **Java 21**
- **Dependência recomendada:** **Vault** (necessário para os plugins de economia, lojas, leilões, empréstimos e encomendas)
- **Opcional:** Floodgate/Geyser (para testar o suporte crossplay Bedrock), GriefPrevention3D (para testar trava de terrenos no `ChiGuard`) e DiscordSRV (para testar logs no Discord).

---

## O que vem em cada arquivo DEMO

### Economia e Mercado
| Arquivo | O que testar |
| :--- | :--- |
| `ChiCentral-DEMO.jar` | Lojas `/loja` e `/lojacash`, busca de itens, editor visual e `/loja painel` com saúde econômica, auditoria SQLite e alerta de farm quebrada. |
| `ChiEconomia-DEMO.jar` | Carteira `/banco`, `/pix`, emissão/resgate de `/cheque`, impostos, trabalhos, Cash e rankings `/tops`. |
| `ChiEncomendas-DEMO.jar` | Mercado reverso `/encomenda` com saldo travado em *escrow*, entregas parciais proporcionais e armazém virtual. |
| `ChiEmprestimos-DEMO.jar` | Contratos de empréstimo `/emprestar` com juros, prazo, garantia, cobrança automática e penhora de 40% em caso de calote. |
| `ChiLeilaoApreensao-DEMO.jar` | Leilão da staff `/leilaoapreensao` com prévia somente-leitura do lote, aviso de lance superado, anti-sniping (+30s) e trava de Honra. |
| `ChiLeilao-DEMO.jar` | Casa de leilões `/ah` entre jogadores para venda direta ou disputa de lances. |

### Segurança, Moderação e Justiça
| Arquivo | O que testar |
| :--- | :--- |
| `ChiGuard-DEMO.jar` | Bans/mutes/warns (`/ban`, `/mute`, `/aghub`), telagem (`/freeze`), inspeção de risco (`/inspecionar`) e bloqueio/devolução de terrenos (`/claimlocks`). |
| `ChiJail-DEMO.jar` | Sistema de prisão `/jail` com contagem de pena e sacola separada de itens apreendidos. |
| `ChiJustica-DEMO.jar` | Painel unificado conectando confiança, reputação, procurados e tribunal. |
| `ChiConfianca-DEMO.jar` | Perfis de confiança comercial `/confianca` e sistema de elogios/selos (`/elogiar`, `/elogios`). |
| `ChiReputacao-DEMO.jar` | Pontuação de Honra `/reputacao`, níveis, salário por conduta e reabilitação. |
| `ChiProcurados-DEMO.jar` | Mural de recompensas `/procurados`, rastreamento de alvos e serviço comunitário `/servico`. |
| `ChiTribunal-DEMO.jar` | Apelações e júri comunitário `/tribunal`, painel de títulos/auras `/honrarias` e selos de warps `/alianca`. |
| `ChiVanish-DEMO.jar` | Invisibilidade completa `/vanish` sem disparar placas ou pegar itens, além de `/god` e `/fly`. |

### Gameplay, Clãs, Eventos e VIP
| Arquivo | O que testar |
| :--- | :--- |
| `ChiClans-DEMO.jar` | Hub de clãs `/clan`, guerras, alianças, chats (`/cc`, `/ally`), upgrades e cofre com `/clan extrato`. |
| `ChiEventos-DEMO.jar` | Minijogos automáticos `/evento`, arenas, placar, modo espectador e editor visual. |
| `ChiTorneios-DEMO.jar` | Competições periódicas `/torneio` por mineração, pesca e abates em ciclos diário/semanal/mensal. |
| `ChiLiga-DEMO.jar` | Liga competitiva de clãs `/liga` com pontuação por temporada e penalidade por punições. |
| `ChiMetaDiaria-DEMO.jar` | Meta coletiva `/meta` com BossBar, Top 10 e bônus de 2x na mineração ao bater 100%. |
| `ChiEnquetes-DEMO.jar` | Votações no jogo `/votar` e painel administrativo `/enqueteadmin` com recompensa e trava anti-alt. |
| `ChiMissoes-DEMO.jar` | Quadro de missões diárias/semanais `/missoes` e contratos de redenção de clã `/redencao`. |
| `ChiPass-DEMO.jar` | Passe de temporada `/pass` com níveis, coleção e loja interna. |
| `ChiVIP-DEMO.jar` | Menu `/vip`, ativação por chave `/usarchave`, cor no chat `/corchat` e agendamento `/agendarvip`. |
