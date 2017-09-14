### Description
Cross Multiplies a vec3 by another

### Arguments
* vec3 a factor
* vec3 b factor
* vec3 v product

### Source Code
```
void vec3_cross_multiply(vec3 a, vec3 b, vec3 v) {
	
	vec3 tmp;

	tmp[0] = a[1]*b[2] - a[2]*b[1];
	tmp[1] = a[2]*b[0] - a[0]*b[2];
	tmp[2] = a[0]*b[1] - a[1]*b[0];

	v[0] = tmp[0];
	v[1] = tmp[1];
	v[2] = tmp[2];

}
```