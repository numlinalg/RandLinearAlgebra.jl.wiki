Version 0.2 established the main structure of stochastic linear algebra methods. Version 0.3 focuses on enhancing the library's stability and performance.

:exclamation: Breaking Change: This version introduces a new API paradigm for configuration. We have transitioned from direct field access to explicit `getter` and `setter` methods. This allows users to manipulate configurations more safely, straightforwardly, and robustly.

## Usage case
If you previously modified any ingredient settings by accessing fields directly, you must update your code to use the `getter` and `setter` methods.

<span style="color: red">Version 0.2 (Not recommended):</span>**Version 0.2 (Not recommended):**
```julia
s = SparseSign()
# Direct access
val = s.nnz      
s.nnz = 5
```
**Version 0.3 (Recommended):**
```julia
s = SparseSign()
# Use getters to read values
val = get_nnz(s) 
# Use setters to modify values (now includes safety checks)
set_nnz!(s, 5)
```

## Motivation

In version 0.2, if users want to set any configurations of the ingredients after building, they need to directly get access to the corresponding fields of the mutable structures. That operation is unstable in the sense that any breaking changes can bring some errors to the correct running codes they have before. For example, imagine in Version 0.4, we decide to store sparsity density instead of the number of nonzeros in the sparse sign compressor method for algorithmic reasons. Our new `SparseSign` struct is written as
```julia
mutable struct SparseSign <: Compressor
    cardinality::Cardinality
    compression_dim::Int64
    density::Float64  # Density of number of non-zeros.
    type::Type{<:Number}
end
```
rather than 
```julia
mutable struct SparseSign <: Compressor
    cardinality::Cardinality
    compression_dim::Int64
    nnz::Int64        # Number of non-zeros.
    type::Type{<:Number}
end
```
Then, the following user codes will brought error:
```julia
# User code:
s = SparseSign()
x = s.nnz  # ERROR: Field `nnz` no longer exists!
s.nnz = 5  # ERROR: Field `nnz` no longer exists!
```

Therefore, following the [style guide](https://docs.julialang.org/en/v1/manual/style-guide/#Prefer-exported-methods-over-direct-field-access) of Julia, we introduce `getter`s and `setter`s to maintain the interface robust for the users. Now, the same internal field changes implementations for the users are the same, but need one more modification:
```julia
get_nnz(s::SparseSign) = round(Int, s.density * s.compression_dim)

function set_nnz!(s::SparseSign, k::Int)
    s.density = k / s.compression_dim
    return s
end
```
And the users should use the following codes to modify the configurations:
```julia
s = SparseSign()
x = get_nnz(s)
set_nnz!(s, 5)
```
where the users' code will not return errors after the developers changing the code.


## Implementation
We need to broadcast `getter`s and `setter`s as the helper functions for every ingredient. Use `SparseSign` as an example.
```julia
# Getters
get_compression_dim(s::SparseSign) = s.compression_dim
get_nnz(s::SparseSign) = s.nnz
get_cardinality(s::SparseSign) = s.cardinality
get_type(s::SparseSign) = s.type

# Setters 
"""
    set_compression_dim!(s::SparseSign, new_dim::Int64)

Updates the compression dimension. 
Throws an ArgumentError if `new_dim` is invalid or smaller than the current `nnz`.
"""
function set_compression_dim!(s::SparseSign, new_dim::Int64)
    if new_dim <= 0
        throw(ArgumentError("New `compression_dim` must be positive."))
    end
    
    if s.nnz > new_dim
        throw(ArgumentError("New `compression_dim`, $new_dim, must be greater than or equal to current `nnz`, $(s.nnz)."))
    end
    
    s.compression_dim = new_dim
    return s
end

"""
    set_nnz!(s::SparseSign, new_nnz::Int64)

Updates the number of non-zeros.
Throws an ArgumentError if `new_nnz` is invalid or larger than the current `compression_dim`.
"""
function set_nnz!(s::SparseSign, new_nnz::Int64)
    if new_nnz <= 0
        throw(ArgumentError("New `nnz` must be positive."))
    end
    
    if new_nnz > s.compression_dim
        throw(ArgumentError("New `nnz`, $new_nnz, must be less than or equal to current `compression_dim`, $(s.compression_dim)."))
    end
    
    s.nnz = new_nnz
    return s
end

"""
    set_cardinality!(s::SparseSign, new_cardinality::Cardinality)

Updates the cardinality.
"""
function set_cardinality!(s::SparseSign, new_cardinality::Cardinality)
    s.cardinality = new_cardinality
    return s
end

"""
    set_type!(s::SparseSign, new_type::Type{<:Number})

Updates the element type.
"""
function set_type!(s::SparseSign, new_type::Type{<:Number})
    s.type = new_type
    return s
end
```









