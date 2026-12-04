# Guia per afegir projectes al portafoli

## 1. On afegir els projectes?

Tots els projectes es gestionen des del fitxer:

`js/projects.js`

Per afegir-ne un de nou, només cal copiar un projecte existent, enganxar-lo al final de l'array `projects` i modificar-ne les dades.

No cal modificar `main.js`, `index.html` ni `style.css`.

## 2. Estructura d'un projecte

Cada projecte pot tenir aquests camps:

| Camp | Funció |
|---|---|
| `id` | Número identificador únic |
| `date` | Data del projecte, en format `AAAA-MM-DD` |
| `title` | Nom del projecte, sense la data |
| `type` | Categoria: `video` o `live` |
| `description` | Descripció breu |
| `sections` | Blocs de text, imatges o vídeos |
| `gallery` | Galeria de fotografies |
| `url` | Enllaç extern del projecte |

Els únics camps obligatoris són `id` i `type`. La resta són opcionals.

### Data i ordre dels projectes

La data s'escriu només al camp `date`, en format any-mes-dia:

```javascript
date: "2025-10-18",

title: {
    ca: "Fragments en moviment",
    en: "Fragments in Motion"
}
```

La pàgina l'afegeix automàticament davant del títol: **18.10.2025 — Fragments en moviment**.

Els projectes s'ordenen sols per data, amb els més nous a dalt. La posició dins de l'array `projects` no importa, excepte entre projectes amb la mateixa data.

Un projecte sense `date`, o amb un altre format, es mostra sense data i al final de la llista.

## 3. Categories

Cada projecte ha de tenir una de les dues categories:

- `video`: projectes audiovisuals i vídeos.
- `live`: instal·lacions i projectes en directe.

Exemple:

```javascript
type: "video"
```

o bé:

```javascript
type: "live"
```

La pàgina afegeix automàticament el triangle corresponent.

## 4. Idiomes

Els textos poden estar en català i anglès.

Per exemple:

```javascript
title: {
    ca: "Projecte audiovisual",
    en: "Audiovisual project"
}
```

Cal fer el mateix amb la descripció, els títols de les seccions i els textos que vulguem traduir.

Les imatges, els vídeos i els enllaços no necessiten traducció.

## 5. Seccions de contingut

El camp `sections` permet afegir blocs de contingut en l'ordre que vulguem.

Cada bloc pot tenir:

- `title`: títol de la secció.
- `text`: text explicatiu.
- `image`: ruta d'una imatge.
- `imageAlt`: descripció de la imatge.
- `video`: ruta d'un vídeo.

Tots els camps són opcionals.

Exemple:

```javascript
sections: [
    {
        title: {
            ca: "Sobre el projecte",
            en: "About the project"
        },

        text: {
            ca: "Descripció del projecte.",
            en: "Project description."
        },

        image: "./img/projecte/foto1.jpg"
    },

    {
        title: {
            ca: "Resultat final",
            en: "Final result"
        },

        video: "./video/projecte/final.mp4"
    }
]
```

Es poden afegir tantes seccions com calgui.

## 6. Galeria de fotografies

El camp `gallery` permet crear una galeria automàticament.

Es poden afegir fotografies de dues maneres:

**Opció 1: només la ruta**

```javascript
gallery: [
    "./img/projecte/foto1.jpg",
    "./img/projecte/foto2.jpg",
    "./img/projecte/foto3.jpg"
]
```

**Opció 2: amb descripció i peu de foto**

```javascript
gallery: [
    {
        src: "./img/projecte/foto1.jpg",

        alt: {
            ca: "Escenari principal",
            en: "Main stage"
        },

        caption: {
            ca: "Vista general",
            en: "Overview"
        }
    }
]
```

Les fotografies es mostren completes, sense retallar-les ni deformar-les.

És recomanable que totes les fotografies d'una mateixa galeria tinguin la mateixa proporció. Cada projecte pot tenir una proporció diferent.

## 7. Enllaç extern

El camp `url` afegeix un enllaç al final de l'article.

```javascript
url: "https://example.com"
```

Quan es prem, s'obre en una pestanya nova.

Si el projecte no té cap enllaç extern, simplement no cal afegir aquest camp.

## 8. Exemple de projecte complet

Aquest exemple es pot copiar i utilitzar com a base:

```javascript
{
    id: 19,

    date: "2026-01-15",

    title: {
        ca: "Nova instal·lació",
        en: "New installation"
    },

    type: "live",

    description: {
        ca: "Descripció breu de la instal·lació.",
        en: "Short description of the installation."
    },

    sections: [
        {
            title: {
                ca: "Concepte",
                en: "Concept"
            },

            text: {
                ca: "Explicació del projecte.",
                en: "Project explanation."
            },

            image: "./img/nova-installacio/foto1.jpg"
        },

        {
            title: {
                ca: "Documentació",
                en: "Documentation"
            },

            video: "./video/nova-installacio.mp4"
        }
    ],

    gallery: [
        "./img/nova-installacio/foto2.jpg",
        "./img/nova-installacio/foto3.jpg",
        "./img/nova-installacio/foto4.jpg"
    ],

    url: "https://example.com"
}
```

## 9. On guardar les fotografies i els vídeos?

És recomanable crear una carpeta per a cada projecte.

Exemple:

```text
img/
    nova-installacio/
        foto1.jpg
        foto2.jpg
        foto3.jpg
        foto4.jpg

video/
    nova-installacio.mp4
```

Les rutes que s'escriuen a `projects.js` han de coincidir amb la ubicació real dels fitxers.

## 10. Recomanacions importants

- No repetir mai un `id`.
- Utilitzar sempre `video` o `live` com a categoria.
- Posar comes entre els projectes de l'array.
- Comprovar que les rutes de les imatges i els vídeos siguin correctes.
- Els camps opcionals es poden eliminar quan no es necessitin.
- No modificar altres fitxers per afegir un projecte.

**En resum:** per publicar un projecte nou, només cal afegir-ne les dades a `projects.js` i guardar les fotografies i els vídeos a les carpetes corresponents.