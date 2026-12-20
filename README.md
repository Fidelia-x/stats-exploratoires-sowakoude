# Les centrales électriques du monde : taille, âge et combustible

**Équipe :** Fidélia SOWAKOUDE · Statistiques exploratoires · décembre 2026

**Jeu de données :** centrales électriques du monde ([fiche](catalogue/centrales/FICHE.md))

## Question

J'ai voulu comprendre comment le parc mondial de centrales électriques varie selon le type d'énergie et la région du monde. Trois questions de départ :

1. L'année de mise en service (`annee_mise_en_service`) varie-t-elle selon la région du monde ?
2. La puissance installée (`puissance_mw`) diffère-t-elle selon le combustible ?
3. La répartition des combustibles diffère-t-elle selon la région ?

## Jeu de données

*Global Power Plant Database* du World Resources Institute (2021), sous licence CC BY 4.0 : une compilation de bases nationales, de données d'entreprises et de wikis collaboratifs. Une ligne correspond à une centrale électrique. Après la préparation, j'ai gardé 34 932 centrales sur 34 936 : seules 4 lignes sans région ont été retirées. La question 1 porte sur les 17 446 centrales dont l'année de mise en service est connue.

## Reproduire l'analyse

```bash
git clone https://github.com/Fidelia-x/stats-exploratoires-sowakoude.git
cd stats-exploratoires-sowakoude
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **La puissance dépend fortement du combustible.** La puissance médiane est de 1 888 MW pour une centrale nucléaire, contre 5,8 MW pour une centrale solaire. Une ANOVA sur le logarithme de la puissance donne p < 0,001 et η² = 0,37, un effet fort : le combustible explique environ 37 % de la variabilité.
2. **L'âge du parc dépend de la région, mais surtout du combustible.** Pour l'hydraulique, l'année médiane de mise en service est 1965 en Europe, contre 1979 dans les Amériques et 2002 en Asie. Pour le solaire (2013 contre 2016) et le charbon (1978 contre 1980), l'Europe et les Amériques ont presque le même âge : une partie des différences entre régions vient du mélange de combustibles.
3. **Le mélange de combustibles diffère d'une région à l'autre, mais modérément.** Le charbon représente 18 % des centrales en Asie, contre 4 % en Europe. Un test du khi-deux donne p < 0,001 et un V de Cramér de 0,20, un lien faible à moyen : l'hydraulique et le solaire sont présents dans toutes les régions.

![Puissance installée selon le combustible](figures/puissance_par_combustible.png)

*Lecture : sur une échelle logarithmique, les centrales nucléaires, au charbon et au gaz ont des puissances médianes de 150 à 1 900 MW. Les centrales solaires, hydrauliques et éoliennes restent sous 30 MW. Les boîtes se chevauchent : certaines grandes centrales hydrauliques dépassent des centrales au charbon.*

## Limites

- **Couverture inégale de la base.** Les Amériques et l'Europe représentent 73 % des lignes, l'Afrique moins de 2 %. Les fréquences décrivent la base, pas le parc mondial réel. La base date de 2021, donc les centrales plus récentes manquent.
- **Des valeurs manquantes qui ne sont pas dues au hasard.** L'année de mise en service manque pour 50 % des centrales : 76 % en Europe et 93 % en Océanie, contre 18 % dans les Amériques. La question 1 repose donc sur un sous-ensemble déséquilibré, avec seulement 39 centrales en Océanie.
- **Des centrales comptées, pas des mégawatts.** Toutes les analyses comptent des centrales : une petite installation solaire pèse autant qu'une centrale nucléaire. Pondérer par la puissance donnerait une autre image du mix énergétique.
- **Des liens, pas des causes.** Avec près de 35 000 centrales, presque tout écart est significatif : c'est la taille de l'effet qui dit s'il est important. Des variables absentes du fichier, comme la politique énergétique ou les ressources naturelles, peuvent expliquer les différences entre régions.

## Répartition du travail

J'ai réalisé le projet seule.

## Usage de l'IA

J'ai utilisé **Claude (Anthropic)**, via Claude Code dans VS Code, comme aide tout au long du projet :

- Vérifier la présentation du jeu de données et les types de variables, et ajouter une troisième question de type qualitative × qualitative.
- Proposer les croisements, la variable confondante (le combustible)
- Proposer des pistes de rédaction pour la conclusion et les limites.

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun en dehors du modèle du cours. L'aide de l'IA est décrite dans la section *Usage de l'IA*.
