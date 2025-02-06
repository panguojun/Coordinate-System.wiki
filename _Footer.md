# Computable Coordinate Systems
## 1. Introduction
Coordinate systems are fundamental in multiple disciplines such as mathematics, physics, and computer graphics. However, traditional matrix and tensor operations for coordinate system transformations have limitations. Matrices, not tailored for this purpose, bring redundancy and inconvenience in calculations. Tensors, being highly abstract, are difficult to master and apply numerically. This project simplifies these operations by introducing the "coord" object.

## 2. Concept
The concept of coordinate systems and operable coordinates is inspired by the use of a ruler. A ruler has two main functions:
 - **Defining and Mapping**: We define a length on a ruler, like 1 cm, and map it to a physical object during the design - to - creation process.
 - **Measuring**: We use a ruler to measure the length of a physical object, and this concept extends to measuring various physical quantities.

In a one - dimensional case, conversion between ruler - measured values and a universal unit involves multiplication or division. For converting a measured value \(v\) on a ruler with a certain unit (e.g., centimeters) to a universal unit:
\[v_0 = v\times cm\]
where \(v\) is the ruler reading and \(v_0\) is the length in the universal unit. When measuring a physical entity's length:
\[v = v_0/cm\]
In multi - dimensional spaces, the multi - dimensional "ruler" is equivalent to a coordinate system.

## 3. Design
### 3.1 Coordinate System Structure
In three - dimensional space, the "coord" structure in C++ consists of:
 - **Origin (`o`)**: The starting point of the coordinate system, with all positions measured relative to it.
 - **Unit Basis Vectors (`ux`, `uy`, `uz`)**: These unit - length vectors define the directions of the coordinate axes.
 - **Scaling Component (`s`)**: It scales the distances measured along each axis. For example, if \(s.x = 2\), distances along the \(x\) - axis (represented by `ux`) are twice as long as the default.

There are different construction methods for a "coord" object:
 - **By Specifying Axes**:
    - `coord(vec3 ux, vec3 uy, vec3 uz)`: Creates a coordinate system with specified \(x\), \(y\), and \(z\) axes.
    - `coord(vec3 ux, vec3 uy)`: Can be used when the third axis can be inferred or set to a default value.
 - **By Euler Angles**: `coord(float pitch, float yaw, float roll)` defines the coordinate system's orientation using Euler angles. Pitch, yaw, and roll are rotations around the \(y\) - axis, \(z\) - axis, and \(x\) - axis respectively. After creation, the origin and scaling can be set as needed.

