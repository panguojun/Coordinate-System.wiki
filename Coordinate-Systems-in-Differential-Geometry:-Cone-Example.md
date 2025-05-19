This article demonstrates how coordinate systems are used in differential geometry calculations, specifically for computing connections (Christoffel symbols) on a cone surface.

## Introduction

The example code shows how to:
1. Define local coordinate frames on a cone
2. Calculate metric tensors
3. Compute Christoffel symbols
4. Verify curvature properties

## Cone Geometry Setup

Key parameters:
```cpp
const real r = 1.0;             // Base radius
const real theta_deg = 60.0;    // Half-angle (degrees)
const real theta = theta_deg * PI / 180.0;
```

## Coordinate Frame Definitions

### Natural Cone Coordinates
```cpp
crd3 calc_c(real phi_deg, real r = 1.0) {
    real phi = phi_deg * PI / 180.0;
    vec3 e_r = { cos(phi), sin(phi), cot(theta) };      // ∂/∂r
    vec3 e_phi = { -r*sin(phi), r*cos(phi), 0 };        // ∂/∂φ 
    return crd3(e_r, e_phi, cross(e_r, e_phi));
}
```

### Cylindrical Comparison Coordinates
```cpp
crd3 calc_C(real phi_deg, real r = 1.0) {
    real phi = phi_deg * PI / 180.0;
    real R = r / sin(theta);
    vec3 e_r = { R*cos(phi), R*sin(phi), 0 };          // ∂/∂r
    vec3 e_phi = { -R*sin(phi), R*cos(phi), 0 };       // ∂/∂φ 
    vec3 e_z = { 0, 0, R };                            // ∂/∂z
    return crd3(e_r, e_phi, e_z);
}
```

## Metric Tensor Calculation

The metric tensor components are:
```
g_rr = csc²θ
g_φφ = r²
g_rφ = 0
```

With inverse metric:
```
g^rr = sin²θ
g^φφ = 1/r²
g^rφ = 0
```

## Christoffel Symbols Calculation

The non-zero Christoffel symbols for the cone:
```
Γ^r_φφ = -r sin²θ
Γ^φ_rφ = Γ^φ_φr = 1/r
```

## Curvature Verification

The curvature tensor component:
```
R^r_{φrφ} = -sin²θ ≠ 0
```
This confirms the cone has intrinsic curvature (not developable without distortion).

## Implementation Notes

1. The code compares two coordinate systems:
   - Natural cone coordinates (`calc_c`)
   - Cylindrical coordinates (`calc_C`)

2. Key operations:
   - Frame field calculations
   - Metric tensor computation
   - Finite difference approximations for derivatives
   - Christoffel symbol calculations

3. The example demonstrates how coordinate systems encode geometric information through their transformation properties and derivatives.

## Practical Applications

This methodology is fundamental for:
- Surface modeling in CAD systems
- General relativity computations
- Material stress analysis on curved surfaces
- Computer graphics rendering of curved objects