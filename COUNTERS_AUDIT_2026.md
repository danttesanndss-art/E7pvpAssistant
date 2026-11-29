# E7 PvP Assistant — revisão dos counters (29/11/2026)

## O que foi alterado

- O botão **Load default settings** agora carrega a configuração revisada deste arquivo.
- Atualizei o roster de fallback para os **393 IDs** do HeroDatabase atual.
- Corrigi o registro de **Bunny Girl Maid Cecilia** (ID c5002, 5★ Earth Soul Weaver, signo Cancer/Crab). A entrada atual da base externa estava apontando para Uncharted Pioneer Politis. O ID e o perfil foram conferidos no Epic7RTAStats atual.
- Mantive os dados originais do usuário, os campos `dd` e as relações existentes; normalizei IDs antigos e removi apenas referências que não existem no roster atual.

## Semântica confirmada no código do aplicativo

- `list1` = **Possible good against**: opções situacionais / possíveis matchups.
- `list2` = **Direct counter or strong against**: counters diretos ou respostas fortes.

As listas não foram trocadas em bloco. Os novos candidatos foram reclassificados com essa semântica. Relações suportadas por páginas atuais de matchups foram promovidas para `list2`; possibilidades sem suporte suficiente permaneceram em `list1`.

## Validação estrutural

- Registros finais: **312**.
- Relações em `list1` (situacionais): **3049**.
- Relações em `list2` (diretas/fortes): **850**.
- Pares de direct-counter revisados a partir das páginas de matchup: **195 candidatos antes da deduplicação**.
- Alvos incluídos nesta auditoria: **20**.
- Novos registros de heróis adicionados ao banco do usuário: **nenhum**.
- Referências inválidas: **0**.
- Autorreferências: **0**.
- Alvos duplicados: **0**.
- Relações repetidas entre as duas listas: **0**.

## Critérios de matchup

A revisão prioriza condições de vitória e respostas mecânicas — cleanse/imunidade, dispel, Unhealable, Seal, controle de cooldown, remoção de barreira/buffs, dano em área não direcionado e janelas para burst — em vez de classificar um herói como counter apenas por win rate agregado.

**Notas conservadoras**
- **New Moon Luna:** os candidatos da auditoria que não tinham confirmação específica foram mantidos em `list1`, não promovidos a counter direto.
- **Tactical Archetype Coli:** Perfumer Byblis ficou em `list1`; a fonte consultada descreve arquétipos de counter, mas não confirma Byblis como counter universal nomeada.
- **Bunny Girl Maid Cecilia:** mantida sem counters novos por enquanto. O herói entrou no conjunto de RTA em 26/11/2026; a amostra inicial é curta demais para tratar win rate como prova de matchup.
- **Chaos Sect Axe vs Notos:** não cadastrei Chaos Sect Axe como counter de Notos. As fontes consultadas não sustentam essa leitura; Notos aparece como matchup difícil para Chaos Sect Axe em outra base.

## Fontes principais

As páginas abaixo são guias comunitários de matchup (não material oficial de Smilegate). Servem como evidência secundária, cruzadas com a mecânica dos kits:

