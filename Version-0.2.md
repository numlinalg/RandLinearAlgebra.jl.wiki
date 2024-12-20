The following lays out the development plan for version 0.2. To help manage workload we will have the following point system where any individual will not be doing any more than 4 points of work in a week. First for revisions the points are as follows:



## Version 0.2.1
The first incrementation of version 0.2.1 will be made when we have built the basics of what is currently in version 0.1. Specifically, we will have built:

### Solvers
1. Row_Projection(Kaczmarz Solver)
   - Submitted for review Jan 4.
   - Revisions complete Jan 25.
2. Col_Projection (Coordinate Descent)
   - Submitted for review Jan 11.
   - Revisions complete Feb 8.

### Approximators
1. Random RangeFinder (Randomized QR)
   - Submitted for review Jan 11.
   - Revisions complete Feb 1.
2. Randomized SVD
   - Submitted for review Feb 15.
   - Revisions complete March 8.

### Compressors
1. Sparse Sign 
   - Submitted for review Jan 4.
   - Revisions complete Jan 25.
2. Gaussian
   - Submitted for review Jan 11.
   - Revisions Complete Feb 15.
3. SRHT
   - Submitted for review Jan 18.
   - Revisions Complete Feb 15.
4. FJLT
   - Submitted for review Jan 25.
   - Revisions Complete Feb 22.

### Loggers
1. Basic Logger
   - Submitted for review Jan 4.
   - Revisions Complete Feb 1.
2. MA Logger 
   - Submitted for review Feb 8. 
   - Revisions complete March 1.

### SubSolvers
1. LQ Solver
   - Submitted for review Jan 4.
   - Revisions Complete Jan 25.
2. QR Solver
   - Submitted fore review Jan 18.
   - Revisions Complete Feb 15.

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