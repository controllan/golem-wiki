---
title: Wildlife
---

# Wildlife

[All plugins](index.md)

The animals Minecraft lacks: big cats, savanna herds, jungle, wetland and ice dwellers, and sea giants.

![Animals](assets/img/wildlife-animals.png)
![More animals](assets/img/wildlife-more.png)
![Sea animals](assets/img/wildlife-sea.png)

## Animals

| Animal | Behaviour | Biomes |
|---|---|---|
| Lion | Hunts | savanna, savanna plateau, windswept savanna |
| Lioness | Hunts | savanna, savanna plateau, windswept savanna |
| Tiger | Hunts | jungle, bamboo jungle, sparse jungle |
| Puma | Hunts | badlands, wooded badlands, eroded badlands, windswept hills, windswept forest, windswept gravelly hills |
| Snow Leopard | Hunts | snowy slopes, frozen peaks, jagged peaks, grove |
| Crocodile | Hunts | swamp, mangrove swamp |
| Bear | Fights back | forest, taiga, old growth pine taiga, old growth spruce taiga |
| Elephant | Fights back, can be ridden | savanna, savanna plateau, sparse jungle |
| Rhino | Fights back, charges when you come close | savanna, savanna plateau |
| Hippo | Fights back, charges when you come close | swamp, mangrove swamp |
| Gorilla | Fights back | jungle, bamboo jungle |
| Zebra | Peaceful, can be ridden | savanna, savanna plateau, windswept savanna |
| Giraffe | Peaceful | savanna, savanna plateau |
| Antelope | Peaceful | savanna, savanna plateau, windswept savanna |
| Moose | Fights back | taiga, snowy taiga, old growth pine taiga, old growth spruce taiga |
| Kangaroo | Fights back | badlands, wooded badlands |
| Meerkat | Peaceful | desert |
| Flamingo | Peaceful | mangrove swamp |
| Penguin | Peaceful | snowy plains, ice spikes, snowy beach, frozen river, frozen ocean, deep frozen ocean |
| Seal | Peaceful | snowy beach, ice spikes, frozen ocean, deep frozen ocean, cold ocean, deep cold ocean |
| Sea Lion | Fights back | stony shore, beach, cold ocean |
| Shark | Hunts swimmers, fish, seals and penguins in the water | warm ocean, lukewarm ocean, deep lukewarm ocean, ocean, deep ocean |
| Orca | Hunts fish, seals and penguins, leaves players alone unless hurt | cold ocean, deep cold ocean, frozen ocean, deep frozen ocean |
| Whale | Peaceful, blows when it surfaces | ocean, deep ocean, deep cold ocean, deep lukewarm ocean, deep frozen ocean |
| Cheetah | Hunts, sprints fastest of all, leaves players alone unless hurt | savanna, savanna plateau |
| Jaguar | Hunts, swims | jungle, bamboo jungle, mangrove swamp |
| Hyena | Hunts in packs, steals dropped food | savanna, savanna plateau, windswept savanna |
| Eagle | Circles high up and dives on small prey | windswept hills and forest, stony peaks, jagged peaks, meadow |
| Snake | Hisses; its bite poisons | desert, badlands, savanna, jungle |
| Deer | Grazes, bolts early | forest, birch forest, meadow, flower forest |
| Wild Boar | Fights back, charges when you come close | forest, dark forest |
| Raccoon | Sleeps by day, steals dropped food | forest, dark forest, birch forest |
| Squirrel | Runs off and climbs trees | forest, birch forest, old growth birch forest, taiga |
| Hedgehog | Sleeps by day, curls up into prickles | plains, meadow, flower forest, sunflower plains |
| Monkey | Climbs trees, steals dropped food | jungle, bamboo jungle, sparse jungle |
| Koala | Climbs trees, sleeps by day | forest, flower forest |
| Sloth | Very slow, climbs trees, sleeps by day | jungle, bamboo jungle |
| Bison | Grazes in herds, fights back | plains, sunflower plains |
| Ostrich | Runs fast, kicks when you come close | savanna, desert |
| Otter | Floats on its back | river |
| Beaver | Fells trees, builds a lodge and dam | river, taiga |
| Walrus | Basks, fights back | snowy beach, frozen ocean, deep frozen ocean |
| Jellyfish | Drifts; stings with poison | warm ocean, lukewarm ocean, ocean |
| Stingray | Glides over the sea floor; poisons when you come close | warm ocean, lukewarm ocean |

## Playing

- Herds appear in the overworld around players while the `spawn_mobs` game rule
  is on. Explore the biome you want to find them in.
- Predators hunt the peaceful animals, farm animals that carry no name and are
  not leashed, and players who come within 10 blocks. Sneaking hides you until
  you hit them. On peaceful difficulty they leave players alone.
- Animals graze, rest, keep together, and some climb, float, slide on ice or
  breach. Eating dropped food takes one item that has lain for 5 seconds.
- Sharks, orcas and whales need open water (4, 6 and 10 blocks deep).
- Hurt animals that fight back bring their herd with them.
- Right-click a zebra or elephant with a saddle, then again to ride it.
- Every animal has its own calls, for being about, being hurt and dying, in
  place of the base mob's. Most are real recordings, the rest are synthesized.
- Now and then a beaver gnaws down a tree, which stays lying beside a stripped
  stump, or builds a lodge and a dam in the water. It leaves alone anything a
  player placed leaves on, and does nothing while `mob_griefing` is off.
- A hurt animal flashes red; a dead one keels over in a puff of smoke.
- Leads and name tags work. The animals cannot be bred or milked.

## Commands

| Command | Who | Effect |
|---|---|---|
| `/wildlife list` | everyone | The animals and where they live |
| `/wildlife spawn <animal>` | `wildlife.admin` (op level 2) | Spawn one in front of you |
