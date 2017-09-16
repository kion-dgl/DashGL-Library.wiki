![mat4 rotate x](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_rotate_x.png?raw=true)

### Description

### Arguments

### Source

```
void mat4_rotate_x(mat4 m, float x, mat4 dst) {

	m[M_00] = 1.0f;
	m[M_01] = 0.0f;
	m[M_02] = 0.0f;
	m[M_03] = 0.0f;
	m[M_10] = 0.0f;
	m[M_11] = cos(x);
	m[M_12] =-sin(x);
	m[M_13] = 0.0f;
	m[M_20] = 0.0f;
	m[M_21] = sin(x);
	m[M_22] = cos(x);
	m[M_23] = 0.0f;
	m[M_30] = 0.0f;
	m[M_31] = 0.0f;
	m[M_32] = 0.0f;
	m[M_33] = 1.0f;

}
```