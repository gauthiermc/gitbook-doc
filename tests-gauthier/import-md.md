---
icon: user-nurse-hair
---

# Import md

{% include "../.gitbook/includes/accroche-rn.md" %}

## Objectifs du Projet

### Objectifs principaux

* Créer une application web responsive
* Intégrer une base de données
* Assurer la sécurité des utilisateurs

### Technologies utilisées

* HTML/CSS
* JavaScript
* Python (Flask)
* PostgreSQL

## Étapes du Projet

{% stepper %}
{% step %}
### Analyse des besoins

Description: Recueillir et formaliser les exigences fonctionnelles et non fonctionnelles.
{% endstep %}

{% step %}
### Conception de l'architecture

Description: Définir l'architecture globale (frontend, backend, base de données, API, sécurité).
{% endstep %}

{% step %}
### Développement du frontend

Description: Implémenter l'interface utilisateur responsive (HTML/CSS/JS).
{% endstep %}

{% step %}
### Développement du backend

Description: Développer les API, la logique serveur et l'intégration avec la base de données (Flask, PostgreSQL).
{% endstep %}

{% step %}
### Tests et déploiement

Description: Effectuer les tests (unitaires, d'intégration), corriger les bugs et déployer l'application.
{% endstep %}
{% endstepper %}

## Comparaison des Frameworks

| Framework | Langage    | Popularité  | Facilité d'utilisation |
| --------- | ---------- | ----------- | ---------------------- |
| Flask     | Python     | Élevée      | Facile                 |
| Django    | Python     | Très élevée | Moyenne                |
| Express   | JavaScript | Élevée      | Facile                 |

## Exemple de Code

{% code title="app.py" %}
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def accueil():
    return "Bonjour, monde !"

if __name__ == '__main__':
    app.run(debug=True)
```
{% endcode %}
