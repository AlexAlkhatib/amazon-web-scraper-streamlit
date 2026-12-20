# ⛏️ Amazon Web Scraper

Application Streamlit qui récupère le nom et le prix d'un produit Amazon.fr
et suit l'évolution du prix pendant la session.

## Lancer en local

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Déployer sur Streamlit Community Cloud

1. Pousser ce dossier dans un dépôt GitHub.
2. Sur Streamlit Community Cloud, choisir le dépôt et le fichier `streamlit_app.py`.
3. Déployer. `requirements.txt` installe les dépendances.

Application en ligne : <https://amazon-scraping-app.streamlit.app>

## Fichiers

- `streamlit_app.py` : l'application complète.
- `requirements.txt` : les dépendances pour Streamlit Community Cloud.
- `pyproject.toml` : les mêmes dépendances pour `uv`.
