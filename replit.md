# Ejercicios sobre el uso de Listas y Pilas (C)

## Overview
A C programming lab exercise project focused on implementing List (ArrayList) and Stack (Pila) data structures. This is a student lab assignment — only `exercises.c` should be modified.

## Project Structure
- `exercises.c` — Student implementation file (the only file to be modified)
- `arraylist.h` / `arraylist.c` — ArrayList TDA (Type Abstract Data) implementation
- `stack.h` — Stack TDA interface
- `test.c` — Test suite (do not modify)
- `test.sh` — Build and test runner script
- `README.md` — Lab instructions (in Spanish)

## Running Tests
Open the Shell and run:
```bash
bash test.sh
```
This compiles `test.c` with `gcc` and runs all 5 exercise tests, showing pass/fail results and a total score.

## Workflow
- **Start application**: Runs `bash test.sh` (console output)
- No frontend/backend servers — pure C command-line project

## Language & Build
- Language: C (GCC 14)
- Build: `gcc -g test.c -Wall -Werror -o a.out`
- No package manager required

## Exercises
1. `crea_lista()` — Create a list with integers 1-10
2. `sumaLista(List *L)` — Sum all elements in a list
3. `eliminaElementos(List *L, int elem)` — Remove all occurrences of elem from list
4. `copia_pila(Stack *P1, Stack *P2)` — Copy stack P1 into P2 maintaining order
5. `parentesisBalanceados(char *cadena)` — Check if parentheses/brackets are balanced
