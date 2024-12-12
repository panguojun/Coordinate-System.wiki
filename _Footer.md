# The Coordinate System

### Introduction
The Coordinate System, also known as Coord, is a mathematical object based on group theory that defines a coordinate system in three-dimensional space. It includes an origin, three directional axes, and three scaling components that correspond to translation, rotation, and scaling transformations. Coord provides methods to construct coordinate systems, transform vectors between different coordinate systems, and project vectors from a parent coordinate system to a local one. This wiki page aims to provide a comprehensive understanding of the Coord system and its applications in various scenarios.

### Definition of Coordinate System
A coordinate system is defined as a system that consists of a set of points, lines, or surfaces, in which each point has a unique location, or coordinate, that is assigned to it. Coordinate systems allow us to study geometry to determine the position of the point using algebraic approaches.

### Group Theory in Geometry
Group theory, particularly geometric group theory, is the study of finitely generated groups via the geometry of their associated Cayley graphs. This field has provided a variety of applications to geometry, topology, group theory, number theory, and graph theory. The essence of the geometry of such groups is captured in the key notion of quasi-isometry, a large-scale version of isometry whose invariants include growth types, curvature conditions, boundary constructions, and amenability.

### Vector Transformation Methods
Coord provides multiplication and division operations to transform vectors between different coordinate systems and project vectors from a parent coordinate system to a local one. For example:
- To transform a vector `V1` from a local coordinate system `C1` to a parent coordinate system `C0`, use: `V0 = V1 * C1`
- To project a vector `V0` from a parent coordinate system `C0` to a local coordinate system `C1`, use: `V1 = V0 / C1`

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

### Vector Projection in Geometry
Vector projection is a method used to determine the component of one vector in the direction of another. The projection of vector `u` onto vector `v` is given by:
\[ \text{proj}_{\bf v} {\bf u} = \left( \frac{{\bf u} \cdot {\bf v}}{\|{\bf v}\|^2}\right) {\bf v} \]
This red vector is called the (vector) **projection of $\\bf u$ on** $\\bf v$.

### Applications of Coord System
Coord can be applied in various scenarios, including:
- **Converting between world and local coordinate systems**: This involves transforming vectors from the world coordinate system to a local coordinate system and vice versa.
- **Using Coord in multi-node hierarchies**: In scenarios with multiple nodes, Coord can be used to manage transformations between different levels of the hierarchy.
- **Converting between parallel coordinate systems**: Coord allows for the conversion of vectors between parallel coordinate systems, facilitating operations across different coordinate spaces.

### Mathematical Operations in Geometry
Coord also provides additional operations, such as:
- **Scalar Multiplication**: Allows for the scaling of vectors within a coordinate system.
- **Quaternion Multiplication**: Enables complex rotations and transformations using quaternions.
- **Vector Addition and Subtraction**: Facilitates basic vector operations within the context of coordinate systems.
- **Coordinate Gradient**: Computes gradients within a coordinate system, useful for differential geometry applications.
- **Coordinate System Differentiation**: Enables the differentiation of coordinate systems, simplifying expressions in differential geometry.
- **Applications in Differential Geometry**: Coord can be used to analyze movements of vectors and perform exponential operations of coordinate systems.
- **Combination with Lie Groups and Lie Algebras**: Integrates with Lie groups and Lie algebras to provide a unified framework for mathematical operations.

### Lie Groups and Lie Algebras in Geometry
Lie group theory serves to give a mathematical treatment of continuous symmetries, i.e., families of symmetries continuously depending on several real parameters. The theory of Lie groups was founded in the second half of the 19th century by the Norwegian mathematician Sophus Lie, after whom it is named. It was then developed by many mathematicians over the last 150 years, and has numerous applications in mathematics and science, especially physics.

### Summary
The Coordinate System, or Coord, is a mathematical object that defines a coordinate system in three-dimensional space. It offers construction methods, multiplication and division operations, and various applications in different scenarios. By using Coord, mathematical problems can be expressed concisely and in a computer-friendly manner. This system simplifies complex calculations and provides a consistent methodology for handling various mathematical entities, making it a powerful tool for solving problems involving extensive linear operations.
