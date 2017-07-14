# List of functions

* [`cmat_malloc`](#cmat_malloc) - Allocate memory for a matrix
* [`cmat_malloc_shape`](#cmat_malloc_shape) - Allocate memory for a matrix
* [`cmat_from_file`](#cmat_from_file) - Create a matrix from file
* [`cmat_free`](#cmat_free) - Free the memory allocated by the matrix
* [`cmat_set`](#cmat_set) - Set value in the matrix
* [`cmat_get`](#cmat_get) - Get value from the matrix




***



## cmat_malloc

**Syntax** : `MATRIX* cmat_malloc(int rows, int cols);`

**Description** : Allocates memory for a matrix with size `rows`x`cols` and returns the pointer to the `MATRIX` structure.

***

## cmat_malloc_shape

**Syntax** : `MATRIX *cmat_malloc_shape(MATRIX *m);`

**Description** :

***

## cmat_from_file

**Syntax** : `MATRIX *cmat_from_file(int rows, int cols, const char *file);`

**Description** :

***

## cmat_free

**Syntax** : `void cmat_free(MATRIX *);`

**Description** :

***

## cmat_set

**Syntax** : `int cmat_set(MATRIX *, int, int, double);`

**Description** :

***

## cmat_get

**Syntax** : `double cmat_get(MATRIX *, int, int);`

**Description** :

***