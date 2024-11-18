Lien vers le main.py :

https://github.com/Saint-Patic/ProjetDetective/blob/main/main.py

```python
def __init__(self, nom: str, date_de_debut: str, date_de_fin: str, liste_preuves=[], personne_impliquee=[]) -> None:
    """
    Pre : nom(str), date_de_debut(str) "YYYY-MM-DD", date_de_fin(str) "YYYY-MM-DD",
          liste_preuves(list), personne_impliquee(list),
    Post : Initialisation d'un objet Enquete
    """
```

```python
def __str__(self) -> str:
    """
    Pre : /
    Post : Retourne une chaîne qui donne les différentes informations de l'enquête,
           son ID, son nom, sa date de début et de fin, les preuves et les personnes impliquées
    """
```

```python
def afficher_interrogatoires(self, num_enquete):
    """
    Pre : num_enquete(int)
    Post : Affiche les différents interrogatoires qui se sont passés dans l'enquête
    """
```

```python
def add_personne(self, personne):
    """
    Pre : personne(obj)
    Post : Ajoute une Personne dans la liste des personnes impliquées dans l'enquête
    """
    return self.personne_impliquee.append(personne)
```

```python
def add_enquetes_liees(self, enquete):
    """
    Pre : enquete(obj)
    Post : Créer un lien entre deux enquêtes
    """
    return self.enquetes_liees.append(enquete)
```

```python
def afficher_enquetes_liees(self, indentation=4):
    """
    Pre : indentation(int)
    Post : Affiche les différentes enquêtes liées à l'enquête
    """
```

```python
def add_evenement(self, nom_evenement):
    """
    Pre : nom_evenement(str)
    Post : Ajoute un évènement à l'enquête
    """
```

```python
def afficher_evenements(self, indentation=4):
    """
    Pre : indentation(int)
    Post : Affiche les différents évènements de l'enquête
    """
```

```python
def add_preuves(self, nom_preuves):
    """
    Pre : nom_preuves(str)
    Post : Ajoute une preuve à l'enquête
    """
```

```python
def afficher_preuves(self, indentation=4):
    """
    Pre : indentation(int)
    Post : Affiche les différentes preuves de l'enquête
    """
```

```python
def generer_rapport(id):
    """
    Pre : id(int)
    Post : Génère un rapport de l'enquête correspondant à l'ID en question
    """
```

```python
def cloturer_enquete(self) -> None:
    """
    Pre : /
    Post : Supprime une enquête en cours
    """
```

```python
def afficher_enquetes():
    """
    Pre : /
    Post : Affiche les différentes enquêtes existantes
    """
```