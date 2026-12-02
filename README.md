# Application de gestion de l'état civil

Projet du groupe n°84 (GIT/GLO 4), ENSPD Douala. Application web en **Python (Flask + SQLite)** qui implémente la
version 2 du cahier des charges : demandes d'actes de naissance et de mariage, rendez-vous, validation par
l'administration, consultation et téléchargement des actes en PDF, suivi de la situation matrimoniale,
justificatifs de décès et de divorce, permissions et journaux de traçabilité.

Trois espaces : **citoyen** (mobile d'abord), **agent d'état civil** et **super administrateur**.
L'application ne gère **aucun paiement** (RG4) : les formalités financières se font en présentiel.

## Installation et lancement

Prérequis : Python 3.10 ou plus récent.

```bash
python -m venv venv
venv\Scripts\activate            # Windows   (Linux/macOS : source venv/bin/activate)
pip install -r requirements.txt
python run.py
```

Ouvrir http://127.0.0.1:5000. Au premier lancement, la base `instance/etatcivil.db` est créée avec des
données de démonstration. Pour repartir de zéro : `python reinitialiser.py`.

Aucune ressource externe n'est chargée (polices, icônes, scripts) : la démonstration fonctionne **hors connexion**.

## Comptes de démonstration

| Rôle | Identifiant | Mot de passe | Utilité dans la démonstration |
|---|---|---|---|
| Citoyenne | `CIT-48213` | `Citoyen@2026` | Marie Claire Ngo Bayiha : 2 demandes, acte disponible, mariage dissous par divorce |
| Citoyen bloqué | `CIT-30571` | `Citoyen@2026` | Jean-Pierre Mbarga : marié en monogamie, refus RG5 |
| Citoyenne mariée | `CIT-61004` | `Citoyen@2026` | Chantal Ebah, épouse de Jean-Pierre : refus RG6 |
| Citoyen polygame | `CIT-82001` | `Citoyen@2026` | Ibrahim Moussa : 3 mariages en cours, un 4e est possible (RG7) |
| Citoyen libre | `CIT-77001` | `Citoyen@2026` | Kevin Tchouni : sans mariage |
| Agent autorisé | `AGT-2041` | `Agent@2026` | Thomas Ewane : permission de valider les justificatifs |
| Agent sans permission | `AGT-2057` | `Agent@2026` | Nadine Fouda : consultation seule des dissolutions (RG11) |
| Super administrateur | `ADM-0001` | `Admin@2026` | Paul Essomba : comptes agents, permissions, journaux |

Les comptes créés par l'application reçoivent un identifiant et un mot de passe **générés aléatoirement** (RG1).
Le mot de passe n'est affiché qu'une seule fois ; l'envoi par e-mail est simulé (fichiers dans `instance/outbox`).

## Scénario de démonstration (environ 10 minutes)

1. **Citoyenne** (`CIT-48213`) : accueil, prochain rendez-vous, suivi de la demande `NAI-2026-000201`, onglet *Actes*
   (acte de naissance, acte de mariage « dissous par divorce », onglet *Mes enfants*), téléchargement d'un PDF.
2. **Nouvelle demande de naissance** (assistant en 5 étapes) : la référence unique est attribuée, puis
   *Prendre rendez-vous* (calendrier, créneaux barrés lorsqu'ils sont complets).
3. **Blocage RG5** : connectez-vous avec `CIT-30571` et déposez une demande de mariage avec Marie Claire
   (CNI `123456789`, NGO BAYIHA, Marie Claire, 14/03/1996, Douala) : la demande est refusée avec le motif et la marche à suivre.
4. **Justificatif de divorce** : `CIT-30571` › Profil › Situation matrimoniale › déposer
   `exemples/jugement-divorce-exemple.pdf` (type *Divorce*).
5. **Agent sans permission** (`AGT-2057`) › Dissolutions : le bouton de validation est désactivé (RG11).
6. **Agent autorisé** (`AGT-2041`) › Dissolutions : ouvrir le document, cocher la vérification, valider.
   Le mariage passe à *dissous par divorce*, les deux conjoints sont libérés (RG10).
7. Retour sur `CIT-30571` : la même demande de mariage est maintenant acceptée.
8. **Agent** : tableau de bord, recherche par référence, dossier `NAI-2026-000218` → constater les formalités →
   valider → rendre l'acte disponible ; agenda des rendez-vous (ouvrir, fermer un créneau, modifier la capacité).
9. **Décès** : déposer `exemples/certificat-deces-exemple.pdf` (type *Décès du conjoint*) puis le valider :
   le compte du défunt devient inactif et ne peut plus se connecter (RG9).
10. **Super administrateur** : créer un agent (mot de passe généré), attribuer la permission, consulter
    le *journal des agents* et *mes actions* (lecture seule, RG12).
11. **RG3** : un citoyen qui essaie d'ouvrir l'acte d'un autre (adresse `/actes/<n°>`) reçoit « Accès refusé ».

## Correspondance avec le cahier des charges et la modélisation

| Besoin / règle | Où dans le code |
|---|---|
| BF1 comptes, mot de passe généré, statut actif/inactif (RG1) | `views/auth.py`, `models.Utilisateur`, `views/admin.py` |
| BF2, BF3 demandes, référence unique (RG2) | `views/citoyen.py`, `services.generer_reference_demande` |
| BF4 rendez-vous et créneaux | `views/citoyen.py`, `views/agent.py`, `models.Creneau`, `models.RendezVous` |
| BF5 vérification et validation | `services.py` (workflow), `views/agent.py` |
| BF6 consultation, PDF, historique des mariages (RG3, RG8) | `views/citoyen.py`, `pdf.py` |
| BF7 situation matrimoniale (RG5 à RG8) | `models.Personne.peut_se_marier` |
| BF8 justificatifs (RG9 à RG11) | `models.Justificatif`, `views/agent.py` |
| BF9 permissions et journaux (RG11, RG12) | `models.Permission`, `models.EntreeJournal*`, `views/admin.py` |
| Diagramme de classes (19 classes, 8 énumérations) | `app/models.py` |

Le journal (RG12) est protégé à **deux niveaux** : l'ORM refuse toute modification ou suppression, et des
déclencheurs SQLite l'interdisent au niveau de la base.

## Structure

```
app/            models.py · services.py · security.py · pdf.py · seed.py · views/ · templates/ · static/
tests/          34 tests automatisés (règles de gestion RG1 à RG12, accès, sécurité)
exemples/       justificatifs PDF d'exemple pour la démonstration
run.py          lancement          reinitialiser.py   remise à zéro de la base de démonstration
```

## Tests

```bash
python -m unittest discover -s tests -v
```

## Sécurité et configuration

Mots de passe hachés (jamais stockés en clair), jeton CSRF sur tous les formulaires, cookies de session `HttpOnly`,
contrôle des rôles sur chaque route, fichiers déposés contrôlés (extension, signature, 5 Mo) et stockés sous un nom
aléatoire hors du dossier public, accès aux actes limité aux personnes concernées.

Variables d'environnement : `SECRET_KEY` (obligatoire en production), `DEMO_MODE=0` (désactive les données et
l'encadré des comptes de démonstration), `HOST`, `PORT`.

## Choix de conception à valider avec l'équipe

- Le dépôt des justificatifs est fait **par le citoyen** et validé par un agent autorisé, conformément au rapport
  d'avancement V2 ; les maquettes Figma montraient aussi un enregistrement direct au guichet par l'agent.
- Le statut `RDV_PRIS` est affiché « Formalités à faire », comme dans les maquettes.
- Les deux futurs époux sont un homme et une femme (RG5 à RG7 raisonnent en époux / épouse).
- Les notifications (cloche des maquettes) ne figurent pas dans le diagramme de classes : elles ne sont pas implémentées.
- La base SQLite convient à la démonstration ; pour une mise en production, passer à PostgreSQL et à un serveur WSGI.
