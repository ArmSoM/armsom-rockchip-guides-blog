---
title: Crème à braser de type 3 ou 4 pour une carte RK3568 ? Vérifiez la plus petite ouverture du pochoir
description: Un pas de 0,65 mm laisse le choix entre deux granulométries. Deux ouvertures de 200 et 185 µm illustrent quand essayer le type 4 et quand consulter le fabricant du pochoir.
excerpt: Un pas de 0,65 mm laisse le choix entre deux granulométries. Deux ouvertures de 200 et 185 µm illustrent quand essayer le type 4 et quand consulter le fabricant du pochoir.
translation_key: rk3568-solder-paste-type-3-or-4
slug: rk3568-solder-paste-type-3-or-4
lang: fr
date: '2026-12-29'
author: ArmSoM Editorial
category: production
products:
- Sige3
tags:
- RK3568
- RK3568B2
- SMT
- SAC305
- BGA
- SPI
image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image_alt: Sur une largeur de 200 µm, cinq grains de type 3 au diamètre maximal dépassent de 25 µm. Avec le type 4, il reste 10 µm.
---

**Si l’ouverture rectangulaire la plus étroite mesure 200 µm de large, commencez les essais de sérigraphie avec le type 4.** Si le même pochoir présente aussi une ouverture de 185 µm, examinez-la d’abord avec le fabricant. Le pas des billes du RK3568 ne permet pas à lui seul de repérer ces deux cas.

