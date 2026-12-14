# Veille hebdomadaire

Dernier relevé : 2026-12-14

| Élément | Version relevée |
|---|---|
| Dynamic Conditions d'origine (RTO GmbH) | 1.7.5 (dernière mise à jour 2025-02-11) |
| WordPress | 7.2 |
| Elementor | 4.4.3 (2026-12-08) |
| Elementor Pro | 4.4.3 (2026-12-08) |
| Notre fork | 1.8.3 |

Résultat : **aucun problème critique ni important**. Les points mineurs déjà connus restent valables (liste plus bas), sans correction. Le fork est compatible avec WordPress 7.2 et Elementor / Elementor Pro 4.4.3.

**Audit incomplet sur deux points** (voir « Limites de l'audit »).

## Ce qui a changé depuis le 2026-12-07

- **WordPress 7.2** (nouvelle version majeure) : toutes les fonctions et tous les filtres WordPress utilisés par le fork existent toujours dans le code de la 7.2, sans dépréciation (affichage, dates, shortcodes, mise à jour depuis GitHub : `update_plugins_github.com`, `plugins_api`, `upgrader_source_selection`, `upgrader_process_complete`). Elementor 4.4.x annonce aussi la compatibilité avec WordPress 7.2.
- **Elementor 4.4.3** : code comparé à la 4.4.2. Les changements touchent surtout « Agent Ready », l'import/export, les fichiers et des renforcements d'échappement (`includes/frontend.php`, `includes/controls/media.php`). Tous les hooks, classes, constantes et méthodes Elementor utilisés par le fork sont présents et non dépréciés (rendu `elementor/frontend/before_render` et `after_render`, ajout des contrôles `after_section_end`, balises dynamiques `elementor/dynamic_tags/register`, `Controls_Manager`, catégories de balises, modes édition et aperçu).
- **Elementor Pro 4.4.3** (changelog public) : corrections sur les liens de popups et off-canvas dans les pages Atomic, les mises à jour de Pro et les formulaires Atomic. Rien qui touche les balises dynamiques ni le filtrage des popups utilisés par le fork. À tester par prudence : une popup masquée par une condition sur une page Atomic.
- Dynamic Conditions d'origine : toujours 1.7.5. Le code du fork n'a pas changé depuis la semaine dernière.

## Points audités

- Failles publiques de Dynamic Conditions (Patchstack, WPScan, NVD) : toujours une seule, CVE-2025-22642 (XSS, versions ≤ 1.7.4). **Corrigée dans le fork** : les trois sorties concernées sont échappées (`includes/class-public.php` lignes 116, 122 et 129). Vérifié à nouveau le 2026-12-14 (Patchstack, WPScan et NVD consultés : rien de nouveau ; correctif toujours présent dans le code du fork, comparé de nouveau aux versions d'origine 1.7.4 et 1.7.5).
- Failles Elementor récentes (NVD, publiées du 7 au 14 décembre) : aucune nouvelle faille d'Elementor ou d'Elementor Pro. Les 36 failles publiées concernent des extensions tierces pour Elementor (King Addons, The Plus Addons, Elementor Addon Elements, Easy Elementor Addons, ShopBuilder…) et l'extension d'accessibilité Ally d'Elementor (CVE-2026-144081, corrigée en 4.1.5), sans lien avec le fork. Rappel des failles connues :
  - CVE-2026-109878 : faille XSS d'Elementor jusqu'à la 4.4.0, **corrigée en 4.4.1**. Elle ne concerne pas les fonctions utilisées par le fork, mais **les sites doivent être au moins en Elementor 4.4.1 (idéalement 4.4.3)**.
  - CVE-2026-2307 (fuite de données utilisateurs, Elementor ≤ 4.0.5) et CVE-2026-104718 (XSS, Elementor < 4.3.6) : anciennes versions, sans lien avec le fork.
- Relecture ligne par ligne des 8 fichiers PHP, du fichier JS et du fichier de publication GitHub : XSS, données du visiteur, nonce et droits d'accès, SQL, exécution de code, fuite d'information, mise à jour automatique, appels réseau, JavaScript.
  - Aucune action admin ou AJAX, aucune route REST, aucune requête SQL directe, ni `eval` ni `unserialize`.
  - Le mode debug ne s'affiche qu'aux personnes qui peuvent modifier des articles ou des pages, et son contenu est échappé.
  - Mise à jour automatique (`class-updater.php`) : un seul appel réseau, vers une adresse fixe en HTTPS (`api.github.com`). Le zip n'est accepté que s'il vient de `https://github.com/agence-zanetti/agence-zanetti-dynamic-conditions/releases/download/`. Brouillons et préversions refusés, numéro de version contrôlé.
  - JavaScript : pas d'`innerHTML`, pas d'`eval`.
- Fichiers embarqués : aucune bibliothèque tierce dans le dépôt.
- Secrets : aucun mot de passe, jeton ou clé dans le dépôt ni dans son historique.
- Outils : `php -l` sans erreur. PHPCS (WordPress.Security, WordPress.DB, phpcs-security-audit) : mêmes résultats que la semaine dernière (relancé le 2026-12-14), seulement des faux positifs ou les points mineurs ci-dessous.

## Points mineurs (pas de correction)

1. `includes/class-public.php` lignes 381-382 et 595-599 : l'option « Parse shortcodes » exécute les shortcodes contenus dans la valeur testée. Si la condition lit une donnée que le visiteur peut choisir (par exemple la balise « Paramètre de requête » d'Elementor Pro), il pourrait déclencher un shortcode. Le résultat n'est jamais affiché. L'option est désactivée par défaut, et c'est le comportement d'origine. Conseil : ne pas combiner cette option avec une donnée saisie par le visiteur.
2. `includes/class-public.php` lignes 635 et 638 : les styles CSS d'un bloc masqué restent dans la page. C'est le comportement d'origine, et l'option « Remove styles » le désactive. Seul le CSS est exposé, jamais le contenu.
3. `includes/class-public.php` ligne 656 : la balise d'ouverture de l'élément (option « Hide content only ») est réaffichée telle qu'Elementor l'a produite. Le risque est nul en pratique.
4. `includes/class-number-posts-tag.php` ligne 77 : la balise « Number posts » accepte tous les types de contenu, pas seulement les types publics proposés dans la liste. Elle peut donc afficher le nombre de contenus publiés d'un type interne. Ce n'est qu'un nombre, et seul un éditeur peut le configurer.
5. Il n'y a pas de fichier `index.php` de protection dans `includes/`, `assets/`, `assets/css/` et `assets/js/`. Tous les fichiers PHP bloquent l'accès direct, donc le risque se limite à l'affichage de la liste des fichiers si le serveur l'autorise.
6. `includes/class-updater.php` ligne 74 : l'adresse du site est envoyée à GitHub (dans le User-Agent) lors de la recherche de mise à jour.

## Limites de l'audit

- La fiche Wordfence de Dynamic Conditions n'a pas pu être lue (page vide pour les robots, encore le 2026-12-14). Patchstack, WPScan et NVD ont bien été consultés et concordent : une seule faille, corrigée.
- Elementor Pro est payant, donc son code ne peut pas être téléchargé. Les fonctions Pro utilisées par le fork (balise `numberposts`, filtrage des popups) ont été vérifiées seulement à partir du changelog public, pas dans le code.
