### Description
Subtracts one vec3 from another vec3

### Arguments
* vec3 a the minuend
* vec3 b the subtrahend
* vec3 v the result

### Source Code
```
void vec3_subtract(vec3 a, vec3 b, vec3 v) {
	
	vec3 tmp;

	tmp[0] = a[0] - b[0];
	tmp[1] = a[1] - b[1];
	tmp[2] = a[2] - b[2];
	
	v[0] = tmp[0];
	v[1] = tmp[1];
	v[2] = tmp[2];

}
``` 