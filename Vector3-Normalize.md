### Description
Normalizes a Vector 3. 

### Arguments  
* vec3 a - the vec3 variable to be normalized 
* vec3 v - the normalized vec3 variable to be copied into

### Source Code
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