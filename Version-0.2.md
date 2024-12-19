For version 0.2 we aim to accomplish the following development plan:

## Version 0.2.1
The first incrementation of version 0.2.1 will be made when we have built the basics of what is currently in version 0.1. Specifically, we will have built:

### Solvers
1. Row_Projection(Kaczmarz Solver)
   - Submitted for review Jan 4.
   - Revisions complete Jan 25.
2. Col_Projection (Coordinate Descent)
   - Submitted for review Jan 11.
   - Revisions complete Feb 1.

### Approximators
1. Random RangeFinder (Randomized QR)
   - Submitted for review Jan 11.
   - Revisions complete Feb 1.

### Compressors
1. Sparse Sign 
   - Submitted for review Jan 4.
   - Revisions complete Jan 25.
2. Gaussian
   - Submitted for review Jan 11.
   - Revisions Complete Feb 8.
3. SRHT
   - Submitted for review Jan 18.
   - Revisions Complete Feb 15.
4. FJLT
   - Submitted for review Jan 25.
   - Revisions Complete Feb 22.

### Loggers
1. Basic Logger
   - Submitted for review Jan 4.
   - Revisions Complete Jan 25.
2. MA Logger 
   - Submitted for review Feb 1. 
   - Revisions complete Feb 22.

### SubSolvers
1. LQ Solver
   - Submitted for review Jan 4.
   - Revisions Complete Jan 25.
2. QR Solver
   - Submitted fore review Jan 11.
   - Revisions Complete Feb 1.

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
Here we focus on SubSolverrs