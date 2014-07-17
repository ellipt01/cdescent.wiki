<code>mm_real</code> object is the implementation of dense / sparse matrix.
It has the following members:
<pre><code>typedef struct s_mm_real mm_real;

struct s_mm_real {
	MM_typecode	typecode; // type of matrix. see mmio.h

	int		m;	// num of rows of matrix
	int		n;	// num of columns
	int		nz;	// num of nonzero matrix elements

	int		*i;	// row index of each  nonzero elements: size = nz
	int		*p;	// p[0] = 0, p[j+1] = num of nonzeros in X(:, 1:j): size = n + 1
	double	*data;	// nonzero matrix elements: size = nz
}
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
<pre><code>typecode="MCRG"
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
<pre><code>typecode="MARG"
m = 3, n = 3, nz = 9
i = NULL, p = NULL
data = {1., 0., 0., 0., 2., 3., 0., 0., 4.}
</code></pre>
