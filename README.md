# Hery Mifanandrina — base de données du livre

Auteur : Ellen G. White
Copyright : Ellen G. White Estate & Imprimerie Adventiste Madagascar
Organisateur et producteur de cette base de données : AWR Madagascar ; Groupe Tantely Orion & Jean Elysé

Contenu extrait de `index.html` (objet `bookData`), **sans aucune modification** : textes, titres, ponctuation, apostrophes et sauts de ligne d'origine.

## Mentions et conditions d'utilisation

- Cette base de données est utilisée à **but non lucratif**.
- Il est **interdit de la vendre ou de la commercialiser**. L'utilisation est **gratuite**.
- Cette base de données a été distribuée de manière **non officielle** par le Groupe Tantely Orion.

Ces mentions figurent dans `json/livre.json` (champs `source`, `organisateur_producteur`, `distribution`, `remarques`), dans la table `livres` et dans l'en-tête des fichiers SQL.

## Contenu

```
hery-mifanandrina-data/
├── README.md
├── json/
│   ├── livre.json            Structure d'origine (titre, auteur, source, table_des_matieres,
│   │                         chapitres[].contenu[]) + mentions (organisateur_producteur,
│   │                         distribution, remarques)
│   └── paragraphes.json      Une entrée par paragraphe (MongoDB, Elasticsearch, etc.)
├── sql/
│   ├── mysql.sql             MySQL 5.7+/8 et MariaDB : schéma + données
│   └── postgresql.sql        PostgreSQL 12+ : schéma + données
├── xml/livre.xml             Livre complet
├── yaml/livre.yaml           Livre complet (même structure que livre.json)
├── toml/livre.toml           Livre complet (même structure que livre.json)
├── toon/livre.toon           Livre complet (même structure que livre.json), format TOON
├── ndjson/
│   ├── livre.ndjson          1 ligne : mentions + table des matières
│   ├── chapitres.ndjson      1 ligne par chapitre (43), paragraphes imbriqués
│   └── paragraphes.ndjson    1 ligne par paragraphe (8 384)
├── csv/
│   ├── livres.csv            ┐
│   ├── table_des_matieres.csv│ mêmes tables et colonnes que le SQL
│   ├── chapitres.csv         │
│   └── paragraphes.csv       ┘
└── txt/livre.txt             Texte lisible : mentions, table des matières, puis chaque chapitre
```


Chiffres : 1 livre · 42 entrées de table des matières · 43 chapitres (avant-propos + toko 1 à 42) · 8 384 paragraphes · 1 564 140 caractères.

## Schéma

| Table | Rôle | Colonnes principales |
|---|---|---|
| `livres` | Métadonnées et mentions | id, titre, auteur, source (copyright), organisateur_producteur, distribution, remarques |
| `table_des_matieres` | Table des matières du livre | livre_id, position, toko, titre |
| `chapitres` | Chapitres | livre_id, position, toko (NULL pour l'avant-propos), avant_propos (1 pour l'avant-propos), titre, audio |
| `paragraphes` | Texte | chapitre_id, position, id_source, texte |
| `vue_livre_complet` | Vue : lecture dans l'ordre du livre | chapitre_position, toko, titre_chapitre, paragraphe_position, texte |

Index de recherche plein texte inclus (FULLTEXT sous MySQL, GIN sous PostgreSQL).

## Import

```bash
# MySQL / MariaDB
mysql -u USER -p --default-character-set=utf8mb4 NOM_BASE < sql/mysql.sql

# PostgreSQL
psql -U USER -d NOM_BASE -v ON_ERROR_STOP=1 -f sql/postgresql.sql
```

Les scripts ne contiennent pas de `DROP TABLE` : ils échouent si les tables existent déjà, pour ne rien écraser par erreur.
La base doit être en UTF-8 (`utf8mb4` sous MySQL).

## Notes sur les formats

| Format | Remarque |
|---|---|
| XML | UTF-8. Numéro de toko, position, `id_source` et audio en attributs ; titres et textes en éléments. |
| YAML | Même structure que `livre.json`. Les sauts de ligne des textes sont écrits `\n` dans des chaînes entre guillemets. |
| TOML | Même structure que `livre.json`. TOML n'a pas de valeur nulle : les clés absentes (`toko` pour l'avant-propos, `avantPropos` pour les chapitres) sont simplement omises, comme dans la source. |
| TOON | Généré avec la bibliothèque officielle `@toon-format/toon` 4.4.0 ; même structure que `livre.json`. |
| NDJSON | Un objet JSON par ligne, une entité par fichier, comme dans votre exemple (`data.ndjson`). Les valeurs absentes sont `null`. |
| CSV | UTF-8 sans BOM, séparateur virgule, retour à la ligne `\n`, champs entre guillemets si besoin (les sauts de ligne des textes sont conservés à l'intérieur des guillemets). Dans Excel : Données > À partir d'un fichier texte/CSV, encodage UTF-8. Cellule vide = valeur nulle. |
| TXT | Paragraphes séparés par une ligne vide ; chapitres séparés par une ligne de 64 signes `=`. Format de lecture : sans les `id` sources. Un paragraphe de la source contient lui-même une ligne vide. |

## Exemples de requêtes

```sql
-- Lire le toko 1 dans l'ordre
SELECT paragraphe_position, texte FROM vue_livre_complet WHERE toko = 1;

-- Nombre de paragraphes par chapitre
SELECT c.toko, c.titre, COUNT(*) AS paragraphes
FROM chapitres c JOIN paragraphes p ON p.chapitre_id = c.id
GROUP BY c.id, c.toko, c.titre ORDER BY c.position;

-- Recherche MySQL
SELECT chapitre_id, position, texte FROM paragraphes
WHERE MATCH(texte) AGAINST('Andriamanitra' IN NATURAL LANGUAGE MODE);

-- Recherche PostgreSQL
SELECT chapitre_id, position, texte FROM paragraphes
WHERE to_tsvector('simple', texte) @@ plainto_tsquery('simple', 'Andriamanitra');
```

## Points d'attention (présents dans la source, conservés tels quels)

1. **`id` des paragraphes non fiables dans la source** : 125 doublons et des trous dans 13 chapitres (ex. chapitre 8 : 80 doublons). La colonne `id_source` garde la valeur d'origine ; **utiliser `position`** (ordre réel dans le chapitre) comme repère unique.
2. **Table des matières ≠ titres des chapitres** : 31 des 42 titres de la table des matières diffèrent du titre du chapitre correspondant (ex. toko 4 : « Ny fikatsahana fanafahana » dans la table des matières, « Ireo Vaudois » dans le chapitre). Les deux versions sont conservées dans leurs tables respectives.
3. **Apostrophes mixtes** (`'`, `’`, `´`) conservées telles quelles. Une recherche littérale doit en tenir compte.
4. **Sauts de ligne** : 1 144 paragraphes contiennent des `\n` d'origine. L'application les supprime uniquement à l'affichage ; ils sont conservés dans les données.
5. Le champ `audio` pointe vers `assets/audio/chapitreN.aac` (`.mp3` pour le chapitre 8) ; les fichiers audio ne sont pas inclus.

## Vérification effectuée

Les deux fichiers SQL ont été importés dans MariaDB et PostgreSQL 16, le livre a été reconstruit depuis chaque base puis comparé à l'original : contenu identique (titres, textes, ordre, ids sources), mentions comprises. Les fichiers JSON, XML, YAML, TOML, TOON, NDJSON, CSV et TXT ont été relus et comparés de la même façon : tous redonnent exactement les mêmes textes, dans le même ordre.
