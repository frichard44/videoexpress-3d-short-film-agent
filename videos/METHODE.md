# Méthode : ce qui a été appris en décembre 2026

Complète [SKILL.md](../SKILL.md). En cas de différence, suivre les choix ci-dessous, plus récents.

## Choix permanents de François
- Type de personnage et d'image toujours sur **3D**, y compris « Reference Photo Type » dans First/Last Frame (« Human » par défaut).
- Zoé garde toujours le même visage.
- Plume est mince, à la taille d'un vrai chat. Yeux verts ronds et grands ouverts, visage surtout noir, roux au front, bande blanche jusqu'au museau, poitrail blanc, quatre pattes à bouts blancs.
- Image nette, couleurs naturelles, pas jaunes.
- Ne jamais recréer un personnage qui existe déjà dans la médiathèque.
- Montrer chaque clip avec l'image de la scène suivante. N'animer une image qu'après son accord.
- Sauvegarde et export seulement à sa demande.

## Ce qui marche
- **Image :** choisir Image Type 3D avant d'ouvrir le sélecteur d'images. Référence 1 = fiche des personnages, référence 2 = produit nettoyé. Décrire la tenue et le décor dans le prompt.
- **Ressemblance de Plume :** la fiche Zoé + Plume seule ne suffit pas. Décrire son pelage dans le prompt, ou la corriger avec Smart Edit et l'image `Plume` en référence 2.
- **Caméra :** « static locked-off camera on a tripod: no zoom, no push-in, no pan, no cut », avec la liste de ce qui doit rester visible.
- **Lèvres de Zoé :** visage tourné vers le spectateur, « lips, jaw and cheeks move widely on every syllable ».
- **Réplique entière :** demander « whole sentence to the very last word » et vérifier que le son retombe avant la fin du clip.
- **Prononciation :** repérer d'avance les mots à risque et les écrire comme ils se disent. « Plaid » s'écrit « plède » dans la réplique envoyée à VideoExpress. Ajouter au prompt vidéo : « The word 'plède' is pronounced with an open 'è' and a clearly audible final 'd', rhyming with the French word 'aide'. »
- **Personnage muet :** préciser qu'il garde les lèvres fermées et ne rit pas, sinon il semble parler.
- **Voix de Plume :** « very high-pitched, cute and expressive cat voice, a high-pitched little talking cat timbre, mischievous and smug tone. No deep voice, no gruff voice. » Garder la même description dans toutes les scènes.
- **Danse :** partir d'une image où Plume est déjà debout, et demander « non-stop, also while the girl is speaking ».
- **Retrouver un prompt :** menu Details du média dans VideoExpress.

## Erreurs à éviter
- « Automatically enhance my image prompt » se recoche pendant la saisie : le décocher après.
- « slow, gentle push-in », conseillé dans SKILL.md, donne un zoom trop fort qui coupe un personnage : ne plus l'écrire.
- Ctrl+A dans un champ vide peut ajouter un « a » au début du prompt ou de la réplique : relire les champs avant Create.
- VideoExpress n'a pas de bibliothèque musicale, et AI Sound Maker crée 7 s au maximum : prévoir la musique à part.
- « Share this in the public gallery » est coché par défaut : le décocher.
- Une scène entière en référence 1 recopie sa pose et son cadrage : repartir de la fiche des personnages.
- Smart Edit garde la dominante jaune et la taille des sujets : corriger les couleurs et le cadrage hors de Smart Edit, puis réimporter l'image.
- Les essais rejetés de chaque scène sont notés dans le storyboard de la vidéo.
