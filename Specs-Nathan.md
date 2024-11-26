lien des codes : 
* https://github.com/Saint-Patic/ProjetDetective/blob/main/classes/temoin.py 
* https://github.com/Saint-Patic/ProjetDetective/blob/main/classes/person.py 

```python
def __init__(
    self,
    nom: str,
    prenom: str,
    date_de_naissance: str,
    sexe: str = "pas de sexe précisé",
    **kwargs,
):
    """
    Méthode afin d'initialiser un Temoin qui hérite des méthodes de la classe Personne
    Pre : nom (str), prenom (str), date_de_naissance (str) au format "YYYY-MM-DD", sexe (str) (optionnel), kwargs (dict) (optionnel)
    Post : Crée une instance de la classe Temoin avec les attributs spécifiés
    """
```



```python
def add_temoinage(self, commentaire, date_de_reception):
    """
    Cette méthode permet d'ajouter dans une liste un couple date: commentaire représentant la date du témoignage et ce qui a été dit
    Pre : commentaire (str), date_de_reception (str) au format "YYYY-MM-DD"
    Post : Ajoute un témoignage à la liste des témoignages du témoin
    """
```


```python
def date_de_deces(self, valeur: str) -> None:
    """
    Setter de l'attribut date_de_deces qui vérifie que la valeur passée en paramètre est compatible avec la date de naissance
    Pre : valeur (str) au format "YYYY-MM-DD"
    Post : Définit la date de décès, lève une exception si la date est dans le futur ou avant la date de naissance
    Raise ValueError: si la date de décès est dans le futur ou avant la date de naissance
    """
```

```python
def ajouter_interrogatoire(self, date: str, enqueteur, num_enquete: int) -> None:
    """
    Méthode ajoutant à une liste un dictionnaire représentant un interrogatoire entre un employé de police et la personne interrogée. Chaque 
    interrogatoire est liée à une enquête et peut être retrouvée grâce à date ou à l'id/num de l'enquête
    Pre : date (str) au format "YYYY-MM-DD", enqueteur (Personne), num_enquete (int)
    Post : Ajoute un interrogatoire à la liste des interrogatoires, lève une exception si l'enquêteur ou l'interrogé est né après la date ou est mort
    Raise ValueError : si l'interrogatoire se déroule alors qu'un des deux participants n'est pas né ou est décédé
    """
```

```python
def obtenir_interrogatoires(self, date: str) -> list:
    """
    Méthode qui récupère tous les interrogatoires qu'une personne a passées selon une date désirée
    Pre : date (str) au format "YYYY-MM-DD"
    Post : Retourne la liste des interrogatoires pour une date donnée, lève une exception si la date est invalide ou si aucun interrogatoire n'est trouvé
    Raise KeyError : si aucun interrogatoire trouvé pour la date donnée
    """
```