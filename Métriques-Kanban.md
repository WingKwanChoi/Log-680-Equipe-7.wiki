# Métriques Kanban

Dans le cadre de notre projet, nous avons mis en place diverses métriques Kanban pour évaluer et optimiser notre processus de développement. Ces métriques nous permettent de suivre et d'analyser l'efficacité de notre flux de travail.

## Métrique 1: Temps (lead time) pour une tâche donnée

Route: `GET /kanban/lead-time-task`

Cette métrique mesure le temps écoulé entre la création et la clôture d'une tâche spécifique. Le lead time pour une tâche donnée permet de comprendre combien de temps il faut pour accomplir une tâche individuelle, identifiant ainsi les retards potentiels et améliorant la gestion des délais.

Extrait de code Python pour calculer le lead time pour une tâche donnée :

```python
def get_lead_time_for_task(owner, repo, task_id):
    issue = get_github_issue(owner, repo, task_id)
    if not issue:
        raise HTTPException(status_code=404, detail="Task not found")
    created_at = datetime.strptime(issue['created_at'], '%Y-%m-%dT%H:%M:%SZ')
    closed_at = datetime.strptime(issue['closed_at'], '%Y-%m-%dT%H:%M:%SZ')
    lead_time = (closed_at - created_at).total_seconds()
    return {'lead_time': lead_time}
```

## Métrique 2: Temps (lead time) pour les tâches terminées dans une période donnée

Route: `GET /kanban/lead-time-period`

Cette métrique calcule le temps moyen de réalisation des tâches terminées au cours d'une période définie. Le lead time pour une période donnée aide à évaluer l'efficacité globale du flux de travail pendant une période spécifique, permettant d'identifier les tendances et d'ajuster les processus pour améliorer l'efficacité.

Extrait de code Python pour calculer le lead time pour les tâches terminées dans une période donnée:
```python
def get_lead_time_for_period(owner, repo, start_date, end_date):
    issues = get_github_issues(owner, repo, state='closed', since=start_date, until=end_date)
    lead_times = []
    for issue in issues:
        created_at = datetime.strptime(issue['created_at'], '%Y-%m-%dT%H:%M:%SZ')
        closed_at = datetime.strptime(issue['closed_at'], '%Y-%m-%dT%H:%M:%SZ')
        lead_time = (closed_at - created_at).total_seconds()
        lead_times.append(lead_time)
    return {'lead_times': lead_times}
```

## Métrique 3: Nombre de tâches actives pour une colonne donnée

Route: `GET /kanban/active-tasks`

Cette métrique compte le nombre de tâches en cours dans une colonne spécifique du tableau Kanban. Suivre le nombre de tâches actives aide à comprendre la charge de travail actuelle et à identifier les problèmes, facilitant ainsi la gestion des ressources et la planification.

Extrait de code Python pour obtenir le nombre de tâches actives dans une colonne donnée :
```python
def get_active_tasks(owner: str, repo: str, project_number: int, column_name: str = None):
    query = """
    query($owner: String!, $repo: String!, $projectNumber: Int!) {
        repository(owner: $owner, name: $repo) {
            projectV2(number: $projectNumber) {
                items(first: 100) {
                    nodes {
                        id
                        content {
                            ... on Issue {
                                title
                            }
                        }
                        fieldValues(first: 100) {
                            nodes {
                                ... on ProjectV2ItemFieldTextValue {
                                    text
                                }
                                ... on ProjectV2ItemFieldSingleSelectValue {
                                    name
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    """
    variables = {
        "owner": owner,
        "repo": repo,
        "projectNumber": project_number
    }
    [...]
```

## Métrique 4: Nombre de tâches complétées pour une période donnée

Route: `GET /kanban/completed-tasks`

Cette métrique décompte le nombre de tâches terminées au cours d'une période définie. Le nombre de tâches complétées permet de mesurer la productivité de l'équipe sur une période donnée, aidant à évaluer la performance et à planifier les futurs cycles de travail.

Extrait de code Python pour obtenir le nombre de tâches complétées dans une période donnée :
```python
def get_completed_tasks(owner, repo, start_date, end_date):
    issues = get_github_issues(owner, repo, state='closed', since=start_date, until=end_date)
    return {'completed_tasks': len(issues)}
```