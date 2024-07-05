### Étapes du pré-commit

#### 1. Pre-commit-hooks de GitHub

- [check-yaml](https://github.com/pre-commit/pre-commit-hooks), tente de charger tous les fichiers yaml pour vérifier la syntaxe.
- [end-of-file-fixer](https://github.com/pre-commit/pre-commit-hooks?tab=readme-ov-file#end-of-file-fixer), s’assure que les fichiers se terminent par une nouvelle ligne et seulement une nouvelle ligne.
- [trailing-whitespace](https://github.com/pre-commit/pre-commit-hooks?tab=readme-ov-file#trailing-whitespace), supprime les espaces blancs à la fin du texte.

#### 2. [Black](https://github.com/psf/black)

Formateur de code Python, un des plus utilisés, si ce n’est pas le plus utilisé. Il s’occupe d’uniformiser les tabulations et le format du code.

#### 3. [Pylint](https://github.com/pylint-dev/pylint)

Linter de code Python. Il s’occupe de vérifier que les bonnes pratiques soient respectées dans le code envoyé.

#### 4. Tests unitaires

Les tests unitaires présents sont exécutés à la fin. S’ils ne réussissent pas, le code ne sera pas envoyé.
