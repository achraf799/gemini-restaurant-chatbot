# Chatbot traiteur

Le site d'un restaurant-traiteur, avec un assistant IA qui renseigne les clients et rédige leurs devis.

*A caterer's website with an AI assistant that answers questions about the menu and drafts structured quotes. Built with Python, Flask and the Gemini API.*

![Le menu du restaurant et la fenêtre de chat](docs/apercu.png)

## Ce qu'il fait

- Il répond aux questions sur le menu, les horaires et les services.
- Il rédige un devis structuré : prestations, prix HT, TVA à 5,5 %, prix TTC et conditions.
- On lui écrit ou on lui parle au micro, et il lit ses réponses à voix haute, si le navigateur le permet.
- Sans clé API, le site reste consultable et le chat indique que le service est indisponible.

## Comment ça marche

1. La page envoie à Flask le message et les échanges précédents (`POST /send_message`).
2. Flask les transmet à Gemini avec des consignes fixes : le rôle de l'assistant, les horaires, les plats et le modèle de devis.
3. La réponse arrive en Markdown. La page la met en forme, puis la lit à voix haute.

Chaque visiteur a sa propre conversation : elle reste dans sa page, et le serveur ne garde rien. L'assistant relit au plus les 10 derniers échanges.

Les consignes se trouvent dans `SYSTEM_INSTRUCTION`, dans [`app.py`](app.py). C'est là qu'on change le menu, les prix ou la forme du devis.

## Outils

Python, Flask, API Gemini (`google-genai`), JavaScript, Web Speech API, Showdown et Gunicorn.

## Lancer le projet

Il faut Python 3.10 à 3.13 et une [clé API Gemini](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/achraf799/gemini-restaurant-chatbot.git
cd gemini-restaurant-chatbot
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export GEMINI_API_KEY="votre-clé"
flask --app app run --port 5050
```

Ouvrez ensuite http://127.0.0.1:5050. Ne mettez jamais votre clé dans le code.

## Limites connues

- **Les montants du devis sont calculés par l'IA.** Un vrai devis demande un calcul fait par le code, ou une relecture.
- **Le formulaire de contact n'envoie rien** : seul le chat est relié au serveur.
- La conversation s'efface quand on recharge la page.
- Le restaurant, son adresse et son téléphone sont des exemples.
- Le code demande le modèle `gemini-2.5-flash`. Google l'a arrêté le 1er décembre 2026 et [redirige ces demandes](https://ai.google.dev/gemini-api/docs/deprecations) vers `gemini-3.5-flash-lite`.

## Auteur

Achraf Boudiaf · [Portfolio](https://portfolio-ach-prod.vercel.app/fr) · [LinkedIn](https://www.linkedin.com/in/boudiaf-achraf-002352229/)
