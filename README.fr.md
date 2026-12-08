# Assistance MCP4Unreal

Ceci est le dépôt public officiel d'assistance pour MCP4Unreal.

**Langues :** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Pris en charge : MCP4Unreal 1.0.1 pour Unreal Engine 5.8 sous Windows x64, éditeur uniquement. Les autres versions du moteur, les autres plateformes et les jeux empaquetés ne sont pas pris en charge.

## Documentation

Ce dépôt n'héberge pas les guides. La documentation est fournie avec le plugin, dans son dossier `Docs` : `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md` : prérequis, installation et activation du plugin, le point de terminaison de l'éditeur, le pont STDIO, vérification de la configuration, mise à jour et désinstallation.
- `QUICK_START.md` : vos premiers appels : un contrôle d'état, la liste des outils et des acteurs, l'aperçu d'une modification et l'exécution d'un flux de démonstration.
- `CLIENT_SETUP.md` : connecter un client MCP en Streamable HTTP ou en STDIO, le jeton d'authentification, les modèles de clients, la vérification et les échecs de connexion courants.
- `COMPATIBILITY.md` : le moteur et la plateforme pris en charge, les transports et clients couverts, et des remarques sur les modules optionnels.
- `LIMITATIONS.md` : ce que la version 1.0.1 ne couvre pas, et le périmètre de chaque domaine d'outils.
- `SECURITY.md` : le guide de sécurité du plugin : le jeton d'authentification, le réglage par défaut limité au loopback, les limites de débit, l'exécution de Python, les verrous de confirmation et la confidentialité des rapports de support.
- `TROUBLESHOOTING.md` : les symptômes courants avec leurs causes et leurs solutions, et comment exporter un paquet de support.
- `EXAMPLES.md` : des exemples détaillés qui utilisent les outils fournis avec le plugin.

## Avant d'ouvrir une issue

1. Vérifiez les versions de MCP4Unreal et d'Unreal Engine.
2. Recherchez les issues existantes et réduisez la reproduction au minimum.
3. Utilisez le formulaire de [rapport de bug](../../issues/new?template=bug_report.yml&language=Fran%C3%A7ais) ou de [demande de fonctionnalité](../../issues/new?template=feature_request.yml&language=Fran%C3%A7ais).
4. Vous pouvez écrire en français sans traduire votre rapport en anglais.

Dans Unreal Editor, l'action **Ouvrir une issue GitHub** (dans les Préférences de l’éditeur sous MCP4Unreal, dans les actions rapides de Santé MCP et dans la boîte de dialogue affichée après un plantage) ouvre le formulaire de rapport de bogue dans votre navigateur une fois que vous avez confirmé. Elle préremplit la langue, la version de MCP4Unreal, la version d'Unreal Engine, la version de Windows et un résumé. Vérifiez ces champs et ajoutez le reste. Rien n'est envoyé automatiquement.

## Informations à fournir

- La version de MCP4Unreal et la version ou le build d'Unreal Engine.
- La version de Windows, le client MCP utilisé et le mode de connexion (Streamable HTTP ou STDIO).
- Le nom exact de l'outil, si vous le connaissez.
- Des étapes de reproduction claires, le résultat attendu et le résultat observé.
- Si un appel en échec a signalé `possibly_applied`.
- Le code d'erreur et le message de la réponse de l'outil, ainsi que les paramètres de la requête envoyée (retirez d'abord les jetons, les chemins privés et les noms privés).
- Si la réponse contenait `truncated` ou un refus.
- Un court extrait de journal expurgé, seulement s’il est pertinent.
- Facultatif : un paquet de support local nettoyé. Dans votre client MCP, exécutez `diagnostics.preview_support_bundle` et vérifiez le résultat, puis exécutez `diagnostics.export_support_bundle {"confirm_mutation": true}`. Le zip est écrit dans `Saved/MCP4Unreal/SupportBundles` dans votre projet. Si vous joignez un paquet vérifié, indiquez son `bundle_id`.

## Protection des données

Ne publiez jamais de jetons d'authentification, invites privées, informations de projets non publiés, identifiants, points de terminaison privés, chemins absolus, minidumps ou paquets non vérifiés. MCP4Unreal ne doit jamais créer une issue ni téléverser un paquet automatiquement. Vérifiez tout texte prérempli et toute pièce jointe avant l'envoi.

Pour une vulnérabilité, suivez [SECURITY.md](SECURITY.md) au lieu d'ouvrir une issue publique.
