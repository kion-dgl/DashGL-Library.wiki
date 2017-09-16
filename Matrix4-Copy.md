![mat4 copy](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_copy.png?raw=true)

### Description
Directly copies the contents of one mat4 into another

### Arguments
* mat4 src - the source mat4 to be copied from
* mat4 dst - the provided mat4 to be copied into

### Source

```
void mat4_copy(mat4 src, mat4 dst) {
	
	m[M_00] = a[M_00];
	m[M_01] = a[M_01];
	m[M_02] = a[M_02];
	m[M_03] = a[M_03];
	m[M_10] = a[M_10];
	m[M_11] = a[M_11];
	m[M_12] = a[M_12];
	m[M_13] = a[M_13];
	m[M_20] = a[M_20];
	m[M_21] = a[M_21];
	m[M_22] = a[M_22];
	m[M_23] = a[M_23];
	m[M_30] = a[M_30];
	m[M_31] = a[M_31];
	m[M_32] = a[M_32];
	m[M_33] = a[M_33];

}
```
