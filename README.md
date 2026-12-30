# Biwaire Village Champignon Card

Un village de maisons-champignons avec son moulin, qui **vit avec la météo, l'heure et ton énergie**. Le décor change tout seul : jour, nuageux, coucher de soleil, pluie, orage, neige, nuit. Du **1er décembre au 6 janvier**, le village se pare de ses décorations de Noël.

![Aperçu](images/apercu.jpg)

La carte reprend tout le fonctionnement de la **Biwaire Maison Card** : mêmes tuiles en haut (Solaire, Maison, Batteries, Extérieur, Réseau, jusqu'à 3 voitures, ECS, chauffage, piscine, caméras), mêmes panneaux au toucher, même détection automatique.

✍️ Carte créée par Damien (Biwaire).

## Nouveautés 1.6.0

![Tuiles : lumières, cartes liées](images/apercu-nouveautes-1.6.jpg)

- **Barre de tuiles comme la Système Solaire** : une seule ligne, flèches pour faire défiler, bouton menu pour les lumières et prises, appui long puis glisser pour changer l'ordre ou poser une tuile où tu veux.
- **Tuiles à cacher** : coche dans l'éditeur celles dont tu n'as pas besoin.
- **Lumières et prises** : une tuile pour tout allumer, éteindre, régler la luminosité et la couleur.
- **Cartes liées** : des tuiles qui ouvrent une autre carte sans quitter celle-ci.
- **Transparence** des tuiles réglable.

👥 Groupe Facebook : [Cartes Home Assistant et entraide Biwaire & Tazzdel](https://www.facebook.com/share/g/1CZotd3ZxV/)

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/biwaire-village-champignon-card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

```yaml
type: custom:biwaire-village-champignon-card
```

Laisse la détection automatique faire, puis corrige dans l'éditeur visuel ou en YAML les capteurs qui ne sont pas bons.

Pour reprendre ta carte Maison : copie sa configuration et remplace seulement la ligne `type:`.

## Ce qui s'anime

- **Le moulin** tourne de plus en plus vite quand ta production solaire monte (et plus vite encore par vent fort ou orage).
- **La fumée des cheminées** est plus épaisse quand la consommation de la maison est élevée ; elle est teintée selon l'heure (bleutée la nuit, dorée au coucher du soleil) et soufflée par le vent.
- **La pluie, la neige et les éclairs** sont animés par la carte. En cas d'orage, des éclairs et un flash illuminent le village.
- **Le décor** suit la météo de ta carte (`weather:`) et la position du soleil (`sun.sun`). Il se fond doucement d'une scène à l'autre.

Toutes les animations se mettent en pause quand la carte n'est pas visible à l'écran.

```yaml
effects: true     # false : plus de pluie, neige ni éclairs
mill: true        # false : moulin immobile et masqué
smoke: true       # false : pas de fumée
noel: true        # false : jamais de décor de Noël
scene: auto       # ou jour, nuageux, coucher, pluie, orage, neige, noel, nuit_claire… pour forcer une scène
```

Tu peux aussi remplacer une photo du décor par la tienne :

```yaml
images:
  jour: /local/village/jour.jpg
```

## Musique de Noël

Tu peux ajouter une musique de fond. Elle ne démarre pas toute seule (les navigateurs et l'application Home Assistant l'interdisent) : un bouton 🔇 / 🔊 apparaît en bas à droite, au-dessus du bouton plein écran. Appuie dessus pour lancer ou couper la musique. Quand elle joue, un curseur de volume apparaît au-dessus du bouton.

1. Choisis une musique dont tu as le droit de te servir (libre de droits ou à toi) : la carte n'en contient aucune.
2. Mets le fichier (mp3, ogg ou wav) dans le dossier `/config/www` de Home Assistant.
3. Indique son adresse dans la carte :

```yaml
music: /local/noel.mp3
music_volume: 40          # volume de départ, de 0 à 100 (40 par défaut)
music_noel_only: true     # true : le bouton n'apparaît que du 1er décembre au 6 janvier
```

La musique tourne en boucle. Le volume et l'état (allumée ou coupée) sont mémorisés sur l'appareil, mais au rechargement de la page il faut un premier toucher sur la carte pour qu'elle reprenne. Sur un écran mural, le son peut se couper quand l'écran se met en veille.

## Déplacer les tuiles

Appui long sur une tuile puis glisser :

- **dans la ligne du haut**, elle va à la place visée (les deux tuiles s'échangent si elle est occupée) ;
- **ailleurs sur l'image**, elle reste où tu la poses.

Les autres tuiles ne bougent pas : la place quittée reste vide, par exemple devant les ailes du moulin. Le bouton ↺ remet tout en place. La position est enregistrée sur chaque appareil.

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant l'auteur et sous la même licence.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.

## 💬 Communauté

Une question, une idée, besoin d'aide ? Rejoins le groupe Facebook **Cartes Home Assistant et entraide Biwaire & Tazzdel** : https://www.facebook.com/share/g/1CZotd3ZxV/
