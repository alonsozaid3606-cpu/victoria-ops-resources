# Catalogue CSV PrestaShop : 5 contrôles avant l’import

Cette fiche peut être jointe à une demande de fichier fournisseur. Elle aide à repérer les lignes à vérifier avant un import d’essai, sans modifier la boutique. L’exemple est fictif.

1. **Vérifiez les colonnes et le séparateur.** Partez du modèle d’import correspondant aux produits. Comparez les en-têtes et vérifiez que le séparateur choisi isole correctement chaque colonne.
2. **Confirmez la clé avec l’agence.** Si l’import doit identifier les produits par leur référence, confirmez aussi comment les variantes doivent être repérées. Une référence répétée n’est pas automatiquement une erreur si le mappage l’autorise.
3. **Repérez les clés vides et les doublons.** Si la référence est la clé, signalez les lignes concernées. Ne supprimez pas un doublon sans vérifier l’export source. Conservez les zéros en début de référence.
4. **Contrôlez les champs obligatoires et les prix.** Un prix vide n’est pas un prix à zéro. Vérifiez le format prévu par le mappage avant de corriger les valeurs. La liste des champs obligatoires dépend du type de données importé.
5. **Validez les corrections sur une copie de la boutique.** Regroupez les exceptions par ligne et par colonne, récupérez les corrections à la source, puis essayez d’abord avec un petit lot.

## Essayer sur un exemple fictif

- [CSV fictif de cinq produits](https://vat-csv-import-guide.frozengem1.chatgpt.site/samples/prestashop-example.csv)
- [Rapport d’exceptions de l’exemple](https://vat-csv-import-guide.frozengem1.chatgpt.site/samples/prestashop-example-report.csv)
- [Ouvrir l’exemple dans l’outil gratuit (interface en anglais)](https://vat-csv-import-guide.frozengem1.chatgpt.site/?demo=prestashop&from=github&utm_campaign=catalog_preflight#quick-check). La référence est présélectionnée comme clé. Sur ces cinq produits, l’outil signale une référence répétée et une référence vide. Le rapport d’exemple ajoute deux avertissements de prix, non vérifiés par cet outil.
- [Documentation officielle d’import PrestaShop](https://help-center.prestashop.com/hc/fr/articles/360013254319-Importer-des-produits-depuis-un-fichier)

## Pour une agence qui souhaite déléguer le contrôle

Victoria Ops Tools peut convenir d’une vérification à distance sur un extrait anonymisé : un format, un mappage convenu et un rapport d’exceptions par ligne. Le périmètre et le prix sont convenus avant de commencer. Pas d’accès à la boutique, pas d’import et pas de données clients. Répondez à votre contact Victoria Ops Tools si vous avez déjà échangé par courriel.

Fiche indépendante, sans affiliation avec PrestaShop.
