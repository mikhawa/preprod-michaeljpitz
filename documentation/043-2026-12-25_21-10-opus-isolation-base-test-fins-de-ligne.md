# Isolation de la base de test et fins de ligne LF — 2026-12-25

## 1. Base de test isolée

**Problème** : en environnement `test`, Symfony utilisait la même base que le développement (`preprod`). Or `cleanDatabase()` (`tests/Functional/TestDatabaseTrait.php`) exécute un `TRUNCATE` sur les tables utilisateurs, articles, catégories, commentaires, notes et pages. Lancer `php bin/phpunit` effaçait donc les données locales.

**Correction** : ajout de `dbname_suffix: '_test'` sous `when@test` dans `config/packages/doctrine.yaml`. Les tests utilisent maintenant `preprod_test`.

- `docker/mariadb/init.sql` et `.github/workflows/tests.yml` créaient déjà `preprod_test` avec les droits nécessaires : ils n'ont pas été modifiés.
- Le commentaire de `.env.test` a été mis à jour.

Après chaque nouvelle migration, mettre aussi à jour la base de test :

```bash
docker compose exec php php bin/console doctrine:migrations:migrate --env=test --no-interaction
```

## 2. Fins de ligne LF

**Problème** : 167 fichiers étaient en CRLF (ou mixtes) sur le disque alors que Git les stocke en LF. Ils apparaissaient tous comme modifiés.

**Correction** : conversion en LF sans changement de contenu, et ajout de `* text=auto eol=lf` dans `.gitattributes`.

22 fichiers de `documentation/` sont stockés en CRLF dans Git. Ils ont été laissés tels quels : ils n'apparaissent pas comme modifiés.

## 3. Vérifications

| Contrôle | Résultat |
|---|---|
| Base utilisée en `dev` / `test` | `preprod` / `preprod_test` |
| Schéma de `preprod_test` | Synchronisé, 12 migrations exécutées |
| `php bin/phpunit` (dans Docker) | OK — 142 tests, 272 assertions |
| Sommes de contrôle des tables de `preprod` avant / après les tests | Identiques |

## 4. Point restant

Le test d'upload de `EditorUploadControllerTest` laisse une image dans `public/uploads/articles/content/` à chaque exécution (fichier ignoré par Git).
