The following lays out the development plan for version 0.2. To help manage workload we will have the following point system where any individual will not be doing any more than 4 points of work in a week. First for revisions the points are as follows:

| Point | Description|
|-------|------------|
| 2| A PR whose main file more than 2 data structures|
| 1| A PR whose main file has 2 data structures or 2nd revision of 2 point PR|
|0.5| A 2nd revision of a 1 point PR or 3rd revision of 2 point PR or Small abstract type PR|
|0.25| A 3rd Revision of a 1 point PR or 4th revision of 2 point PR|

## Version 0.2.1
The first incrementation of version 0.2.1 will be made when we have built the basics of what is currently in version 0.1. Specifically, we will have built:

### Solvers
1. Row_Projection(Kaczmarz Solver)
2. Col_Projection (Coordinate Descent)

### Approximators
1. Random RangeFinder (Randomized QR)
2. Randomized SVD

### Compressors
1. Sparse Sign 
2. Gaussian
3. SRHT
4. FJLT

### Loggers
1. Basic Logger
2. MA Logger 

### SubSolvers
1. LQ Solver
2. QR Solver

### Schedule for Version 0.2.1
- Week of Jan 5th:
  - PRs to be reviewed (2):
    - Compressors (.5)
    - Approximators (.5)
    - Solvers (.5)
    - RLinearAlgebra (.5)
- Week of Jan 12th:
  - PRs to be reviewed (2):
    - Compressors (.25)
    - Approximators (.25)
    - Solvers (.25)
    - RLinearAlgebra (.25)
    - SparseSign (1)
- Week of Jan 19th:
  - PRs to be reviewed (2.5):
    - SparseSign (.5)
    - Loggers (.5)
    - SubSolvers (.5)
    - BasicLogger (1)
- Week of Jan 26th:
  - PRs to be reviewed (3.25):
    - SparseSign (.25)
    - Loggers (.25)
    - SubSolvers (.25)
    - BasicLogger (.5)
    - LQSolver (1)
    - QRSolver (1)
- Week of Feb 1st:
  - PRs to be reviewed (2.25):
    - BasicLogger (.25)
    - LQSolver (.5)
    - QRSolver (.5)
    - Gaussian (1)
- Week of Feb 8th:
  - PRs to be reviewed (4):
    - LQSolver (.25)
    - QRSolver (.25)
    - Gaussian (1)
    - KaczmarzSolver (2)
- Week of Feb 15th:
  - PRs to be reviewed (3.5):
    - Gaussian (.5)
    - KaczmarzSolver (1)
    - RandRangeFinder (2)
- Week of Feb 22nd:
  - PRs to be reviewed (3.5):
   - Gaussian (.25)
   - KaczmarzSolver (.5)
   - RandRangeFinder (1)
   - CoordinateDescent (2)
- Week of March 1st:
  - PRs to be reviewed (3.75):
   - KaczmarzSolver (.25)
   - RandRangeFinder (.5)
   - CoordinateDescent (1)
   - RandSVD (1)
- Week of March 8th:
  - PRs to be reviewed (1.25):
    - RandRangeFinder (.25)
    - CoordinateDescent (.5)
    - RandSVD (.5)
- Week of March 15th:
  - PRs to be reviewed (0.5):
    - CoordinateDescent (.25)
    - RandSVD (.25)

**Version 0.2.1 Completed by March 22nd**

## Version 0.2.2
We will be able to increment when we have finished all the compressors.
### Compressors
1. CountSketch
2. BlockFJLT
3. CyclicSampling
4. SamplingWithoutReplacement
5. Sketch With Uniform entries
6. AchlioptasSketch (Rademacher)

## Version 0.2.3
Here we implement CUR approaches for the Approximators
### Approximators
1. LeverageScore
2. Sketch and Pivot QR
3. Sketch and Pivot LQ
4. Pivot LQ
5. Pivot QR
6. Osinsky
7. IterativeCUR

## Version 0.2.4
Here we focus on SubSolvers
### SubSolvers
1. LU Solver
2. Cholesky Solver
3. LSQR
4. LSMR
5. CG
6. BICGSTAB
7. GMRES

## Version 0.2.5
Next we focus on the Non Projection Based Solvers
### Solvers
1. Iterative Hessian Sketch
2. Preconditioned Krylov (LSRN and Blendenpik)
3. FOSSILS
4. Sketch and Solve
5. Randomized LU
6. Balabanov and Grigori Randomized Krylov
7. Nakatsukasa and Tropp Randomized GMRES

## Version 0.2.6
We next move to Nystrom Approximators.
### Approximators
1. RPCholesky
2. Uniform Column Selection
3. 