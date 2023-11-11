## The Coordinate System

### Introduction
The Coordinate System, also known as Coord, is a mathematical object based on group theory that defines a coordinate system in three-dimensional space. It includes an origin, three directional axes, and three scaling components that correspond to translation, rotation, and scaling transformations. Coord provides methods to construct coordinate systems, transform vectors between different coordinate systems, and project vectors from a parent coordinate system to a local one. This wiki page aims to provide a comprehensive understanding of the Coord system and its applications in various scenarios.

### Structure of the Coordinate System
In C++, a coordinate system in three-dimensional space is defined by the following structure:
```cpp
struct coord {
    vec3 ux, uy, uz;   // Three basis vectors
    vec3 s;            // Scaling
    vec3 o;            // Origin
};
```
The `coord` structure consists of three basis vectors (`ux`, `uy`, and `uz`), three scaling components (`s`), and an origin (`o`).

### Constructing a Coordinate System
A coordinate system can be constructed using three axes or Euler angles. The following constructors are available:
- `coord C1(vec3 ux, vec3 uy, vec3 uz);`
- `coord C2(float angle, vec3 axis);`
- `coord C3(float pitch, float yaw, float roll);`
- `coord C4(vec3 o, vec3 s, quat q);`

### Multiplication and Division Operations
Coord provides multiplication and division operations to transform vectors between different coordinate systems and project vectors from a parent coordinate system to a local one. For example:
- To transform a vector `V1` from a local coordinate system `C1` to a parent coordinate system `C0`, use: `V0 = V1 * C1`
- To project a vector `V0` from a parent coordinate system `C0` to a local coordinate system `C1`, use: `V1 = V0 / C1`

### Common Scenarios
Coord can be applied in various scenarios, including:
- Converting between world and local coordinate systems
- Using Coord in multi-node hierarchies
- Converting between parallel coordinate systems

### Additional Operations
Coord also provides additional operations, such as scalar multiplication, quaternion multiplication, vector addition, coordinate gradient, coordinate system differentiation, applications in differential geometry, and combination with Lie groups and Lie algebras. For detailed information on these operations, refer to the original document.

### Summary
The Coordinate System, or Coord, is a mathematical object that defines a coordinate system in three-dimensional space. It offers construction methods, multiplication and division operations, and various applications in different scenarios. By using Coord, mathematical problems can be expressed concisely and in a computer-friendly manner.