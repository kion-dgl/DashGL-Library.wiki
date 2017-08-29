* mat4_scale
* mat4_translate
* mat4_rotate_x
* mat4_rotate_y
* mat4_rotate_z
* mat4_rotate

![mat4 scale](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_scale.png?raw=true)

```
void mat4_scale(vec3 s, mat4 m) {

	m[M_00] = s[0];
	m[M_01] = 0.0f;
	m[M_02] = 0.0f;
	m[M_03] = 0.0f;

	m[M_10] = 0.0f;
	m[M_11] = s[1];
	m[M_12] = 0.0f;
	m[M_13] = 0.0f;

	m[M_20] = 0.0f;
	m[M_21] = 0.0f;
	m[M_22] = s[2];
	m[M_23] = 0.0f;

	m[M_30] = 0.0f;
	m[M_31] = 0.0f;
	m[M_32] = 0.0f;
	m[M_33] = 1.0f;

}
```

![mat4 translate](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_translate.png?raw=true)

```
void mat4_translate(vec3 t, mat4 m) {
	
    m[M_00] = 1.0f;
    m[M_10] = 0.0f;
    m[M_20] = 0.0f;
    m[M_30] = 0.0f;

    m[M_01] = 0.0f;
    m[M_11] = 1.0f;
    m[M_21] = 0.0f;
    m[M_31] = 0.0f;

    m[M_02] = 0.0f;
    m[M_12] = 0.0f;
    m[M_22] = 1.0f;
    m[M_32] = 0.0f;

    m[M_03] = t[0];
    m[M_13] = t[1];
    m[M_23] = t[2];
    m[M_33] = 1.0f;

}
```

![mat4 rotate x](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_rotate_x.png?raw=true)

```
void mat4_rotate_x(float x, mat4 m) {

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

![mat4 rotate y](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_rotate_y.png?raw=true)

```
void mat4_rotate_y(float y, mat4 m) {

	m[M_00] = cos(y);
	m[M_01] = 0.0f;
	m[M_02] = sin(y);
	m[M_03] = 0.0f;
	m[M_10] = 0.0f;
	m[M_11] = 1.0f;
	m[M_12] = 0.0f;
	m[M_13] = 0.0f;
	m[M_20] =-sin(y);
	m[M_21] = 0.0f;
	m[M_22] = cos(y);
	m[M_23] = 0.0f;
	m[M_30] = 0.0f;
	m[M_31] = 0.0f;
	m[M_32] = 0.0f;
	m[M_33] = 1.0f;

}
```

![mat4 rotate z](https://github.com/kion-dgl/DashGL/blob/master/fig/mat4_rotate_z.png?raw=true)

```
void mat4_rotate_z(float z, mat4 m) {

	m[M_00] = cos(z);
	m[M_01] =-sin(z);
	m[M_02] = 0.0f;
	m[M_03] = 0.0f;
	m[M_10] = sin(z);
	m[M_11] = cos(z);
	m[M_12] = 0.0f;
	m[M_13] = 0.0f;
	m[M_20] = 0.0f;
	m[M_21] = 0.0f;
	m[M_22] = 1.0f;
	m[M_23] = 0.0f;
	m[M_30] = 0.0f;
	m[M_31] = 0.0f;
	m[M_32] = 0.0f;
	m[M_33] = 1.0f;

}
```

```
void mat4_rotate(vec3 r, mat4 m) {

	mat4 rot_x, rot_y, rot_z;
	mat4_rotate_x(r[0], rot_x);
	mat4_rotate_y(r[1], rot_y);
	mat4_rotate_z(r[2], rot_z);

	mat4_multiply(rot_x, rot_y, m);
	mat4_multiply(m, rot_z, m);

}
```