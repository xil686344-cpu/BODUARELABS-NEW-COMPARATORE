[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | 🇫🇷 **Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Comparatore

![Comparatore : collez deux textes, voyez le diff](docs/screenshot-comparatore-fr.png)

![Démo de Comparatore : collez, comparez, enregistrez — pas à pas](docs/demo-comparatore-fr.gif)

Web app, ton **comparateur local de textes** : colle le texte A et le texte B, diff mot à mot avec similarité %, ajouts/retraits surlignés, historique avec moyenne, graphique par comparaison et export TXT. Tout reste sur ton appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctions

- 🔍 Diff LCS par mots (500 premiers par texte), similarité %, comptes identiques/ajoutés/retirés
- 🟩🟥 Ajouts verts, retraits rouges barrés, vue inline lisible
- 📊 Historique avec similarité moyenne + diagramme, recherche par titre, export CSV
- 📤 Export diff TXT, zéro dépendance, installable, 100 % hors-ligne, 🌐 5 langues UI

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Comparatore.git
cd BoduareLabs-NEW-Comparatore
```

1. Ouvre `index.html` (ou `python3 server.py`).
2. + Nouveau : colle le texte A et le texte B, touche Comparer, vérifie, Enregistrer.
3. Le Résultat montre le diff surligné ; l'historique suit la similarité.

## Confidentialité

Tout reste sur ton appareil (localStorage). La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
