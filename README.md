<img
      src="https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExZnh6dXNlbjVrbHVnMGNjNDh3YXA2emRyMHd2am0xaXdodG4zMHZiMiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/MCMHrLVUhsBW0ZgcAD/giphy.gif"
      alt="dev"
      width="100%"
      height="300px"
    />

# Verbecko Ui

UI components, design guidelines, and tokens for Verbecko products

## Identité & Philosophie

- **Emblème principal :** icône en **V** composée de bandes courbées s'évasant vers la droite.
- **Direction visuelle :** alternance claire entre surfaces blanches, gris doux et zones sombres, avec des filets fins et un rendu plat.
- **Mode sans bordure :** les champs et sélecteurs de saisie/édition (`Input`, `Searchbox`, etc.) adoptent par défaut un rendu sans bordure (`borderless = true` par défaut) façon fiche d'édition/détails, tout en restant configurables avec bordure si besoin.
- **Page démo (`demo/`) :** une page pour afficher le rendu de chaque composant et tester ses options.

## Structure du dépôt

```text
src/
├── ui/
│   ├── Button/
│   ├── Input/
│   ├── Searchbox/
│   ├── Checkbox/
│   ├── Switch/
│   ├── Datatable/
│   ├── Dropdown/
│   ├── Uploader/
│   ├── Feedback/
│   └── Dialog/
├── layout/
│   ├── Navbar/
│   └── Ribbon/
└── demo/
```

**demo** est la page présentant le rendu de chaque composant ainsi que ses options
