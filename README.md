<h1 align="center">VoyaGest</h1>

<p align="center">Application de Gestion d’Agence de Voyage</p>

---

## 1. Présentation

**Objectif :** Digitaliser la gestion complète d’une agence de voyage.

**Fonctionnalités :**
- Gestion des clients, offres de voyages et partenaires
- Réservations et annulations
- Gestion des paiements
- Génération des contrats et factures en PDF

---

## 2. Team Git Workflow (Fixed Per-Member Branches)

Each team member works exclusively on their permanent branch (branches cannot be deleted or force-pushed, and `master` only accepts Pull Requests that pass CI + review):

| Branch | GitHub User |
| :--- | :--- |
| `drissi-br` | `nyxar77` |
| `ilyass-br` | `ilyassmanlaykhaf96-oss` |
| _TBD (member 3)_ | _TBD_ |
| _TBD (member 4)_ | _TBD_ |

```sh
# 1. Switch to your assigned branch:
git fetch origin
git checkout <your-branch>

# 2. Sync latest master before starting new work:
git fetch origin
git merge origin/master
git push origin <your-branch>

# 3. Commit, push to your branch, and open a Pull Request into master:
git add .
git commit -m "feat: describe your change"
git push origin <your-branch>
```
