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