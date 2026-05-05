# Exercice 4 — Somme + fin personnalisée

## Objectif
Demander deux nombres à l’utilisateur, calculer leur somme, puis afficher le résultat avec une fin de ligne personnalisée.

## Code
```python
a = int(input("Entrez un premier nombre : "))
b = int(input("Entrez un second nombre : "))
fin = input("Entrez une fin de ligne personnalisée : ")

print("La somme est :", a + b, end=fin)
