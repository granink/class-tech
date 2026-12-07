> [English version](./README.md) · **Version française**

# Class-Tech

Diagnostic technique intelligent, d'abord sur téléphone, puis sur PC, grâce à un modèle d'IA (LLM).

![Bannière Class-Tech](docs/img/banniere.png)

Class-Tech aide à comprendre ce qui ne va pas avec un appareil : l'utilisateur décrit le problème avec ses mots, et l'IA guide le diagnostic étape par étape. Le projet commence par les téléphones, puis s'étendra aux PC.

> Note : le dépôt est en construction. La chaîne IA (dossier `backend/`) arrive au chantier B, l'interface (dossier `frontend/`) dans une phase plus tard.

## Prérequis

> ⏳ À FINALISER après le chantier B (brouillon ci-dessous, à vérifier contre le vrai code).

Brouillon, inspiré du dépôt source classinus-backend :

- Python récent avec `pip`
- Une clé API pour au moins un fournisseur de modèle IA
- Une base Supabase (URL de projet et clé)

## Démarrage rapide

> ⏳ À FINALISER après le chantier B (brouillon ci-dessous, à vérifier contre le vrai code).

```bash
cd backend
pip install -r requirements.txt
uvicorn api.main:app --reload
```

Puis ouvrir la documentation interactive de l'API dans le navigateur.

![Schéma de démarrage](docs/img/schema-demarrage.png)

## Variables essentielles

> ⏳ À FINALISER après le chantier B (brouillon ci-dessous, à vérifier contre le vrai code).

| Variable | Rôle |
| --- | --- |
| Clé API du modèle IA | Permet au backend d'appeler le modèle |
| URL du projet Supabase | Adresse de la base de données |
| Clé Supabase | Accès à la base de données |

Les noms exacts seront confirmés quand le code du chantier B sera en place.

## Production en bref

> ⏳ À FINALISER après le chantier B.

Principe prévu : le même backend tourne en production avec des clés de production, derrière HTTPS. Les détails du déploiement (plateforme, commandes) seront écrits ici quand le chantier B aura apporté son mode de déploiement, s'il y en a un.

