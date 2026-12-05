# Grands modèles de langage et chaînes de Markov 🔗

Un modèle de langage (LLM) génère du texte **token par token** à partir d'un contexte de taille finie.
Ce projet montre que ce mécanisme définit une **chaîne de Markov**, et étudie en **Python** sa structure, sa vitesse de convergence, le rôle de la **température** et la génération de texte en français et en espagnol.

![Influence de la température](figures/04_temperature.png)

## 🎯 Questions étudiées

1. À quoi ressemble la matrice de transition d'un modèle de langage à contexte fini ?
2. À quelle vitesse la chaîne oublie-t-elle son contexte de départ, et qu'est-ce qui la fait varier ?
3. Comment la température du softmax agit-elle sur ce comportement ?
4. Que peut produire un générateur de texte purement markovien ?

## 🛠️ Méthodes

- **Modélisation** : états = contextes de longueur ≤ K ; transitions = ajout d'un token (ou glissement de la fenêtre).
- **Algèbre linéaire** : loi stationnaire (vecteur propre de valeur propre 1), valeurs propres, puissances de matrices.
- **Probabilités** : distance de variation totale, convergence géométrique, **borne de Doeblin**.
- **Softmax avec température** sur des logits dépendant du contexte.
- **Génération de texte** au niveau des caractères (chaînes d'ordre 1, 2 et 3) estimées sur un corpus.

## ✅ Résultats principaux

| Expérience | Résultat |
|---|---|
| Structure de la matrice | Matrice **creuse et en blocs** (états transitoires + classe récurrente) ; 14 états et 14,3 % de coefficients non nuls, exactement comme les formules théoriques |
| Convergence | **Géométrique** ; plus lente quand la fenêtre K augmente, plus rapide quand l'exploration ε augmente |
| Borne théorique | La convergence respecte la **borne de Doeblin** pour tous les états de départ (borne valide mais pessimiste) |
| Température | Vitesse de mélange λ = **tanh(1/2τ)** : 0,99 pour τ = 0,2 (lent), 0,25 pour τ = 2 (rapide), formule vérifiée numériquement |
| Génération de texte | La langue est reconnaissable dès l'ordre 1 ; l'ordre 3 forme des mots mais recopie le corpus (surapprentissage) ; aucun sens global |

| Structure de la matrice de transition | Convergence et borne de Doeblin |
|---|---|
| ![Matrice](figures/01_matrice_transition.png) | ![Borne](figures/03_borne_doeblin.png) |

![Convergence](figures/02_convergence.png)

**Exemple de texte généré (français, ordre 3) :**
> *il peu à peu tandisparaissaientemps quelquelque que qui s'allongeaient sans hâte, observant sur la nuit apparaissait de parfois, un homme marchait aussitôt…*

## 📚 Référence

Ce projet s'appuie sur l'article : O. Zekri, A. Odonnat, A. Benechehab, L. Bleistein, N. Boullé, I. Redko,
[*Large Language Models as Markov Chains*](https://arxiv.org/abs/2410.02724), arXiv:2410.02724, 2024.
Les expériences de ce dépôt en reprennent les idées principales sur des modèles simplifiés.

## ▶️ Reproduire l'analyse

```bash
pip install -r requirements.txt
jupyter notebook llm_chaines_de_markov.ipynb
```

Toutes les figures sont enregistrées dans `figures/`. Les graines aléatoires sont fixées : les résultats sont reproductibles.

## 📁 Structure

```
├── llm_chaines_de_markov.ipynb   # notebook complet (code, figures, interprétations)
├── figures/                      # figures générées par le notebook
└── requirements.txt              # bibliothèques Python
```

## 👤 Auteur

**Islahoudine Ahamada** — Master Mathématiques appliquées, Université Côte d'Azur
[LinkedIn](https://www.linkedin.com/in/ahamada-islahoudine-979ab328a/)

*Projet du cours Monte-Carlo et chaînes de Markov (M1, Université Côte d'Azur, 2025-2026).*
