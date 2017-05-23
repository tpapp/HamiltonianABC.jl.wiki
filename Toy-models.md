These simple models could serve as test cases and help refine the interface.

## Univariate normal

`N` IID draws `y ∼ Normal(0,σ²)`. Then fit a `Normal(0, ν²)` on the `√y`s.

The goal is to infer `σ²` from `ν²`.

Suggested parametrization: `N=1000`, `ν²=1`.