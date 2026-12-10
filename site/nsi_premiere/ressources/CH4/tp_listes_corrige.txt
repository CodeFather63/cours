# TP Listes — corrigé
# (Les exercices E et F, dichotomie et Sudoku, sont traités à part, cf. Sudoku.pdf)
from math import sqrt
from random import randint


def test(nom, obtenu, attendu):
    """Compare le résultat de ta fonction avec le résultat attendu."""
    if obtenu == attendu:
        print("✔", nom)
    else:
        print("✘", nom, "→ obtenu", obtenu, "au lieu de", attendu)


# ===== PARTIE 1 : échauffement =====
def somme(tab):
    s = 0
    for x in tab:
        s = s + x
    return s


def maximum(tab):
    m = tab[0]  # piège : ne pas démarrer à 0, un tableau peut être tout négatif
    for x in tab:
        if x > m:
            m = x
    return m


def indice_max(tab):
    m = tab[0]
    indice = 0
    for i in range(len(tab)):
        if tab[i] > m:
            m = tab[i]
            indice = i
    return indice


def compter(tab, x):
    n = 0
    for e in tab:
        if e == x:
            n = n + 1
    return n


def pairs(tab):
    res = []
    for x in tab:
        if x % 2 == 0:
            res.append(x)
    return res


def a_lenvers(tab):
    res = []
    for i in range(len(tab) - 1, -1, -1):
        res.append(tab[i])
    return res


def sans_doublon(tab):
    res = []
    for x in tab:
        if x not in res:
            res.append(x)
    return res


def demo_carnet_notes():
    """Exercice 7 : uniquement des méthodes de liste, pas de boucle."""
    notes = [12, 15, 9, 18, 7]
    notes.append(14)
    print(notes)
    notes.remove(9)
    print(notes)
    derniere = notes.pop()
    print(derniere, notes)
    notes.insert(1, 10)
    print(notes)


# ===== PARTIE 2 : exercices de concours =====
def recherche(tab, n):
    # Question : en une seule boucle "dans le sens habituel", on garde
    # à jour l'indice à chaque fois qu'on retrouve n : à la fin de la
    # boucle, il reste forcément la DERNIÈRE occurrence trouvée.
    # Dans l'autre sens (range(len(tab)-1, -1, -1)), la première
    # occurrence rencontrée est déjà la dernière du tableau : on peut
    # donc s'arrêter immédiatement avec un return, ce qui est plus
    # rapide si l'occurrence est trouvée tôt.
    indice = len(tab)
    for i in range(len(tab)):
        if tab[i] == n:
            indice = i
    return indice


def moyenne(tab):
    if len(tab) == 0:
        return "erreur"
    return somme(tab) / len(tab)


def distance(point1, point2):
    """Calcule la distance entre deux points."""
    assert len(point1) == 2 and len(point2) == 2, "un point doit avoir 2 coordonnées"
    return sqrt((point1[0] - point2[0]) ** 2 + (point1[1] - point2[1]) ** 2)


assert distance((1, 0), (5, 3)) == 5.0, "erreur de calcul"


def plus_courte_distance(tab, depart):
    """Renvoie le point du tableau tab se trouvant à la plus courte distance du point depart."""
    point = tab[0]
    min_dist = distance(tab[0], depart)
    for i in range(1, len(tab)):
        if distance(tab[i], depart) < min_dist:
            point = tab[i]
            min_dist = distance(tab[i], depart)
    return point
    # Pourquoi (2, 5) et pas (5, 2) ? Les deux sont à la même distance de
    # (0, 0), mais (2, 5) est rencontré en premier et la condition est
    # stricte (<) : (5, 2), à distance égale, ne remplace donc pas (2, 5).
    # Avec <= à la place de <, c'est le DERNIER point à distance minimale
    # rencontré qui gagnerait, donc ici (5, 2).


assert plus_courte_distance([(7, 9), (2, 5), (5, 2)], (0, 0)) == (2, 5), "erreur"


