# Computable Coordinate Systems
## 1. Introduction
Coordinate systems are fundamental in mathematics, physics, and computer graphics. However, traditional methods using matrix and tensor operations for coordinate system transformations have drawbacks. Matrices, although commonly used, aren't designed specifically for coordinate system changes. They can lead to redundant calculations and are not very convenient. Tensors, on the other hand, are highly abstract and difficult to understand and use in numerical computations. This project aims to simplify these operations by introducing a specialized object called "coord".

## 2. Concept
The idea behind coordinate systems and operable coordinates comes from how we use a ruler. A ruler has two main functions:
 - **Defining and Mapping**: We can define a length on a ruler, like 1 cm, and then apply this length to a physical object during the design - to - creation process.
 - **Measuring**: We use a ruler to measure the length of a physical object. This concept can be extended to measure all kinds of physical quantities.
In a one - dimensional scenario, if a ruler uses a certain unit (e.g., centimeters) and we measure a value \(v\), to convert it to a universal standard unit, we use multiplication. For example, \(v_0 = v\times cm\), where \(v\) is the value read from the ruler and \(v_0\) is the length in the universal unit. Conversely, when measuring a physical entity's length with a ruler, it's a division operation. For example, \(v = v_0/cm\). When we expand this to two or three dimensions, this multi - dimensional "ruler" is what we call a coordinate system.

## 3. Design
### 3.1 Coordinate System Structure
In three - dimensional space, the "coord" structure is defined in C++. It consists of several key parts:
 - **Origin (`o`)**: It represents the starting point of the coordinate system. All positions in this coordinate system are measured relative to this origin.
 - **Unit Basis Vectors (`ux`, `uy`, `uz`)**: These vectors define the directions of the coordinate axes. They are unit vectors, which means their length is 1. Each vector points along a different axis and is used to determine the direction of a particular dimension in the coordinate system.
 - **Scaling Component (`s`)**: This component allows us to scale the coordinate system. It can stretch or shrink the distances measured along each axis. For example, if \(s.x = 2\), the distances along the \(x\) - axis (represented by `ux`) will be twice as long as the default.
There are different ways to create a "coord" object:
 - **By Specifying Axes**: We can create a "coord" object by directly giving the unit basis vectors. For example, `coord(vec3 ux, vec3 uy, vec3 uz)` creates a coordinate system with the specified \(x\), \(y\), and \(z\) axes. If we only provide two vectors, like `coord(vec3 ux, vec3 uy)`, it can be used in cases where the third axis can be inferred or set to a default value.
 - **By Euler Angles**: Using Euler angles (`float pitch, float yaw, float roll`), we can define a coordinate system's orientation. Euler angles are a set of angles that describe the rotation of an object (or in this case, the coordinate system) around three different axes. Pitch is the rotation around the \(y\) - axis, yaw is the rotation around the \(z\) - axis, and roll is the rotation around the \(x\) - axis. After creating the object this way, we can directly set the origin and scaling values as needed.

