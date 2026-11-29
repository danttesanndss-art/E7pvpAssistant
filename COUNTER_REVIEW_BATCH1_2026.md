# Revisão de counters — Lote 1 (29/11/2026)

## Escopo

Revisão individual de 19 alvos prioritários do meta RTA atual: os heróis mais selecionados e/ou relevantes na semana de 22–28/11/2026 (Champion+), além de Notos e novos heróis de alta prioridade. Foram comparadas as relações atuais do app com as listas “Best counters”, “Countered by” e/ou “Falls to” de guias e estatísticas recentes.

**Critério usado:** apenas heróis explicitamente classificados nas listas de counters ou com confronto direto muito desfavorável ao alvo foram mantidos em `list2` (direto/forte). Os demais counters anteriormente classificados como diretos foram rebaixados para `list1` (situacional/não confirmado), não apagados. Isso é conservador: o guia externo pode não listar toda resposta viável.

## Correção de cadastro de heróis

A base de heróis de CeciliaBot continha dois registros cujos campos internos `_id` e `name` estavam sobrescritos como Uncharted Pioneer Politis:
- `bunny-girl-mafia-yufine` (ID c7016) → Bunny Girl Mafia Yufine, Ice Knight.
- `bunny-girl-maid-cecilia` (ID c5002) → Bunny Girl Maid Cecilia, Earth Soul Weaver.

Os dois registros foram corrigidos no fallback local e no tratamento dos dados carregados online. Agora os 393 registros têm chave externa igual ao `_id` interno, sem chaves duplicadas.

## Counters diretos/fortes mantidos após verificação

### Notos

Counters diretos/fortes confirmados na fonte: Hecate, Commander Pavel, Monarch of the Sword Iseria, Midnight Gala Lilias, Empyrean Ilynav, Urban Shadow Choux, Bunny Girl Mafia Yufine, Lisette, Faithless Lidica, Briar Witch Iseria, Aki.

### Rhianna and Luciella

Counters diretos/fortes confirmados na fonte: Frieren, Perfumer Byblis, Haru, Shepherd of the Dark Diene, Boss Arunka, Genesis Ras, Little Queen Charlotte, Setsuka, Briar Witch Iseria, Tori, Midnight Gala Lilias, Saria.

### Shepherd of the Dark Diene

Counters diretos/fortes confirmados na fonte: Ivana, Hecate, Genesis Ras, Veronica, Ruele of Light, Perfumer Byblis, Frieren, School Nurse Yulha, Mort, Notos, Faithless Lidica, Setsuka.

### Uncharted Pioneer Politis

Counters diretos/fortes confirmados na fonte: Lady of the Scales, Spirit Eye Celine, Lisette, School Nurse Yulha, Ruele of Light, Genesis Ras, Frieren, Young Senya.

### Harsetti

Counters diretos/fortes confirmados na fonte: Little Queen Charlotte, Dark Corvus, Top Model Luluca, Lisette, Mei Lin.

### Lady of the Scales

Counters diretos/fortes confirmados na fonte: Bystander Hwayoung, Ivana, Rhianna and Luciella, Hecate, Commander Pavel, Veronica, Harsetti, Aube, Politis, Dark Corvus, Little Queen Charlotte, Mort.

### Estelle

Counters diretos/fortes confirmados na fonte: Bystander Hwayoung, Ivana, Rhianna and Luciella, Hecate, Midnight Gala Lilias, Mort, Harsetti, Faithless Lidica, Straze, Summer Break Charlotte, Desert Jewel Basar, Frieren.

### Arbiter Vildred

Counters diretos/fortes confirmados na fonte: Briar Witch Iseria, Hecate, Dark Corvus, Little Queen Charlotte, Top Model Luluca, Bystander Hwayoung, Setsuka, Lone Wolf Peira, Elena, Aram, Vildred, Empyrean Ilynav.

### Boss Arunka

Counters diretos/fortes confirmados na fonte: Dark Corvus, Little Queen Charlotte, Top Model Luluca, Setsuka, Lone Wolf Peira, Frieren, Genesis Ras, Mort, Elvira, Notos, Monarch of the Sword Iseria, Perfumer Byblis.

### Perfumer Byblis

Counters diretos/fortes confirmados na fonte: Aram, Schniel, Ivana, Setsuka, Desert Jewel Basar, Lone Wolf Peira, Lisette.

### Tidal Rift Elvira

Counters diretos/fortes confirmados na fonte: Lady of the Scales, Shepherd of the Dark Diene, Perfumer Byblis, Genesis Ras, Frieren, Mort, Aram, Lisette, Wanderer Silk, Silver Blade Aramintha.

### Zio

Counters diretos/fortes confirmados na fonte: Harsetti, Belian, Disciplinary Prefect Aria, Sea Phantom Politis, Aube, Politis, Tori, Midnight Gala Lilias, Abyssal Yufine, Aki, Genesis Ras, Afternoon Soak Flan.

### Belian