- Notos: https://epic7helper.com/hero/notos/counters
- School Nurse Yulha: https://epic7helper.com/hero/school-nurse-yulha/counters
- Chaos Sect Axe: https://epic7helper.com/hero/chaos-sect-axe
- Belian: https://epic7helper.com/hero/belian/counters
- Harsetti: https://epic7helper.com/hero/harsetti/counters
- Perfumer Byblis: https://epic7helper.com/hero/perfumer-byblis/counters
- Estelle: https://epic7helper.com/hero/estelle/counters
- Boss Arunka: https://epic7helper.com/hero/boss-arunka/counters
- Haru: https://epic7helper.com/hero/haru/counters
- Lady of the Scales: https://epic7helper.com/hero/lady-of-the-scales/counters
- Midnight Gala Lilias: https://epic7helper.com/hero/midnight-gala-lilias
- Monarch of the Sword Iseria: https://epic7helper.com/hero/monarch-of-the-sword-iseria
- Aubade Ludwig: https://epic7helper.com/hero/aubade-ludwig
- Rhianna and Luciella: https://epic7helper.com/hero/rhianna-and-luciella/counters
- Shepherd of the Dark Diene: https://epic7helper.com/hero/shepherd-of-the-dark-diene/counters
- Tidal Rift Elvira: https://epic7helper.com/hero/tidal-rift-elvira/counters
- Uncharted Pioneer Politis: https://epic7helper.com/hero/uncharted-pioneer-politis/counters
- Zio: https://epic7helper.com/hero/zio/counters
- Tactical Archetype Coli: https://e7rtabot.com/stats/tactical-archetype-coli
- Meta sazonal / dados RTA: https://www.epic7rtastats.com/meta
- Bunny Girl Maid Cecilia / Hero ID c5002: https://www.epic7rtastats.com/heroes/c5002?lowData=false
- Anúncio oficial de Bunny Girl Maid Cecilia: https://store.steampowered.com/news/app/695940/view/527808689769188061

## Limitações

Counters dependem de build, velocidade, Effect Resistance, artefato, prebans, ordem de draft e composição completa. `list2` significa resposta forte ou direta dentro de drafts plausíveis, não vitória garantida. Relações originais do usuário foram preservadas quando os IDs continuam válidos; listas vazias foram mantidas quando não havia evidência suficiente.


## Correção de direção das relações — 29/11/2026

Foi identificada uma incompatibilidade entre a ficha de configuração e a tela Counterpicks. Na ficha de um herói, `list1` e `list2` indicam os inimigos que **aquele herói consegue enfrentar**. Quando o jogador seleciona um inimigo na tela Counterpicks, o aplicativo procura os outros heróis cujas listas mencionam esse inimigo. Portanto, para cadastrar um counter de Notos, a relação correta é adicionar `notos` à ficha do herói counter — e não colocar o nome do counter na ficha de Notos.

A revisão anterior colocou parte dos candidatos na direção errada. Nesta revisão:
- As **189 relações acrescentadas pela revisão anterior** foram invertidas para a direção esperada pelo aplicativo.
- A ficha de Notos deixou de conter os próprios candidatos que o derrotam; esses candidatos agora referenciam Notos nas suas listas.
- O ranking da tela Counterpicks passou a exigir **85% da maior pontuação** para a faixa “Best”, em vez de 66,7%. Com apenas um inimigo, isso diferencia as respostas diretas (peso 2) das opções possíveis (peso 1,5), evitando que as duas classes apareçam juntas em “Best”.
- A seleção múltipla continua usando pontuação agregada; uma opção situacional que cobre vários inimigos ainda pode subir no ranking total.

### Notos — classificação atualizada

**Counter direto/forte (`list2` do próprio counter):** chaos-sect-axe, kawerik, lua, faithless-lidica, lisette, commander-pavel, briar-witch-iseria, aki, bunny-girl-mafia-yufine, school-nurse-yulha, estelle, arbiter-vildred, hecate.

**Possíveis / condicionais (`list1` do próprio counter):** monarch-of-the-sword-iseria, midnight-gala-lilias, empyrean-ilynav, urban-shadow-choux, setsuka, assassin-cartuja, zahhak, destina, abigail.

A inclusão de Chaos Sect Axe, Kawerik e Lua como respostas diretas considera a manipulação de cooldown: discussões recentes descrevem que os resets impedem Notos de manter ou reativar a postura/Santuário de Batalha. Faithless Lidica também aparece em matchups atuais. Estelle, School Nurse Yulha e Arbiter Vildred foram mantidos pelo contra-jogo específico relatado em guia de kit. As opções situacionais têm sustentação menos uniforme e não foram promovidas a diretas.

