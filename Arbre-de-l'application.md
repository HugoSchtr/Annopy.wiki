# Arbre de l'application

```
./Annopy
├── app
│   ├── app.py
│   ├── constantes.py
│   ├── img_extractors
│   │   ├── flickr_api_extractor.py
│   │   ├── iiif_extractor.py
│   │   └── __init__.py
│   ├── __init__.py
│   ├── modeles
│   │   ├── data.py
│   │   ├── __init__.py
│   │   └── users.py
│   ├── routes
│   │   ├── api.py
│   │   ├── collections.py
│   │   ├── errors.py
│   │   ├── generic.py
│   │   └── __init__.py
│   ├── static
│   │   ├── css
│   │   │   ├── annotorious_2.2.4_temp
│   │   │   │   ├── annotorious.min.css
│   │   │   │   └── annotorious.min.css.map
│   │   │   ├── annotorious.min.css
│   │   │   ├── annotorious.min.css.map
│   │   │   └── bootstrap.css
│   │   ├── images
│   │   │   └── les_roses.jpeg
│   │   ├── __init__.py
│   │   └── js
│   │       ├── annotorious_2.2.4_temp
│   │       │   └── annotorious.min.js
│   │       ├── annotorious.min.js
│   │       ├── annotorious.min.js.LICENSE.txt
│   │       ├── annotorious.min.js.map
│   │       ├── bootstrap.js
│   │       └── jquery-3.6.0.min.js
│   └── templates
│       ├── container.html
│       ├── errors
│       │   ├── 404.html
│       │   └── 500.html
│       ├── pages
│       │   ├── about.html
│       │   ├── browse_collections.html
│       │   ├── collection.html
│       │   ├── collection_update.html
│       │   ├── community.html
│       │   ├── create_category.html
│       │   ├── create_collection.html
│       │   ├── create_collection_with_flickr.html
│       │   ├── create_collection_with_iiif.html
│       │   ├── index.html
│       │   ├── password_update.html
│       │   ├── search.html
│       │   ├── sign_in.html
│       │   ├── sign_up.html
│       │   ├── user_profile.html
│       │   └── viewer_annotations.html
│       └── partials
│           ├── css.html
│           ├── js.html
│           ├── metadata.html
│           └── recherche.html
├── db_dev.sqlite
├── db_prod.sqlite
└── run.py
```