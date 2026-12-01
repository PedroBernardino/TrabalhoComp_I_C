# Matrix Operations in C

Final assignment for the **Computer Programming I** course at UFRJ (2019), written in pairs with [@vagnerpavani](https://github.com/vagnerpavani). It is a terminal menu program for working with `float` matrices using dynamic memory allocation. Comments are in Portuguese.

## Features

- Load a matrix from the keyboard or from a binary file, and save it to a binary file
- Print a matrix and read or change individual elements
- Add, multiply and transpose matrices
- Check whether a matrix is identity, upper triangular or lower triangular
- Sum the neighbors of a given element

The matrix library (`matriz.h` / `opsmatriz.c`) is kept separate from the menu interface (`interface.c`).

## Running

```bash
gcc -o matriz interface.c opsmatriz.c
./matriz
```

Best viewed in a terminal of at least 113 columns by 35 lines.