**Fontes consultadas para Notos**
- Epic Helper — counters e matchups atuais: https://epic7helper.com/hero/notos/counters
- Epic Helper — página de Notos e dados de confrontos: https://epic7helper.com/hero/notos
- Epic7Tools — counters por mecânica: https://epic7tools.dev/heroes/notos/
- Reddit r/EpicSeven — discussão de 11/11/2026 sobre Chaos Sect Axe, Kawerik, Lua e reset de cooldown: https://www.reddit.com/r/EpicSeven/comments/1xt2ynh/notos-rant/
- Discussão de 03/11/2026 sobre Axe God e Kawerik contra Notos: https://www.reddit.com/r/EpicSeven/comments/1xmknqt/how_we_beating_these_notos_teams_on_foundry/

Counters diretos não significam vitória garantida: velocidade, Effect Resistance, soulburn, artefatos, apoio do time inimigo e ordem de draft ainda podem alterar o resultado.


## Revisão em lote — 29/11/2026

Lote 1 revisou 19 alvos prioritários com guias de matchup e amostras RTA recentes. Os counters explícitos foram mantidos em `list2`; relações diretas sem confirmação nos guias foram rebaixadas para `list1`, preservando-as como situacionais. Cadastro externo corrigido para Bunny Girl Mafia Yufine (c7016) e Bunny Girl Maid Cecilia (c5002). Relatório completo: `COUNTER_REVIEW_BATCH1_2026.md`.


Correção posterior do Lote 1: Bunny Girl Mafia Yufine foi incluída entre os counters diretos/fortes de Harsetti conforme a lista atual “Best counters” do Epic Helper.


## Revisão em lote — Lote 2 (29/11/2026)

Mais oito alvos foram revisados: Navy Captain Landy, Spirit Eye Celine, Abyssal Yufine, Hellion Lua, Death Dealer Ray, Frieren, Remnant Violet e Aria. Relações ausentes das listas atuais de Best counters/Countered by foram rebaixadas de diretas para situacionais. Aria foi mantida com relações situacionais devido à amostra muito pequena (45 jogos e <0,1% de uso na página atual). Relatório: `COUNTER_REVIEW_BATCH2_2026.md`.


## Revisão em lote — Lote 3 (29/11/2026)

Mais sete alvos foram revistos: Celine, Peira, Milim, Blood Moon Haste, Savior Adin, Jenua e Specter Tenebria. Relações diretas antigas ausentes das listas atuais “Countered by” foram rebaixadas para situacionais; relações nomeadas nas listas atuais foram mantidas/promovidas a diretas. Milim, Peira e Specter Tenebria têm amostras reduzidas e foram sinalizados com baixa confiança estatística. A revisão também acrescentou Maid Chloe e Argent Waves Hwayoung como counters diretos de Uncharted Pioneer Politis, pois a página atual explicitamente os lista. Relatório: `COUNTER_REVIEW_BATCH3_2026.md`.


## Revisão em lote — Lote 4 (29/11/2026)

Mais oito alvos revistos: Top Model Luluca, Apocalypse Ravi, Briar Witch Iseria, Setsuka, Choux, Violet, Ambitious Tywin e Last Rider Krau. Violet e Ambitious Tywin foram mantidos com counters situacionais por amostragem insuficiente. Last Rider Krau recebeu três opções situacionais de E7 RTA Bot (Arowell, Conqueror Lilias e Savior Adin), com ressalva de amostra reduzida. Relatório: `COUNTER_REVIEW_BATCH4_2026.md`.


## Revisão em lote — Lote 5 (29/11/2026)

Mais oito alvos revistos: Laia, Lone Crescent Bellona, Twisted Eidolon Kayron, Holiday Yufine, Kise, Charlotte, Maid Chloe e Destina. Laia, Kise e Destina foram mantidos com counters situacionais devido à amostra muito baixa. O nome “Elvira” na página de Destina foi resolvido para o herói Elvira (Ice Thief), não Tidal Rift Elvira. Relatório: `COUNTER_REVIEW_BATCH5_2026.md`.


