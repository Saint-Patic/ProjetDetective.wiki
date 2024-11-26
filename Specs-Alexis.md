Lien vers le main.py :

https://github.com/Saint-Patic/ProjetDetective/blob/main/main.py

```python
def __init__(self, nom: str, date_de_debut: str, date_de_fin: str, liste_preuves=[], personne_impliquee=[]) -> None:
    """    Permet l'initialisation d'une instance de Enquete 
    Pre : nom est une chaîne != " ", date_de_debut est une chaîne au format "YYYY-MM-DD", date_de_fin est une chaîne au format "YYYY-MM-DD",
          liste_preuves est une liste qui peut-être vide, personne_impliquee est une liste qui peut-être vide,
    Post : Initialisation d'une instance Enquete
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