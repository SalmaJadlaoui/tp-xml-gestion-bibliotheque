
# TP XML – Gestion d'une bibliothèque

**Étudiante :** Salma Jadlaoui
**Formation :** Master II – Big Data et Cloud Computing (BDCC)
**Outil utilisé :** Oxygen XML Editor
**Type de travail :** TP XML

## 1. Présentation

Ce dépôt contient le travail réalisé dans le cadre du TP XML
intitulé « Gestion d'une bibliothèque ».

Il regroupe les fichiers sources utilisés, la feuille de transformation
XSLT ainsi que le document HTML généré à la suite de la transformation.

## 2. Contenu du dépôt

| Fichier | Description |
|---|---|
| `biblio.xml` | Document XML contenant les données de la bibliothèque |
| `biblio.dtd` | Définition DTD associée au document XML |
| `biblio1.xsl` | Feuille de transformation XSLT |
| `test1.html` | Résultat HTML généré par la transformation |
| `captures/apercu-resultat.png` | Capture d'écran du résultat dans le navigateur |

## 3. Résultat de la transformation

Le résultat généré est disponible dans le fichier :

[Consulter le fichier test1.html](test1.html)

### Aperçu du résultat

![Aperçu du résultat HTML](captures/apercu-resultat.png)

## 4. Organisation du dépôt

```text
TPXML/
│
├── README.md
├── biblio.xml
├── biblio.dtd
├── biblio1.xsl
├── test1.html
│
└── captures/
    └── apercu-resultat.png
```

## 5. Consultation et reproduction

Pour consulter le travail :

1. Lire cette présentation pour identifier les fichiers.
2. Consulter la capture d'écran ci-dessus pour visualiser le résultat.
3. Ouvrir `test1.html` pour consulter le document HTML généré.
4. Consulter les fichiers XML, DTD et XSLT pour examiner les fichiers sources.

Pour reproduire la transformation, ouvrir les fichiers dans Oxygen XML Editor,
puis exécuter une transformation XSLT en utilisant `biblio.xml` comme document
source et `biblio1.xsl` comme feuille de style.

---

**Fin du TP XML – Gestion d'une bibliothèque.**