## Revisão em lote — Lote 6 (29/11/2026)

Mais oito alvos revistos: Dragon Bride Senya, Martial Artist Ken, Sylvan Sage Vivian, Afternoon Soak Flan, Landy, Mediator Kawerik, Ran e Sage Baal & Sezan. MA Ken, Sylvan Sage Vivian e Mediator Kawerik ficaram conservadores em `list1` por amostragem pequena. Relatório: `COUNTER_REVIEW_BATCH6_2026.md`.


## Revisão em lote — Lote 7 (29/11/2026)

Oito alvos revistos: Specimen Sez, ae-KARINA, Commander Pavel, Lionheart Cermia, Mort, Conqueror Lilias, Designer Lilibet e Eternal Wanderer Ludwig. Para ae-KARINA não foram identificados counters nomeados no guia atual e a amostra é de 15 jogos; todas as relações directas anteriores foram rebaixadas para situacionais, sem inventar nomes. Relatório: `COUNTER_REVIEW_BATCH7_2026.md`.


## Revisão em lote — Lote 8 (29/11/2026)

Mais oito alvos revistos: Ravi, Silver Blade Aramintha, Urban Shadow Choux, Zahhak, Alencia, Archdemon's Shadow, Architect Laika e Command Model Laika. Silver Blade Aramintha, Urban Shadow Choux, Archdemon's Shadow e Architect Laika foram atualizados com as listas nominativas “Countered by”. Ravi, Zahhak e Command Model Laika ficaram em possíveis devido a amostras pequenas; Alencia teve as relações diretas rebaixadas porque a página atual não nomeia counters específicos. Relatório: `COUNTER_REVIEW_BATCH8_2026.md`.


## Revisão em lote — Lote 9 (29/11/2026)

Mais oito alvos revistos: Genesis Ras, Diene, Politis, Seaside Bellona, Solitaria of the Snow, Witch of the Mere Tenebria, Dark Corvus e ae-WINTER. Counters nomeados foram aplicados em `list2` para seis alvos. Seaside Bellona foi mantida conservadora por apenas 66 partidas; ae-WINTER não tem counters hero-específicos nomeados na fonte atual, então as relações diretas antigas foram rebaixadas para possíveis. Relatório: `COUNTER_REVIEW_BATCH9_2026.md`.


## Revisão em lote — Lote 10 (29/11/2026)

Mais oito alvos revistos: Roy Mustang, Shalltear, Cidd, Fairytale Tenebria, Faithless Lidica, Fallen Cecilia, Tempest Surin e Basar. Cidd, Faithless Lidica, Fallen Cecilia e Basar foram alinhados às listas nominativas “Countered by”. Roy Mustang, Shalltear e Fairytale Tenebria foram mantidos como situacionais devido a amostras de 6, 16 e 13 partidas, respectivamente. Tempest Surin ficou conservadora porque a fonte atual disponível para Surin corresponde a outra variante. Relatório: `COUNTER_REVIEW_BATCH10_2026.md`.


## Revisão em lote — Lote 11 (29/11/2026)

Mais oito alvos revistos: Last Piece Karin, Lone Wolf Peira, Senya, Straze, Bystander Hwayoung, Closer Charles, Festive Eda e Nahkwol. Lone Wolf Peira, Straze, Bystander Hwayoung e Festive Eda foram alinhados às listas nominativas atuais. Last Piece Karin e Senya têm amostras de 26 e 28 partidas; Nahkwol tem 272 e <0,1% de pick rate; ficaram situacionais. Closer Charles não tem fonte atual confiável, então ficou em revisão situacional. Relatório: `COUNTER_REVIEW_BATCH11_2026.md`.
