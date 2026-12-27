# Atelier Manga — Parcours 2027

Application web statique en HTML, CSS et JavaScript. Le parcours de 52 semaines fonctionne sans framework.

## Fonctionnalités

- Programme de 52 semaines et 6 niveaux.
- Exercices, checklists, notes et validations de niveau.
- Sauvegarde locale automatique (`localStorage`).
- Export JSON de secours.
- Synchronisation multi-appareils avec Supabase (connexion par e-mail/mot de passe).

## 1. Lancer en local

Le site charge `config.js` et la bibliothèque Supabase depuis un CDN. Pour l'ouvrir en local, lance un petit serveur web depuis ce dossier :

```bash
python3 -m http.server 8000
```

Puis ouvre http://localhost:8000.

Sans configuration Supabase, le site reste utilisable en mode local sur un seul navigateur.

## 2. Activer la synchronisation multi-appareils

1. Crée un projet sur [Supabase](https://supabase.com/).
2. Dans le projet, ouvre **SQL Editor** et exécute le contenu de `schema.sql`.
3. Dans **Project Settings → API** (ou **Data API** selon l'interface), copie l'URL du projet et la clé publique `anon` / `publishable`.
4. Copie `config.example.js` sous le nom `config.js`.
5. Renseigne `SUPABASE_URL` et `SUPABASE_ANON_KEY` dans `config.js`.
6. Dans **Authentication → URL Configuration**, ajoute l'URL locale et l'URL publique de ton site aux URL autorisées. Configure aussi les URL de redirection si tu modifies le flux d'authentification.
7. Publie le site. Crée ton compte depuis le site, puis connecte-toi avec le même compte sur tes autres appareils.

La progression est envoyée automatiquement après une modification. La table applique des règles RLS : chaque compte ne peut accéder qu'à sa propre ligne.

### Sécurité

- La clé `anon` / `publishable` peut être présente dans le navigateur, à condition que les règles RLS soient activées comme dans `schema.sql`.
- Ne mets jamais une clé `service_role` ou un secret Supabase dans `config.js`, dans le HTML ou dans Git.
- Le mot de passe est géré par Supabase Auth ; le site ne le stocke pas lui-même.

## 3. Publier sur GitHub Pages (déploiement automatique)

Le dépôt contient un workflow GitHub Actions dans `.github/workflows/pages.yml`. Il génère `config.js` au moment du déploiement à partir des secrets GitHub ; les identifiants ne sont donc pas enregistrés dans le code source.

1. Crée un dépôt GitHub et pousse tous les fichiers de ce dossier, y compris `.github/workflows/pages.yml`.
2. Dans le dépôt, ouvre **Settings → Secrets and variables → Actions → New repository secret**.
3. Ajoute deux secrets : `SUPABASE_URL` (URL du projet) et `SUPABASE_ANON_KEY` (clé publique anon/publishable).
4. Dans **Settings → Pages**, choisis **GitHub Actions** comme source de déploiement.
5. Fais un push sur `main` ou lance manuellement le workflow **Deploy Atelier Manga to GitHub Pages** dans l'onglet Actions.
6. Une fois le site publié, copie son URL et ajoute-la dans Supabase **Authentication → URL Configuration → Site URL / Redirect URLs**.
7. Ouvre le site, crée ton compte, puis connecte-toi avec le même compte sur ton téléphone et ton ordinateur.

La clé anon/publishable est une clé publique prévue pour le navigateur. Les règles RLS de `schema.sql` sont indispensables. Ne crée jamais de secret `service_role` dans les secrets destinés au frontend ou dans le dépôt.

Pour tester en local, crée aussi un fichier `config.js` à partir de `config.example.js` avec les mêmes valeurs. Ce fichier est ignoré par Git.

## Sauvegarde

L'export JSON du site reste utile comme sauvegarde indépendante. Conserve une copie de temps en temps, même avec la synchronisation cloud activée.