### 3.2 Operations
 - **Multiplication**:
    - It transforms a vector from a local to a parent coordinate system and merges coordinate systems. For example, if \(V_1\) is in \(C_1\) and \(V_0\) is in \(C_0\):
    \[V_0 = V_1\times C_1\]
    - Multiplication of vectors and coordinate systems is non - commutative:
    \[V\times C\neq C\times V\]
    - The multiplication of two vectors in the context of coordinate systems is defined as:
    \[V_1\times V_2 = ONE\times C_1\times ONE\times C_2 = ONE\times C_1\times C_2\]
    where \(ONE\) is the unity vector with \(V\times ONE = V\) and \(C\times ONE = C\).
 - **Division**:
    - It projects a vector from a parent to a local coordinate system. For example, if \(V_0\) is in \(C_0\) and \(V_1\) is in \(C_1\):
    \[V_1 = V_0/C_1\]
    - Due to non - commutativity of multiplication, there are two types of division. Right division (`/`) is the normal operation, and left division (`\`) is defined as:
    \[C_1\backslash C_2 = 1/C_1\times C_2\]
    It's recommended to use the right - hand - side form (\(1/C_1\times C_2\)) to avoid confusion.
 - **Addition and Subtraction**:
    - For vectors \(\Delta V = V_1 - V_2\), if \(V_1 = V\times C_1\) and \(V_2 = V\times C_2\):
    \[\Delta V = V\times(C_1 - C_2)\]
    - Similarly for addition:
    \[V_1 + V_2 = V\times(C_1 + C_2)\]
    - The operation structure follows the object on the left - hand side of the operator for different - type objects.

### 3.3 Application Scenarios
 - **Coordinate System Conversion**:
    - To convert a vector \(V_w\) from world space to a local coordinate system \(C\):
    \[V_L = V_w/C\]
    - To convert from local to world coordinate system:
    \[V_W = V_L\times C\]
 - **Multiple Node Hierarchy**: In a hierarchical structure (e.g., a scene graph), if \(V_5\) is in the coordinate system of node 5 and we want the vector in the parent node at the level of node 2:
    \[V_2 = V_5\times C_5\times C_4\times C_3\]
    To get back from \(V_2\) to \(V_5\):
    \[V_5 = V_2/C_3/C_4/C_5\]

## 4. Advanced Application Scenarios
### 4.1 Coordinate System Differentiation
A differential coordinate system simplifies understanding and performing differentiation operations in space.
 - **Gradient**:
    \[\nabla f = U\times df\times C_u/(I_c\times dxyz)\]
    where \(U\) is the principal direction of change, \(df\) is the amount of change, \(C_u\) is the local coordinate system, \(dxyz\) is a vector element in the world coordinate system, and \(I_c\) is the default world coordinate system. \(I_c\times dxyz\) forms a differential coordinate system. A small scaling factor `eps` is set for the global coordinate system to simplify numerical calculations by approximating as linear and ignoring higher - order terms.
 - **Divergence**:
    \[\nabla\cdot F = dF/(I_c\times dxyz)\cdot I_c\]
 - **Curl**:
    \[\nabla\times F = dF/(I_c\times dxyz)\times I_c\]
    The dot product (\(\cdot\)) and cross - product (\(\times\)) operations are defined between vectors and coordinate systems for these calculations.

### 4.2 Applications in Differential Geometry
 - **Vector Movement**: In a curved space, if \(V_1\) and \(V_2\) are vectors at two adjacent points with coordinate systems \(C_1\) and \(C_2\) respectively:
    \[V_2 = V_1\times C_1/C_2\]
 - **Exponential Operation of Coordinate Systems**: When a coordinate system moves along a differential - space arc, rotation is involved. A coordinate system can be represented as:
    \[C = e^{\Lambda}(n)\]
    where \(n = axis\times angle\). Using Taylor series expansion:
    \[e^{\Lambda}(n)\approx1+(n)-...=\cos(angle)+\sin(angle)\times axis\]
    This approximation helps calculate the derivative of rotation during translation.

## 5. Curvature Calculation
The coordinate system object converts vectors between natural and curved coordinate systems. In a surface space, when translating a vector along two perpendicular directions (\(u\) and \(v\)), the curvature can be calculated. In the \(u - v\) coordinate system, the Riemann curvature tensor's coordinate - equivalent representation is:
\[G_{uv}=G_u\times G_v - G_v\times G_u - G_{[u, v]}\]
where \(G_u = C_u/C_0 - 1\), \(G_v = C_v/C_0 - 1\), and \(G_{[u, v]} = G_u\times W_u+G_v\times W_v\) (\(W = [u, v]\) is the connection vector).

## 6. Combination with Lie Groups, Lie Algebras
 - **Lie Groups**: A Lie group has continuous and group - like properties. The rotation matrix and our coordinate system \(C\) can be considered elements of a Lie group. In a Lie group, multiplication represents transformations between elements. For our coordinate systems, the multiplication operation is similar to matrix multiplication, and the identity element \(I\) represents the identity transformation. So, \(C\in\{1,(*)\}\), where \((*)\) is the multiplication operation for coordinate systems.
 - **Lie Algebras**: Lie algebras help define operations more abstractly. The cross - product of two vectors \(v_1\) and \(v_2\) in terms of coordinate systems is:
    \[v_1\times v_2 = ONE\times(C_1\times C_2)\]
    The cross - product operation between coordinate systems is defined using Lie algebra brackets:
    \[[C_1, C_2]=C_1\times C_2 - C_2\times C_1\]

## 7. Code Implementation
Here is a partial C++ code implementation for basic operations on vectors and coordinate systems:
```cpp
// Multiplication of a vector and a coordinate system
vec3 operator * (const vec3& p, const coord3& c) 
{ 
    return c.ux * (c.s.x * p.x) + c.uy * (c.s.y * p.y) + c.uz * (c.s.z * p.z) + c.o; 
} 

// Multiplication of two coordinate systems
coord3 operator * (const coord3& c1, const coord3& c2) 
{ 
    coord3 rc; 
    rc.ux = c1.ux.x * c2.ux + c1.ux.y * c2.uy + c1.ux.z * c2.uz; 
    rc.uy = c1.uy.x * c2.ux + c1.uy.y * c2.uy + c1.uy.z * c2.uz; 
    rc.uz = c1.uz.x * c2.ux + c1.uz.y * c2.uy + c1.uz.z * c2.uz; 
    rc.s = s * c.s; 
    rc.o = c1.o.x * c2.s.x * c2.ux + c1.o.y * c2.s.y * c2.uy + c1.o.z * c2.s.z * c2.uz + c2.o; 
    return rc; 
} 

// Division of a vector by a coordinate system
vec3 operator / (const vec3& p, const coord3& c) 
{
    vec3 v = p - c.o; 
    return vec3( v.dot(c.ux) / c.s.x, v.dot(c.uy) / c.s.y, v.dot(c.uz) / c.s.z ); 
} 

// Division of two coordinate systems
coord3 operator / (const coord3& c1, const coord3& c2) 
{
    coord3 rc; 
    rc.ux = vec3(c1.ux.dot(c2.ux), c1.ux.dot(c2.uy), c1.ux.dot(c2.uz)); 
    rc.uy = vec3(c1.uy.dot(c2.ux), c1.uy.dot(c2.uy), c1.uy.dot(c2.uz)); 
    rc.uz = vec3(c1.uz.dot(c2.ux), c1.uz.dot(c2.uy), c1.uz.dot(c2.uz)); 
    rc.s = c1.s / c2.s; 
    rc.o = c1.o - c2.o; 
    rc.o = vec3(rc.o.dot(c2.ux) / c2.s.x, rc.o.dot(c2.uy) / c2.s.y, rc.o.dot(c2.uz) / c2.s.z); 
    return rc; 
} 

// Addition of two coordinate systems
coord3 operator + (const coord3& c1, const coord3& c2) 
{ 
    coord3 rc; 
    rc.ux = c1.VX() + c2.VX(); 
    rc.uy = c1.VY() + c2.VY(); 
    rc.uz = c1.VZ() + c2.VZ();
    rc.norm(); 
    rc.o = o + c2.o; 
    return rc; 
} 

// Subtraction of two coordinate systems
coord3 operator - (const coord3& c1, const coord3& c2) 
{ 
    coord3 rc; 
    rc.ux = c1.VX() - c2.VX(); 
    rc.uy = c1.VY() - c2.VY(); 
    rc.uz = c1.VZ() - c2.VZ(); 
    rc.norm(); 
    rc.o = o - c2.o; 
    return rc; 
}
```

## 8. Summary
This project focuses on simplifying coordinate system operations. By introducing the "coord" object, it overcomes the limitations of traditional matrix and tensor operations. The design of the "coord" structure and its associated operations provides an efficient way to handle coordinate system transformations. The advanced application scenarios, such as coordinate system differentiation and applications in differential geometry, further expand its utility. The combination with Lie groups and Lie algebras offers a more comprehensive and unified approach to mathematical operations in the context of coordinate systems. The provided C++ code implementation serves as a practical starting point for implementing these concepts in real - world applications, making it easier to manage vectors, matrices, and tensors in scenarios involving numerous linear operations. 