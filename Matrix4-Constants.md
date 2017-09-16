![mat4_identity](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_constants.png?raw=true)

### Description
Matrix4 is the type defined for a 4x4 matrix used for transforming 3d coordinates.
As OpenGL uses column major as opposed to row major numbering, this library declares
the following constants to avoid confusion.

### Source

```
#define M_00 0
#define M_10 1
#define M_20 2
#define M_30 3
#define M_01 4
#define M_11 5
#define M_21 6
#define M_31 7
#define M_02 8
#define M_12 9
#define M_22 10
#define M_32 11
#define M_03 12
#define M_13 13
#define M_23 14
#define M_33 15
```