# SHEKELOR-data

Cenu dati SHEKELOR ekrānam (LilyGO T-Display-S3). Failus automātiski atjauno GitHub Action no
SHEKELOR repozitorija; ar roku tos nemaina.

| Fails | Saturs | Atjauno |
|---|---|---|
| `fuel.json` | Degvielas stacijas Latvijā ar cenām (LPG, 95, 98, dīzelis) | ik pēc 2 h |
| `prices.json` | Kurināmais (malka, briketes, granulas, dabasgāze), pārtika, elektropreces | ik pēc 6 h |
| `electricity.json` | Nord Pool elektrības cena LV (rezerve web versijai) | ik pēc 2 h |

Ierīce lasa `https://raw.githubusercontent.com/komuna7/SHEKELOR-data/main/fuel.json` un
`prices.json` no tās pašas mapes.

Avoti: degvielas tīklu mājaslapas un OpenStreetMap; ss.lv sludinājumi (malka, briketes, granulas),
Eurostat `nrg_pc_202` (dabasgāze), Barbora (pārtika), RD Electronics (elektropreces), Elering
(elektrība). Cenas ir informatīvas, bez garantijas.
