---
title: INFO702
summary: Programmation générique en C++
date: 2026-10-27
type: docs
tags:
  - lecture
  - c++
---

## INFO702 - Programmation générique en C++

> Cours du semestre 7 de Master Informatique, CMI4 Informatique.
> <a style="color:#907bf7;">[Jacques-Olivier Lachaud, August 2025]</a>
> <a style="color:#ff0000;">[mise à jour, October 2026]</a>

Ces ressources sont des outils de travail et de révision. Elles ne
remplacent pas les cours et/ou les td, qui peuvent contenir d'autres
informations.

### Cours

* [Notes de cours (PDF)](Cours/notes-de-cours.pdf), mise à jour en
  27/10/2026. Version entièrement mise à jour, intègre notamment les
  concepts du standard c++20, la méta-programmation moderne, les
  exceptions, les vues, les ranges.

* [Cours 1](/misc/lecture-c++-with-rationnels) références, POO, surcharge d'opérateurs 

### Fiches de TDs

* [TD1  (PDF)](TDs/td-1.pdf) Références, POO, surcharge d'opérateurs, polymorphisme <a style="color:#ff0000;">[mise à jour, Octobre 2026]</a>
  - correction vecteurs: [Vecteur.hpp](TDs/Vecteur.hpp) [Vecteur.cpp](TDs/Vecteur.cpp)
  <!--
  - correction matrices: [Matrice.hpp](TDs/Matrice.hpp) [Matrice.cpp](TDs/Matrice.cpp) [spirograph.cpp](TDs/spirograph.cpp) 
  - correction damier [damier.cpp](TDs/damier.cpp)
  -->
  
* [TD2  (PDF)](TDs/td-2.pdf) Fonctions génériques, classes génériques, spécialisation, lambdas <a style="color:#ff0000;">[mise à jour, Novembre 2026]</a>
  - correction arbres/ABR [arbres.cpp](TDs/arbres.cpp)

### Divers

* [TD sur les rationnels](/misc/td-rationnels) POO, surcharge d'opérateurs
* [CC1 Interrogation de C++ – bases, POO et mémoire](TDs/cc1.pdf) / [Solution](TDs/cc1-sol.pdf)

### TPs

* Aller à la [Pages des TPs](Tests/html/index.html).

### Annales

* [Examen 2022-2023 (PDF)](Annales/examen-2022-2023.pdf) / [Corrigé (PDF)](Annales/examen-2022-2023-sol.pdf)


### Exemples de code C++

Les codes sont compilés à l'aide de la commande:
```shell
g++ -std=c++11 lesson-x-y.cpp
```

1. Premiers exemples de code C++, similitudes avec le C, couleurs dans la console, flux d'entrée/sortie, classe `std::string`
    [lesson-1-a.cpp](Lessons/lesson-1-a.cpp)
    [lesson-1-b.cpp](Lessons/lesson-1-b.cpp)
    [lesson-1-c.cpp](Lessons/lesson-1-c.cpp)
    [lesson-1-d.cpp](Lessons/lesson-1-d.cpp)
    [lesson-1-e.cpp](Lessons/lesson-1-e.cpp)
    [lesson-1-f.cpp](Lessons/lesson-1-f.cpp)

2. Traitement de tableaux, à la C, surcharge de fonctions
    [lesson-2-a.cpp](Lessons/lesson-2-a.cpp)
    [lesson-2-b.cpp](Lessons/lesson-2-b.cpp)

3. programmation objet et polymorphisme
    [lesson-2-c.cpp](Lessons/lesson-2-c.cpp)
    [lesson-2-d.cpp](Lessons/lesson-2-d.cpp)

4. fonctions génériques (template) à 1 ou plusieurs paramètres de type. 
    [lesson-2-e.cpp](Lessons/lesson-2-e.cpp)
    [lesson-2-f.cpp](Lessons/lesson-2-f.cpp)

5. Programmation fonctionnelle avec des lambda-expressions.
    [lesson-2-g.cpp](Lessons/lesson-2-g.cpp)

### Ancien site web

* [INFO702](http://os-vps418.infomaniak.ch:1250/mediawiki/index.php/INFO702_:_Programmation_générique_et_C%2B%2B) Generic programming in C++, (Lectures/Seminars/Practicals)

### History

* Responsable 2023-2024 Cours/TD/TP : J.-O. Lachaud