# ===== PARTIE 3 : Mastermind =====
def generecodesansdoublon():
    code = []
    while len(code) < 4:
        chiffre = randint(1, 6)
        if chiffre not in code:
            code.append(chiffre)
    return code


def propositionsansdoublon(proposition):
    for x in proposition:
        if compter(proposition, x) > 1:
            return False
    return True


def convertir(texte):
    res = []
    for caractere in texte:
        if caractere not in "0123456789":
            return []
        res.append(int(caractere))
    return res


def proposition_valide(proposition):
    if len(proposition) != 4:
        return False
    for x in proposition:
        if x < 1 or x > 6:
            return False
    return propositionsansdoublon(proposition)


def resultat(proposition, code):
    res = ""
    nb_blancs = 0
    for i in range(4):
        if proposition[i] == code[i]:
            res = res + "N"
        elif proposition[i] in code:
            nb_blancs = nb_blancs + 1
    res = res + "B" * nb_blancs
    return res


def jouer():
    code_secret = generecodesansdoublon()
    historique = []
    for essai in range(1, 6):
        saisie = input("Proposition (4 chiffres entre 1 et 6, sans doublon) : ")
        proposition = convertir(saisie)
        while not proposition_valide(proposition):
            saisie = input("Proposition invalide, recommence : ")
            proposition = convertir(saisie)
        reponse = resultat(proposition, code_secret)
        historique.append((proposition, reponse))
        for i in range(len(historique)):
            print("essai", i + 1, ":", historique[i][0], "->", historique[i][1])
        if reponse == "NNNN":
            print("Bravo, trouvé en", essai, "essai(s) !")
            return
    print("Perdu ! Le code était", code_secret)


# ===== TESTS =====
def tests_partie1():
    test("somme", somme([5, 3, 8]), 16)
    test("somme vide", somme([]), 0)
    test("maximum", maximum([3, 9, 2, 9]), 9)
    test("maximum négatifs", maximum([-5, -2, -8]), -2)
    test("indice_max", indice_max([3, 9, 2, 9]), 1)
    test("compter", compter([1, 2, 1, 3, 1], 1), 3)
    test("pairs", pairs([1, 2, 3, 4, 6, 7]), [2, 4, 6])
    test("a_lenvers", a_lenvers([1, 2, 3, 4]), [4, 3, 2, 1])
    test("sans_doublon", sans_doublon([1, 2, 1, 3, 2]), [1, 2, 3])


def tests_partie2():
    test("recherche 1", recherche([5, 3], 1), 2)
    test("recherche 2", recherche([2, 4], 2), 0)
    test("recherche 3", recherche([2, 3, 5, 2, 4], 2), 3)
    test("moyenne 1", moyenne([5, 3, 8]), 5.333333333333333)
    test("moyenne 2", moyenne([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]), 5.5)
    test("moyenne vide", moyenne([]), "erreur")
    test("distance", distance((1, 0), (5, 3)), 5.0)
    test("plus_courte", plus_courte_distance([(7, 9), (2, 5), (5, 2)], (0, 0)), (2, 5))


def tests_mastermind():
    c = generecodesansdoublon()
    test("code : 4 chiffres", len(c), 4)
    test("code : sans doublon", propositionsansdoublon(c), True)
    test("sansdoublon non", propositionsansdoublon([1, 2, 1, 4]), False)
    test("convertir", convertir("3415"), [3, 4, 1, 5])
    test("valide", proposition_valide([3, 4, 1, 5]), True)
    test("valide 7", proposition_valide([3, 4, 1, 7]), False)
    test("valide 3 chiffres", proposition_valide([3, 4, 1]), False)
    test("résultat BB", resultat([3, 4, 1, 5], [6, 3, 2, 1]), "BB")
    test("résultat NBB", resultat([6, 1, 3, 4], [6, 3, 2, 1]), "NBB")
    test("résultat NNNN", resultat([6, 3, 2, 1], [6, 3, 2, 1]), "NNNN")


tests_partie1()
tests_partie2()
tests_mastermind()
# jouer()