Counters diretos/fortes confirmados na fonte: Notos, Faithless Lidica, Ivana, Aram, Schniel, Infinite Horizon Achates, Genesis Ras, Mort, Maid Chloe, Chaos Sect Axe, Elena, Lisette.

### Aubade Ludwig

Counters diretos/fortes confirmados na fonte: Belian, Disciplinary Prefect Aria, Sea Phantom Politis, Shepherd of the Dark Diene, Lady of the Scales, Genesis Ras, Frieren, School Nurse Yulha, Mort, Vildred, Tidal Rift Elvira, Lisette.

### Midnight Gala Lilias

Counters diretos/fortes confirmados na fonte: Setsuka, Lone Wolf Peira, Boss Arunka, Frieren, Aube, Lidica, Salome, Moon Bunny Dominiel, Ruele of Light, Spirit Eye Celine, Blooming Lidica, Tori.

### Monarch of the Sword Iseria

Counters diretos/fortes confirmados na fonte: Mort, Harsetti, Straze, Faithless Lidica, Summer Break Charlotte, Eye of the Abyss Fumyr, Aubade Ludwig, New Moon Luna, Silver Blade Aramintha, Argent Waves Hwayoung, Lidica, Lisette.

### New Moon Luna

Counters diretos/fortes confirmados na fonte: Harsetti, School Nurse Yulha, Genesis Ras, Chaos Sect Axe, Uncharted Pioneer Politis, Ruele of Light, Frieren, Aube, Requiem Roana, Politis, Successor Taeyou, Afternoon Soak Flan.

### Bunny Girl Mafia Yufine

Counters diretos/fortes confirmados na fonte: Silver Blade Aramintha, Holiday Yufine, Apocalypse Ravi, Lisette, Lethe.

### School Nurse Yulha

Counters diretos/fortes confirmados na fonte: Briar Witch Iseria, Hecate, Dark Corvus, Desert Jewel Basar, Little Queen Charlotte, Elvira, Festive Eda, Argent Waves Hwayoung, Top Model Luluca, Kawerik, Bystander Hwayoung, Faithless Lidica.

## Notas de incerteza

- **Bunny Girl Maid Cecilia:** sem counters diretos publicados e com amostra competitiva ainda recente; não foram inventados matchups.
- **Possíveis:** qualquer matchup não confirmado na lista direta permanece em `list1`. Um herói pode ser forte em uma composição específica sem ser um counter universal.
- **RTA win rate:** foi usado como evidência de confronto direto, não como critério único. Matchups com poucas partidas ou com dependência de draft/build não devem ser tratados como conclusivos.
- **Fontes comunitárias:** Epic Helper e Epic7RTAStats são sites independentes/fan-made, não dados ou recomendações oficiais de Smilegate.

## Fontes

- Meta semanal Champion+ (22–28/11/2026): https://www.epic7rtastats.com/meta
- Notos: https://epic7helper.com/hero/notos/counters
- Rhianna and Luciella: https://epic7helper.com/hero/rhianna-and-luciella/counters
- Shepherd of the Dark Diene: https://epic7helper.com/hero/shepherd-of-the-dark-diene/counters
- Uncharted Pioneer Politis: https://epic7helper.com/hero/uncharted-pioneer-politis/counters
- Harsetti: https://epic7helper.com/hero/harsetti/counters — Best counters inclui Bunny Girl Mafia Yufine
- Lady of the Scales: https://epic7helper.com/hero/lady-of-the-scales/counters
- Estelle: https://epic7helper.com/hero/estelle/counters
- Arbiter Vildred: https://epic7helper.com/hero/arbiter-vildred/counters
- Boss Arunka: https://epic7helper.com/hero/boss-arunka/counters
- Perfumer Byblis: https://epic7helper.com/hero/perfumer-byblis/counters
- Tidal Rift Elvira: https://epic7helper.com/hero/tidal-rift-elvira/counters
- Zio: https://epic7helper.com/hero/zio/counters
- Belian: https://epic7helper.com/hero/belian/counters
- Aubade Ludwig: https://epic7helper.com/hero/aubade-ludwig
- Midnight Gala Lilias: https://epic7helper.com/hero/midnight-gala-lilias
- Monarch of the Sword Iseria: https://epic7helper.com/hero/monarch-of-the-sword-iseria
- New Moon Luna: https://epic7helper.com/hero/new-moon-luna
- Bunny Girl Mafia Yufine: https://epic7helper.com/hero/bunny-girl-mafia-yufine
- School Nurse Yulha: https://epic7helper.com/hero/school-nurse-yulha/counters


### Correção adicional: Harsetti
A lista de melhores counters de Harsetti inclui explicitamente **Bunny Girl Mafia Yufine** (além de Little Queen Charlotte, Dark Corvus, Top Model Luluca, Lisette e Mei Lin). Essa relação foi incluída como direta/forte no `list2` de Bunny Girl Mafia Yufine. Fonte: https://epic7helper.com/hero/harsetti/counters.