La [carte ArmSoM Sige3](https://www.armsom.org/sige3) utilise le RK3568B2, comme le précise sa [documentation matérielle](https://docs.armsom.org/armsom-sige3). Prenons le cas de la présérie d’une carte sur mesure de la même famille. Les deux dimensions sont fictives. Elles ne décrivent ni le pochoir de production de la Sige3 ni des mesures en usine. Si vous achetez une carte assemblée, vous pouvez passer cette étape.

## Quel composant détermine la granulométrie ?

SAC305 indique la composition de l’alliage. Les mentions Type 3 et Type 4 indiquent la granulométrie de la poudre. Deux crèmes SAC305 peuvent donc se comporter différemment à l’impression. Comparez la référence complète au plan du boîtier et consultez le [plan des billes du RK3568](/fr/articles/rk3568-package-pin-reference/). Le pas de 0,65 mm sépare les centres de deux billes voisines. La forme et la largeur des ouvertures ainsi que l’épaisseur locale de la feuille figurent sur le plan du pochoir.

Pour les pas de 0,80 et 0,65 mm, Rockchip indique les types 3 à 4. Pour 0,50 et 0,40 mm, le document indique le type 4. Si un connecteur au pas de 0,40 mm partage la même passe d’impression, essayez donc le type 4 en premier. Vérifiez aussi les ouvertures les plus étroites des connecteurs et des petits composants passifs de cette face.

## Quelle marge reste-t-il sur une largeur de 200 µm ?

Le [guide d’Indium sur les poudres et les pochoirs](https://www.indium.com/wp-content/uploads/2025/03/Powder-Choice-and-Stencil-Design-Guidelines-APPNOTE-97742-A4-R4-1.pdf) (fiche 97742, R4, p. 1) propose un premier contrôle pour les rectangles allongés. Cinq grains au diamètre supérieur de la plage doivent tenir sur le petit côté. Retranchez cinq fois ce diamètre à la largeur. Toutes les valeurs du tableau sont en µm.

| Type | Plage | 5 × max | Marge |
|---|---:|---:|---:|
| Type 3 | 25–45 | 225 | −25 |
| Type 4 | 20–38 | 190 | +10 |

![Sur une largeur de 200 µm, cinq grains de type 3 au diamètre maximal dépassent de 25 µm. Avec le type 4, il reste 10 µm.](/assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp)

*Les pointillés bleus indiquent les bords de l’ouverture. Les cercles représentent le haut de chaque plage granulométrique. Dans la crème, la taille et la disposition des grains varient.*

La tolérance de fabrication peut absorber les 10 µm de marge. Avec une largeur minimale garantie de 188 µm, le calcul donne 188 − 190 = −2 µm. Demandez au fabricant la cote minimale après fabrication et la tolérance associée à la cote nominale de 200 µm. Indium donne des critères distincts pour les ouvertures rondes et carrées. Excluez-les de ce calcul à cinq grains.

## Contrôler les ouvertures rectangulaires avec Python

Filtrez les données du pochoir pour garder les rectangles allongés d’une même face imprimés en une passe. Convertissez les dimensions en micromètres et inscrivez le petit côté en premier dans `rect.csv`. Saisissez 200 pour 0,200 mm. Les deux repères sont fictifs.

```text
ref,short_um,long_um
J1,200,450
U2,185,400
```

Enregistrez ce code dans `check_rect.py`. Il utilise la bibliothèque standard de Python 3.9 ou d’une version ultérieure. Une cote nulle, un carré ou des côtés inversés arrêtent le script au repère concerné. Corrigez le fichier puis relancez la commande.

```python
import csv
from decimal import Decimal

with open("rect.csv", encoding="utf-8-sig", newline="") as f:
    for row in csv.DictReader(f):
        a = Decimal(row["short_um"])
        b = Decimal(row["long_um"])
        if not (a.is_finite() and b.is_finite() and 0 < a < b):
            raise ValueError(row["ref"])
        for grade, d in [(3, 45), (4, 38)]:
            margin = a - 5 * d
            print(row["ref"], f"T{grade}", f"{margin:+f}", "um")
```

Exécutez la commande dans le répertoire contenant les deux fichiers.

```bash
python3 check_rect.py
```

Les nombres signés représentent la marge en micromètres. La sortie utilise `um` pour µm.

```text
J1 T3 -25 um
J1 T4 +10 um
U2 T3 -40 um
U2 T4 -5 um
```

Avec le type 4, il reste 10 µm sur J1 mais il manque 5 µm sur U2. Vérifiez si la largeur de la plage de cuivre a été reprise par erreur, puis contrôlez l’unité et un éventuel amincissement local du pochoir. Celui-ci modifie le démoulage de la crème, mais la marge en largeur reste de −5 µm. Après confirmation des cotes, consultez les deux fournisseurs. Élargir l’ouverture sans évaluer le dépôt risque de créer des ponts de brasure.

## Quand ouvrir un pot sorti du réfrigérateur à 09:00 ?

La fiche RK3568 indique une crème SAC305, une proportion de flux de 10 à 11,5 %, une conservation à 2–10 °C et une remise à température ambiante de 3 à 4 heures. Vérifiez la fiche technique (TDS) du produit, le lot et l’historique de stockage. Pour une sortie à 09:00, prévoyez un contrôle entre 12:00 et 13:00. Laissez le pot fermé revenir naturellement à température ambiante. S’il reste froid, retardez l’ouverture et évitez tout chauffage forcé. Notez les heures de sortie, de contrôle, d’ouverture et de dépôt sur le pochoir. Suivez séparément les durées d’utilisation après ouverture et sur le pochoir. Consultez les [consignes de Kester](https://www.kester.com/Portals/0/Documents/Knowledge%20Base/Kester-Solder-Paste-Handling-Guidelines-Solder-Paste-Americas-EN-24Jun21-RB.pdf?ver=2021-07-01-112336-357), p. 2.

## Quelles preuves conserver après l’essai ?

1. **Mesures par emplacement.** Gardez la même révision de pochoir, les mêmes réglages de racle et les mêmes appuis. Par inspection de la crème à braser (SPI), relevez volume, surface et décalage sur J1, U2 et un groupe témoin. Comparez la série continue à la première carte après un arrêt. Appliquez les critères approuvés pour le produit.
2. **Répartition des défauts.** Si seul U2 manque régulièrement de crème, vérifiez l’obstruction, les parois et le démoulage. Un décalage commun à plusieurs dépôts invite à contrôler le calage et les appuis. Reprenez la méthode de [calcul du transfert de crème](/fr/articles/rk3588-stencil-paste-transfer-spi/) avec vos propres dimensions.
3. **Profil de refusion.** Pour le RK3568 et la SAC305, le document donne 60 à 90 secondes au-dessus de 220 °C et un pic de 245 ± 5 °C. Comparez le profil mesuré sur la carte à la TDS et aux limites thermiques des composants. Ajoutez le profil validé et le relevé d’impression à la [liste de contrôle de production](/fr/articles/rockchip-hardware-production-checklist/).

Référence du composant — Rockchip, *RK3568 Reflow*, fiche publique sans date ni indice de révision, p. 1, §1 sur la crème et §2 sur la refusion CMS. Avant la production, consultez les documents de boîtier et d’assemblage à jour pour la référence exacte du RK3568B2.
