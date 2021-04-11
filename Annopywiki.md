# Arbre de l'application

```
./Annopy
├── app
│   ├── app.py
│   ├── constantes.py
│   ├── img_extractors
│   │   ├── flickr_api_extractor.py
│   │   ├── iiif_extractor.py
│   │   ├── __init__.py
│   │   └── __pycache__
│   │       ├── flickr_api_extractor.cpython-38.pyc
│   │       ├── iiif_extractor.cpython-38.pyc
│   │       └── __init__.cpython-38.pyc
│   ├── __init__.py
│   ├── modeles
│   │   ├── data.py
│   │   ├── __init__.py
│   │   ├── __pycache__
│   │   │   ├── data.cpython-38.pyc
│   │   │   ├── __init__.cpython-38.pyc
│   │   │   └── users.cpython-38.pyc
│   │   └── users.py
│   ├── __pycache__
│   │   ├── app.cpython-38.pyc
│   │   ├── constantes.cpython-38.pyc
│   │   └── __init__.cpython-38.pyc
│   ├── routes
│   │   ├── api.py
│   │   ├── collections.py
│   │   ├── errors.py
│   │   ├── generic.py
│   │   ├── __init__.py
│   │   └── __pycache__
│   │       ├── api.cpython-38.pyc
│   │       ├── collections.cpython-38.pyc
│   │       ├── errors.cpython-38.pyc
│   │       ├── generic.cpython-38.pyc
│   │       └── __init__.cpython-38.pyc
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
├── db_prod.sqlite
├── db_test.sqlite
└── run.py
```