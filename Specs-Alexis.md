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
def generer_rapport(id):
    """    Génère un rapport sur l'enquête dont l'id correspond en y affichant les différentes informations concernant l'enquête, son nom, son id, etc
    Pre : id est un entier positif
    Post : Afiiche le rapport de l'enquête
    """
```

```python
def afficher_interrogatoires(self, num_enquete):
    """    Affiche les différents interrogatoires faisant partie d'une Enquete grâce au numéro d'enquête donné en paramètre
    Pre : num_enquete est un entier positif
    Post : Affiche les différents interrogatoires qui se sont passés dans l'enquête
    """
```

```python
def add_personne(self, personne):
    """    Ajoute une/ou plusieurs personnes dans la liste des personnes impliquées de l'enquête concernée, la personne est aussi ajoutée dans un fichier 
           JSON sous la forme d'un dictionnaire
    Pre : personne est une instance de Personne
    Post : Ajoute une Personne dans la liste des personnes impliquées dans l'enquête
    """
```

```python
def add_enquetes_liees(self, enquete):
    """    Ajoute une/ou plusieurs enquêtes dans la liste des enquêtes liées de l'enquête concernée
    Pre : enquete est une instance de Enquete
    Post : Ajoute une Enquete dans la liste des enquêtes liées de l'enquete concernée
    """
```