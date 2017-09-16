Application Interface Definitions for 4x4 matrices

* Constants
* mat4_copy
* mat4_identity
* mat4_multiply

![mat4 copy](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_copy.png?raw=true)

```
void mat4_copy(mat4 a, mat4 m) {
	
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

![mat4 multiply](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_multiply.png?raw=true)

```
void mat4_multiply(mat4 a, mat4 b, mat4 m) {
	
    mat4 tmp;

    tmp[M_00] = a[M_00]*b[M_00]+a[M_01]*b[M_10]+a[M_02]*b[M_20]+a[M_03]*b[M_30];
    tmp[M_01] = a[M_00]*b[M_01]+a[M_01]*b[M_11]+a[M_02]*b[M_21]+a[M_03]*b[M_31];
    tmp[M_02] = a[M_00]*b[M_02]+a[M_01]*b[M_12]+a[M_02]*b[M_22]+a[M_03]*b[M_32];
    tmp[M_03] = a[M_00]*b[M_03]+a[M_01]*b[M_13]+a[M_02]*b[M_23]+a[M_03]*b[M_33];

    tmp[M_10] = a[M_10]*b[M_00]+a[M_11]*b[M_10]+a[M_12]*b[M_20]+a[M_13]*b[M_30];
    tmp[M_11] = a[M_10]*b[M_01]+a[M_11]*b[M_11]+a[M_12]*b[M_21]+a[M_13]*b[M_31];
    tmp[M_12] = a[M_10]*b[M_02]+a[M_11]*b[M_12]+a[M_12]*b[M_22]+a[M_13]*b[M_32];
    tmp[M_13] = a[M_10]*b[M_03]+a[M_11]*b[M_13]+a[M_12]*b[M_23]+a[M_13]*b[M_33];

    tmp[M_20] = a[M_20]*b[M_00]+a[M_21]*b[M_10]+a[M_22]*b[M_20]+a[M_23]*b[M_30];
    tmp[M_21] = a[M_20]*b[M_01]+a[M_21]*b[M_11]+a[M_22]*b[M_21]+a[M_23]*b[M_31];
    tmp[M_22] = a[M_20]*b[M_02]+a[M_21]*b[M_12]+a[M_22]*b[M_22]+a[M_23]*b[M_32];
    tmp[M_23] = a[M_20]*b[M_03]+a[M_21]*b[M_13]+a[M_22]*b[M_23]+a[M_23]*b[M_33];

    tmp[M_30] = a[M_30]*b[M_00]+a[M_31]*b[M_10]+a[M_32]*b[M_20]+a[M_33]*b[M_30];
    tmp[M_31] = a[M_30]*b[M_01]+a[M_31]*b[M_11]+a[M_32]*b[M_21]+a[M_33]*b[M_31];
    tmp[M_32] = a[M_30]*b[M_02]+a[M_31]*b[M_12]+a[M_32]*b[M_22]+a[M_33]*b[M_32];
    tmp[M_33] = a[M_30]*b[M_03]+a[M_31]*b[M_13]+a[M_32]*b[M_23]+a[M_33]*b[M_33];

    mat4_copy(tmp, m);

}
```