### 3.2 Operations
 - **Multiplication**: This operation has two main uses. First, it can transform a vector from a local coordinate system to a parent coordinate system. Second, it can be used to merge multiple coordinate systems. For instance, if we have a vector \(V_1\) defined in coordinate system \(C_1\) and we want to express it in the world coordinate system \(C_0\), we use \(V_0 = V_1\times C_1\). It's important to note that the multiplication of vectors and coordinate systems is non - commutative, which means \(V\times C\neq C\times V\). When multiplying two vectors in the context of coordinate systems, we define it as \(V_1\times V_2 = ONE\times C_1\times ONE\times C_2 = ONE\times C_1\times C_2\), where \(ONE\) is a special unity vector. The unity vector has the property that \(V\times ONE = V\) and \(C\times ONE = C\), similar to how multiplying a number by 1 doesn't change the number.
 - **Division**: Division is used to project a vector from a parent coordinate system to a local coordinate system. For example, if \(V_0\) is a vector in the world coordinate system \(C_0\) and we want to find its representation in the local coordinate system \(C_1\), we calculate \(V_1 = V_0/C_1\). In the coordinate system, due to the non - commutativity of multiplication, there are two types of division. Right division (`/`) is the normal division operation we use in this context. Left division (`\`) is defined as \(C_1\backslash C_2 = 1/C_1\times C_2\). We introduce the left - division symbol for theoretical and calculation flexibility, but it's recommended to use the right - hand - side form (\(1/C_1\times C_2\)) in actual calculations to avoid confusion.
 - **Addition and Subtraction**: When we want to find the difference between two vectors \(\Delta V=V_1 - V_2\), if \(V_1 = V\times C_1\) and \(V_2 = V\times C_2\), then \(\Delta V = V\times(C_1 - C_2)\). Similarly, for addition, \(V_1+V_2 = V\times(C_1 + C_2)\). There is a principle for operations involving different types of objects: the operation structure follows the object on the left - hand side of the operator. For example, if \(V\) is a vector and \(C\) is a coordinate system, and \(V = V_c\times C\), the operation rules are determined by the vector - like behavior on the left.

### 3.3 Application Scenarios
 - **Coordinate System Conversion**: This is a common use case. For example, when working in a 3D graphics scene, we often need to convert vectors between the world coordinate system and local coordinate systems of objects. To convert a vector \(V_w\) in world space to a local coordinate system \(C\), we use \(V_L = V_w/C\). To go the other way, from the local to the world coordinate system, we use \(V_W = V_L\times C\).
 - **Multiple Node Hierarchy**: In a hierarchical structure, like a scene graph in computer graphics where each node has its own coordinate system, vectors need to be transformed between different levels. If \(V_5\) is defined in the coordinate system of node 5 and we want to get the vector in the parent node at the level of node 2, we calculate \(V_2 = V_5\times C_5\times C_4\times C_3\), where \(C_3\), \(C_4\), and \(C_5\) are the coordinate systems of the intermediate nodes. To get back from \(V_2\) to \(V_5\), we use \(V_5 = V_2/C_3/C_4/C_5\).

## 4. Advanced Application Scenarios
### 4.1 Coordinate System Differentiation
A differential coordinate system can be created. In this system, vectors are defined in a way that their components correspond to derivatives. This makes it easier to understand and perform differentiation operations in space. For example, in calculus, we have operations like the gradient, divergence, and curl. In the context of our coordinate system:
 - **Gradient**: The gradient of a function \(f\) can be defined in terms of coordinate systems. It measures how a function changes in different directions. The formula \(\nabla f = U\times df\times C_u/(I_c\times dxyz)\) shows how the principal direction of change (\(U\)), the amount of change (\(df\)), and the local coordinate system (\(C_u\)) are related. Here, \(I_c\) is the default world coordinate system, and \(dxyz\) represents a vector element in the world coordinate system. The product \(I_c\times dxyz\) forms a differential coordinate system. To simplify numerical calculations, we set a very small scaling factor `eps` for the global coordinate system. This allows us to approximate the operations as linear and ignore higher - order terms.
 - **Divergence and Curl**: Similar to the gradient, divergence (\(\nabla\cdot F = dF/(I_c\times dxyz)\cdot I_c\)) and curl (\(\nabla\times F = dF/(I_c\times dxyz)\times I_c\)) operations can also be defined using coordinate systems. The dot product (\(\cdot\)) and cross - product (\(\times\)) operations are appropriately defined between vectors and coordinate systems for these calculations.

### 4.2 Applications in Differential Geometry
 - **Vector Movement**: In a flat space, a vector can move freely without changing. But in a curved space, when observed from different points with different coordinate systems, the vector appears to change. If we have two adjacent points with vectors \(V_1\) and \(V_2\) corresponding to coordinate systems \(C_1\) and \(C_2\) respectively, then \(V_2 = V_1\times C_1/C_2\). This shows how the change in the coordinate system between two points affects the vector's representation.
 - **Exponential Operation of Coordinate Systems**: When a coordinate system is moved along the arc of a differential space, rotation is usually involved. We can use the exponential notation to calculate the derivative of rotation with respect to translation. A coordinate system can be represented as \(C = e^{\Lambda}(n)\), where \(n = axis\times angle\) (the rotation axis multiplied by the angle of rotation). Using the Taylor series expansion, we can approximate \(e^{\Lambda}(n)\approx1+(n)-...=\cos(angle)+\sin(angle)\times axis\). This approximation helps in calculating the derivative of rotation when a coordinate system is translated.

## 5. Curvature Calculation
The coordinate system object can convert vectors between the natural and curved coordinate systems. In a surface space, when we translate a vector along two perpendicular directions (\(u\) and \(v\)), the final result may be different depending on the path we take. The curvature can be calculated by comparing these differences. In the \(u - v\) coordinate system, the Riemann curvature tensor's coordinate - equivalent representation is \(G_{uv}=G_u\times G_v - G_v\times G_u - G_{[u, v]}\), where \(G_u\) and \(G_v\) are the gradients of rotational changes along the \(u\) and \(v\) vectors. \(G_{[u, v]}\) is related to the connection vector \([u, v]\) (a Lie bracket operation). By calculating these values using the rules of vector and coordinate system multiplication, we can determine the curvature of the space.

## 6. Combination with Lie Groups, Lie Algebras
 - **Lie Groups**: A Lie group is a mathematical object that has both continuous and group - like properties. The rotation matrix, which describes the rotation of an object in 3D space, belongs to a Lie group. Our coordinate system \(C\) can also be considered an element of a Lie group. In a Lie group, we can use a multiplication operation to represent transformations between different elements. In the context of our coordinate systems, this multiplication operation is similar to the matrix multiplication we defined earlier, and the identity element \(I\) represents the identity transformation (i.e., no change). So, we can represent our coordinate system as \(C\in\{1,(*)\}\), where \((*)\) is the multiplication operation for coordinate systems.
 - **Lie Algebras**: Lie algebras are related to Lie groups and help us describe operations in a more abstract and concise way. We can use the concept of Lie algebras to define the cross - product operation for coordinate systems. The cross - product of two vectors \(v_1\) and \(v_2\) can be written in terms of coordinate systems as \(v_1\times v_2 = ONE\times(C_1\times C_2)\). To further describe the cross - product operation between coordinate systems, we define it using Lie algebra brackets: \([C_1, C_2]=C_1\times C_2 - C_2\times C_1\). This expression gives us a clear way to calculate and understand the relationship between different coordinate systems when performing cross - product - like operations.

## 7. Code Implementation
Here is a partial C++ code implementation for basic operations on vectors and coordinate systems. We overload operators such as `*`, `/`, `+`, and `-` for `vec3` and `coord3` types:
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