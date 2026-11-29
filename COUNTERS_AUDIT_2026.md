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
