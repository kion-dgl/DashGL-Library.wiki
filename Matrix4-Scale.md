![mat4 scale](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_scale.png?raw=true)

### Description

Scales a mat4 by a vec3.

### Arguments

* mat4 m - matrix to be scaled
* vec3 s - x,y,z vec3 to scale
* mat4 dst - result

### Source

```
void mat4_scale(mat4 m, vec3 s, mat4 dst) {

	mat4 tmp;

	tmp[M_00] = s[0];
	tmp[M_01] = 0.0f;
	tmp[M_02] = 0.0f;
	tmp[M_03] = 0.0f;

	tmp[M_10] = 0.0f;
	tmp[M_11] = s[1];
	tmp[M_12] = 0.0f;
	tmp[M_13] = 0.0f;

	tmp[M_20] = 0.0f;
	tmp[M_21] = 0.0f;
	tmp[M_22] = s[2];
	tmp[M_23] = 0.0f;

	tmp[M_30] = 0.0f;
	tmp[M_31] = 0.0f;
	tmp[M_32] = 0.0f;
	tmp[M_33] = 1.0f;

	mat4_multiply(m, tmp, dst);
}
```
