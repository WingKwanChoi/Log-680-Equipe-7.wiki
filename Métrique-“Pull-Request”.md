# Métrique “Pull Request”

Nous avons également mis en place plusieurs métriques pour évaluer l'efficacité et la qualité de notre processus de gestion des Pull Requests. Ces métriques nous aident à comprendre les délais, les interactions et la qualité des contributions de code.

## Métrique PR1: Temps pour fusionner (Time to Merge)

Route: `GET /pull-requests/time-to-merge`

Cette métrique mesure le temps écoulé entre la création d'une Pull Request et sa fusion dans la base de code principale. Le temps pour fusionner permet d'évaluer la rapidité du processus d'intégration des modifications, identifiant les obstacles et améliorant la fluidité du flux de travail.

Extrait de code Python pour obtenir le temps pour fusionner une Pull Request:
```python
@app.get("/pull-requests/time-to-merge")
def get_time_to_merge(repo: str, pr_number: int):
    url = f"https://api.github.com/repos/{repo}/pulls/{pr_number}"
    headers = get_github_headers()
    response = requests.get(url, headers=headers)

    if response.status_code != 200:
        raise HTTPException(status_code=response.status_code, detail="GitHub API request failed")
    [...]
```

## Métrique PR2: Nombre de commentaires (Number of Comments)

Route: `GET /pull-requests/number-of-comments`

Cette métrique compte le nombre de commentaires laissés sur une Pull Request. Le nombre de commentaires est un indicateur de la rigueur des revues de code, aidant à assurer une évaluation minutieuse et à améliorer la qualité du code.

Extrait de code Python pour obtenir le nombre de commentaires sur une Pull Request :
```python
@app.get("/pull-requests/number-of-comments")
def get_number_of_comments(repo: str, pr_number: int):
    url = f"https://api.github.com/repos/{repo}/issues/{pr_number}/comments"
    headers = get_github_headers()
    response = requests.get(url, headers=headers)

    if response.status_code != 200:
        raise HTTPException(status_code=response.status_code, detail="GitHub API request failed")

    comments_data = response.json()
    return {"metric": "number_of_comments", "value": len(comments_data)}
```

## Métrique PR3: Nombre de révisions (Number of Reviews)

Route: `GET /pull-requests/number-of-reviews`

Cette métrique décompte le nombre de révisions effectuées sur une Pull Request. Le nombre de révisions indique le niveau d'attention porté à la qualité du code. Plus il y a de révisions, plus le processus de revue est approfondi, ce qui contribue à la robustesse et à la fiabilité du code.

Extrait de code Python pour obtenir le nombre de révisions sur une Pull Request :
```python
@app.get("/pull-requests/number-of-reviews")
def get_number_of_reviews(repo: str, pr_number: int):
    url = f"https://api.github.com/repos/{repo}/pulls/{pr_number}/reviews"
    headers = get_github_headers()
    response = requests.get(url, headers=headers)

    if response.status_code != 200:
        raise HTTPException(status_code=response.status_code, detail="GitHub API request failed")

    [...]
```

## Métrique PR4: Temps d'approbation (Approval Time)

Route: `GET /pull-requests/approval-time`

Cette métrique mesure le temps écoulé entre la soumission d'une Pull Request et son approbation par les relecteurs. Le temps d'approbation permet de comprendre la réactivité de l'équipe de revue de code, aidant à identifier les retards et à améliorer l'efficacité du processus d'approbation.

Extrait de code Python pour obtenir le temps d'approbation d'une Pull Request :
```python
@app.get("/pull-requests/approval-time")
def get_approval_time(repo: str, pr_number: int):
    url = f"https://api.github.com/repos/{repo}/pulls/{pr_number}/reviews"
    headers = get_github_headers()
    response = requests.get(url, headers=headers)

    if response.status_code != 200:
        raise HTTPException(status_code=response.status_code, detail="GitHub API request failed")

    reviews_data = response.json()
    from datetime import datetime

    [...]
```

## Métrique PR5: Nombre de modifications demandées (Number of Changes Requested)

Route: `GET /pull-requests/changes-requested`

Cette métrique compte le nombre de modifications demandées sur une Pull Request avant son approbation. Suivre cette métrique aide à identifier les domaines nécessitant des améliorations et à fournir des retours d'information.

Extrait de code Python pour obtenir le nombre de modifications demandées sur une Pull Request :
```python
@app.get("/pull-requests/changes-requested")
def get_changes_requested(repo: str, pr_number: int):
    url = f"https://api.github.com/repos/{repo}/pulls/{pr_number}/reviews"
    headers = get_github_headers()
    response = requests.get(url, headers=headers)

    if response.status_code != 200:
        raise HTTPException(status_code=response.status_code, detail="GitHub API request failed")

    [...]
```