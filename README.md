# gensrpg-media

Second site GitHub Pages de GenSrpG, réservé aux médias : <https://slyen4425-cloud.github.io/gensrpg-media/>.
Même origine que la PWA, donc pas de blocage CORS.

Aucun média n'est rangé dans Git. Le workflow `publish.yml` lit les pins du Hub au commit indiqué dans `source.json`, télécharge les packs Release et le catalogue officiel, vérifie les empreintes et publie.

## Ajouter un pack de créature
1. Dans le Hub : ajouter le pin `release-packs/<pack>.json` et les pins habituels, sur une branche.
2. Ici : PR qui met le SHA de ce commit du Hub dans `source.json`, puis fusion quand la CI est verte.
3. Vérifier que le site médias est republié, puis fusionner la PR du Hub.

## Limite
Un site Pages fait au plus 1 Go ; la construction s'arrête à 900 Mo. Quand il est plein, créer un second dépôt de médias (voir `docs/GENSRPG_CHARTE.md` du Hub).
