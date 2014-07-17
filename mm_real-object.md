## mm_real object
<code>mm_real</code> object is the implementation of dense / sparse matrix which is compatible with the
[MatrixMarket](http://math.nist.gov/MatrixMarket/) format.<br>
This object has the following members:

** include/mmreal.h **
<pre><code>typedef struct s_mm_real mm_real;

struct s_mm_real {
	MM_typecode	typecode; // type of matrix. see mmio.h

	int		m;	// num of rows of matrix
	int		n;	// num of columns
	int		nz;	// num of nonzero matrix elements

	int		*i;	// row index of each nonzero elements: size = nz
	int		*p;	// p[0] = 0, p[j+1] = num of nonzeros in X(:, 1:j): size = n + 1
	double	*data;	// nonzero matrix elements: size = nz
};
</code></pre>This object supports real symmetric / general(unsymmetric) sparse, and real general dense matrix.
<br><br>
For example, consider the following 3x3 MatrixMarket format sparse matrix:
<pre><code>%%MatrixMarket matrix coordinate real general
3 3 4
1 1 1.
2 2 2.
3 2 3.
3 3 4.</code></pre>i.e.<pre><code>1 0 0
0 2 0
0 3 4</code></pre>
This matrix is stored as the following way:
<pre><code>typecode = "MCRG"  // Matrix Coordinate Real General
m = 3, n = 3, nz = 4
i = {0, 1, 2, 2}
p = {0, 1, 3, 4}
data = {1., 2., 3., 4.}
</code></pre>
However, in the case of dense matrix, *i and *p are not used.
<pre><code>%%MatrixMarket matrix array real general
3 3
1.
0.
0.
0.
2.
3.
0.
0.
4.</code></pre>
<pre><code>typecode = "MARG"  // Matrix Array Real General
m = 3, n = 3, nz = 9
i = NULL, p = NULL
data = {1., 0., 0., 0., 2., 3., 0., 0., 4.}
</code></pre>
### Create new mm_real object
To create new <code>mm_real</code> object, use the following function:
<pre><code>mm_real *mm_real_new (MMRealFormat format, bool symmetric, const int m, const int n, const int nz);
</code></pre>
where<pre><code>typedef enum {
	MM_REAL_DENSE  = 0,	// dense matrix
	MM_REAL_SPARSE = 1	// sparse matrix
} MMRealFormat;
</code></pre>
example: create n x n identity sparse matrix
<pre><code>mm_real  *s = mm_real_new (MM_REAL_SPARSE, true, n, n, n);
s->i = (int *) malloc (s->nz * sizeof (int));
s->data = (double *) malloc (s->nz * sizeof (double));
s->p = (int *) malloc ((s->n + 1) * sizeof (int));

s->p[0] = 0;
for (j = 0; j &lt; n; j++) {
    s->i[j] = j;
    s->data[j] = 1.;
    s->p[j + 1] = j + 1;
}</code></pre>

### Read / write MatrixMarket format file
<pre><code>mm_real  *mm_real_fread (FILE *fp);  // read mm file and return mm_real object
void     mm_real_fwrite (FILE *stream, mm_real *x, const char *format);  // write mm file to stream</code></pre>