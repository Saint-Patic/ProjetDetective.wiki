    ```python
    def __init__(self, nom: str, date_de_debut: str, date_de_fin: str, liste_preuves=[], personne_impliquee=[]) -> None:
        """
        Pre : nom(str), date_de_debut(str) "YYYY-MM-DD", date_de_fin(str) "YYYY-MM-DD",
              liste_preuves(list), personne_impliquee(list),
        Post : Initialisation d'un objet Enquete
        """