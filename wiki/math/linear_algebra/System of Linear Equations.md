# Vector and Matrix Operations

## Vector Addition and Matrix Addition

- Vectors add element-wise: $(u + v)_i = u_i + v_i$
- Matrices add element-wise: $(A + B)_{ij} = A_{ij} + B_{ij}$
- Both require matching dimensions

## Matrix Multiplication

- $(AB)_{ij} = \sum_k A_{ik} B_{kj}$ — row of A dotted with column of B
- Not commutative: $AB \neq BA$ in general
- Associative: $A(BC) = (AB)C$

### Inverse Matrices and Determinants

- $A^{-1}$ exists iff $\det(A) \neq 0$ (matrix is nonsingular)
- $AA^{-1} = A^{-1}A = I$
- Determinant measures how much a matrix scales volume; zero determinant means the transformation collapses a dimension
- For 2x2: $\det\begin{pmatrix}a & b \\ c & d\end{pmatrix} = ad - bc$

## Vector Multiplication

### Dot Product

- $u \cdot v = \sum_i u_i v_i = \|u\|\|v\|\cos\theta$
- Measures how much two vectors point in the same direction
- Zero dot product means orthogonal (perpendicular)

### Norms

- $\|v\|_2 = \sqrt{\sum_i v_i^2}$ — Euclidean length
- $\|v\|_1 = \sum_i |v_i|$ — Manhattan distance
- $\|v\|_\infty = \max_i |v_i|$

### Angles Between Vectors

- $\cos\theta = \frac{u \cdot v}{\|u\|\|v\|}$
- Useful for measuring similarity (cosine similarity in ML)

## Matrix-Vector Multiplication

- $Ax$ is a linear combination of the columns of $A$, weighted by entries of $x$
- $Ax = x_1 a_1 + x_2 a_2 + \cdots + x_n a_n$ where $a_i$ are columns of $A$
- This is the key geometric intuition: matrix-vector multiply combines column vectors

### Linear Combination of Vectors

- A vector $b$ is a linear combination of $\{v_1, \ldots, v_n\}$ if $b = c_1 v_1 + \cdots + c_n v_n$ for some scalars $c_i$
- The set of all linear combinations is the span (column space for a matrix)

## Other Matrix Operations

### Transpose and Symmetric Matrices

- $(A^T)_{ij} = A_{ji}$ — flip rows and columns
- Symmetric: $A = A^T$ (e.g. covariance matrices, Hessians)
- $(AB)^T = B^T A^T$

### Trace

- $\text{tr}(A) = \sum_i A_{ii}$ — sum of diagonal entries
- $\text{tr}(AB) = \text{tr}(BA)$ (cyclic property)
- Equals sum of eigenvalues

# System of Linear Equations $Ax = b$

## Easy Cases: Triangular Matrices and Back Substitution

- Upper triangular system: solve bottom row first, substitute upward
- Lower triangular system: solve top row first, substitute downward
- $O(n^2)$ operation count — much cheaper than general solve ($O(n^3)$)

## Elimination, Row Echelon Form, and Reduced Row Echelon Form

### Elementary Row Operations

- Row swap: exchange two rows
- Row scaling: multiply a row by a nonzero scalar
- Row addition: add a scalar multiple of one row to another
- These operations don't change the solution set — they produce equivalent systems

### REF and RREF Conditions

- REF: all zero rows at bottom, each leading entry (pivot) is to the right of the pivot above, zeros below all pivots
- RREF: additionally, each pivot is 1 and has zeros above it as well
- Every matrix has a unique RREF; REF is not unique

### Gaussian Elimination

- Gaussian elimination: apply elementary row operations to introduce zeros below pivots
- Pivot columns correspond to basic variables; non-pivot columns correspond to free variables

# Existence and Uniqueness of Solution

## Finding Pivot and Free Columns in Reduced Form

- A pivot is the leftmost nonzero entry in each row of REF/RREF
- Pivot columns contain a pivot; free columns do not
- Pivot columns → basic variables (determined by the system)
- Free columns → free variables (can be set to any value, generating families of solutions)

## Rank

- Rank of $A$ = number of pivots = dimension of column space
- $\text{rank}(A) \leq \min(m, n)$ for an $m \times n$ matrix
- Rank tells you how many "independent constraints" the system actually imposes

## Conditions for Existence and Uniqueness Based on Pivots and Free Columns

- Unique solution: $\text{rank}(A) = n$ (no free columns) and $b$ is in column space
- No solution: the augmented matrix $[A|b]$ has a pivot in the last column (inconsistent)
- Infinite solutions: free columns exist and system is consistent — each free variable gives a degree of freedom
- Full column rank ($r = n$): at most one solution
- Full row rank ($r = m$): at least one solution (every $b$ is reachable)

## Elimination with No Row Exchange: $A = LU$

- Factor $A$ into lower triangular $L$ times upper triangular $U$
- $L$ stores the multipliers used during elimination; $U$ is the row echelon form
- To solve $Ax = b$: first solve $Ly = b$ (forward substitution), then $Ux = y$ (back substitution)
- Works when no row exchanges are needed (all pivots are nonzero in order)
- With row exchanges: $PA = LU$ where $P$ is a permutation matrix