![Schéma d'architecture](docs/img/schema-architecture.png)

## Structure du dépôt

> ⏳ À FINALISER après les chantiers A et B. Brouillon basé sur le chantier A (structure vide vérifiée le 28/10/2026) :

```text
class-tech/
├── backend/      chaîne IA : api/, core/, connexions/, indexers/, migrations/, scripts/, tests/
├── frontend/     interface (phase plus tard, vide pour l'instant)
├── docs/         un fichier par étape du projet, plus les visuels dans docs/img/
├── MUSE.md     règles de travail sur ce dépôt
└── README.md     ce fichier
```

## Contribuer

Le projet est jeune et les règles de contribution ne sont pas encore écrites. En attendant : lire `MUSE.md` avant toute modification, ne toucher qu'à ce qui est demandé, et ne jamais deviner en cas de doute.

## Licence

⏳ À préciser par Bourama : aucune licence n'a encore été choisie pour ce dépôt.

## Place dans l'écosystème Classinus

État au 7 décembre 2026. Tous les dépôts listés ici sont sous `github.com/granink`. Du code et des workflows utilisent encore l'ancien nom de propriétaire `petitboura` ; GitHub redirige ces adresses vers `granink` (vérifié le 7 décembre 2026). Seul ce qui est écrit dans les dépôts est affirmé ici : quand un rôle ou un lien n'est pas documenté, le tableau le dit.

**Ce dépôt :** Diagnostic technique intelligent, d'abord pour les téléphones puis pour les PC, par un modèle IA. Son README indique que le dépôt est en construction.

| Dépôt | Rôle | Liens avec les autres |
|---|---|---|
| `classinus-frontend` | Interface de Classinus (Next.js 14, React 18, TypeScript). La même base de code sert le site web, les applis Android et iOS (Capacitor) et l'appli Windows (Electron). | Appelle `classinus-backend` (variable `NEXT_PUBLIC_API_URL`) et Supabase. Son workflow `ota.yml` publie les mises à jour Android à distance dans `classinus-updates` à chaque push sur `main`. Son workflow `publier-pc.yml` publie les installeurs Windows dans `classinus-updates-pc` quand une étiquette `pc-vX.Y.Z` est poussée, et récupère `class-tech` pour embarquer le relais téléphone dans l'installeur. |
| `classinus-backend` | L'API FastAPI de Classinus : moteurs IA, outils, traitement de documents et services MCP. Elle contient aussi le service de boîtes isolées (`boites_service`) utilisé pour l'exécution de code et l'outil navigateur. | Utilisée par `classinus-frontend`, par `maame-frontend` et par `thonny-classinus`. Les instructions propres à Thonny données à l'IA sont ici, dans `core/consignes_thonny.txt`. |
| `classinus-mobile` | Référence historique : les projets natifs d'origine Android (Kotlin) et iOS (Swift). La plupart des capacités ont migré vers des plugins Capacitor dans `classinus-frontend` (état noté le 26 août 2026). Le code ne prouve pas qu'une fonctionnalité est déployée aujourd'hui. | Ses capacités vivent désormais surtout dans `classinus-frontend`. |
| `classinus-updates` | Sert les mises à jour à distance de l'appli Android : un fichier `latest.json` et un `bundle.zip` par version en release. Aucun code source. | Alimenté automatiquement par le workflow `ota.yml` de `classinus-frontend`. Indépendant de `classinus-updates-pc`. Rien ne s'y modifie à la main. |
| `classinus-updates-pc` | Héberge les installeurs Windows de l'appli PC de Classinus (`Classinus-Setup-X.Y.Z.exe`) et les fichiers de description lus par electron-updater. Aucun code source. | Alimenté automatiquement par le workflow `publier-pc.yml` de `classinus-frontend`. Indépendant de `classinus-updates`. Rien ne s'y modifie à la main. |
| `thonny-classinus` | Un plugin Thonny qui ajoute un panneau Classinus à droite de l'éditeur, pour qu'un élève questionne Classinus sur son code et ses erreurs. | Parle au serveur Classinus (`CLASSINUS_BACKEND_URL`) et au service de connexion (`CLASSINUS_SUPABASE_URL`). Le serveur ajoute lui-même les instructions Thonny (`core/consignes_thonny.txt` dans `classinus-backend`). |
| `class-tech` | Diagnostic technique intelligent, d'abord pour les téléphones puis pour les PC, par un modèle IA. Son README indique que le dépôt est en construction. | Le workflow `publier-pc.yml` de `classinus-frontend` récupère ce dépôt et lance son script `relais/construire_exe.py` pour embarquer le relais téléphone dans l'installeur Windows. Ses autres liens avec Classinus ne sont pas encore documentés. |
| `maame-frontend` | Maame, un assistant vocal en bambara (appli web installable) servi sur maame.classinus.com. Il a été séparé de `classinus-frontend` le 6 décembre 2026. | Utilise `classinus-backend` et le projet Supabase de Classinus. Ses composants de chat sont des copies de ceux de `classinus-frontend` : un correctif fait là-bas n'arrive pas ici tout seul. |
| classinus-docs (private) | Dépôt privé de la documentation interne de Classinus : registres de chantiers, notes de session, originaux archivés et inventaire de migration. Non lisible par le public. | Reçoit les documents internes sortis des dépôts ci-dessus. |
| classinus-update (without the final s) | Un fork de `classinus-updates`. Son rôle n'est pas documenté. | Inconnu. |
| the four `-ancien-fork` repositories | Forks de `classinus-backend`, `classinus-frontend`, `classinus-updates` et `thonny-classinus`, décrits dans l'inventaire de migration comme des instantanés historiques. Leur usage actuel n'est pas documenté. | Inconnu. |

