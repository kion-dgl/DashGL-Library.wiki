Application Interface for Vertex 3

* vec3_subtract
* vec3_cross_multiply
* vec3_normalize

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

```
void vec3_normalize(vec3 a, vec3 v) {

	float p;

	p = 0.0f;
	p += a[0] * a[0];
	p += a[1] * a[1];
	p += a[2] * a[2];
	
	p = 1.0f / (float)sqrt(p);
	
	v[0] = a[0] * p;
	v[1] = a[1] * p;
	v[2] = a[2] * p;

}
```

