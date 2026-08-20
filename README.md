# Virginie Chaplain — Site Mandataire Immobilier

Site vitrine one-page de **Virginie Chaplain**, mandataire immobilier indépendante
au sein du réseau **BSK Immobilier** (Seine-et-Marne, Essonne, Val-de-Marne,
Seine-Saint-Denis).

- Design léger et aéré, fond bleu nuit doux, accents ocre.
- HTML/CSS pur, une seule page, aucune dépendance à installer.
- Polices Google Fonts : Fraunces + Inter.

## Structure

```
.
├── index.html      # Le site complet (une seule page)
├── .nojekyll       # Empêche GitHub Pages de traiter le site avec Jekyll
├── .gitignore
└── README.md
```

## Prévisualisation locale

Ouvrir `index.html` dans un navigateur — c'est tout. Pas de build, pas de serveur requis.

Pour éviter les avertissements CORS avec certains navigateurs, servir en local :

```bash
python -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

## Publier sur GitHub Pages

1. **Créer le dépôt** (nom conseillé : `virginie-chaplain-immo`) sur
   <https://github.com/new>.
2. **Envoyer les fichiers** depuis ce dossier :

   ```bash
   git init
   git add .
   git commit -m "Site initial Virginie Chaplain Immo"
   git branch -M main
   git remote add origin https://github.com/VOTRE-COMPTE/virginie-chaplain-immo.git
   git push -u origin main
   ```

3. **Activer GitHub Pages** :
   `Settings` → `Pages` → **Source** : `Deploy from a branch` → **Branch** : `main` / `/ (root)` → *Save*.
4. Attendre ~1 minute. Le site sera en ligne à :

   ```
   https://VOTRE-COMPTE.github.io/virginie-chaplain-immo/
   ```

### Nom de domaine personnalisé (optionnel)

Pour utiliser un domaine du type `www.virginie-chaplain-immo.fr` :

1. Créer un fichier `CNAME` à la racine, contenant uniquement le domaine :

   ```
   www.virginie-chaplain-immo.fr
   ```

2. Chez le registrar du domaine, créer un enregistrement **CNAME**
   `www` → `VOTRE-COMPTE.github.io`.
3. Dans `Settings` → `Pages` → **Custom domain**, saisir le domaine et
   cocher **Enforce HTTPS**.

## Modifier le contenu

Tout est dans `index.html` : le HTML, les styles (`<style>` inline) et le petit
script du formulaire d'estimation. Les sections sont commentées
(`<!-- ============ HERO ============ -->`, etc.) pour retrouver rapidement ce
qu'il faut éditer :

- Coordonnées et liens (email, téléphone, Instagram, Immodvisor, Cardynale).
- Textes des sections *Services*, *Ma zone*, *À propos*, *2L Courtage*, *Avis*.
- Fiches biens (section *Biens à vendre & à louer*) — liens vers BSK Immobilier.
- Mentions légales dans le footer.

## Charte visuelle

Palette :

| Rôle              | Hex        |
| ----------------- | ---------- |
| Fond bleu nuit    | `#1c2740`  |
| Bleu nuit clair 2 | `#243154`  |
| Bleu nuit clair 3 | `#2c3a62`  |
| Footer            | `#151d33`  |
| Crème principal   | `#f4efe6`  |
| Ocre accent       | `#c68b4a`  |
| Ocre light        | `#d9a56b`  |
| Muted             | `#b8bdd0`  |

Typographie : **Fraunces** (titres) + **Inter** (UI).

## Contact professionnel

- 📞 06 65 20 77 25
- ✉️ v.chaplain@bskimmobilier.com
- 🌐 <https://bskimmobilier.com>
