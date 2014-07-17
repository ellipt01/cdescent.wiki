Consider the following regularized linear regression model:

<b>b</b>=<b>Z</b> <b>&beta;</b>

where
<b>b</b>=(<b>y</b>; <b>0</b>),
<b>Z</b>=(<b>X</b>; &lambda;<sub>2</sub><b>D</b>)

This model is stored in <code>linregmodel</code> object.

** include/linregmodel.h **
<pre><code>typedef struct s_linregmodel	linregmodel;

struct s_linregmodel {
	bool      has_copy;     // has copy of x, y and d

	mm_real   *x;           // matrix of predictors X
	mm_dense  *y;           // observed data vector y (must be dense)
	mm_real   *d;           // linear operator matrix D

	double    lambda2;      // weight of penalty

	bool      is_regtype_lasso; // = (d == NULL || lambda2 &lt; eps)

	mm_dense  *c;           // = x' * y: correlation (constant) vector
	double    logcamax;     // log10 ( max( abs(c) ) )

	bool      ycentered;    // y is centered?
	bool      xcentered;    // x is centered?
	bool      xnormalized;  // x is normalized?

	double    sy;           // = sum_i y(i), if y is centered, sy = 0. 
	double   *sx;           // sx(j) = sum_i x(i,j), if X is centered, sx = NULL.
	double   *xtx;          // xtx(j) = x(:,j)' * x(:,j), if X is normalized, xtx = NULL.
	double   *dtd;          // dtd(j) = d(:,j)' * d(:,j)
};</code></pre>

To create new <code>linregmodel</code> object, use following function:
<pre><code>linregmodel *
linregmodel_new (mm_dense *y, mm_real *x, const double lambda2, mm_real *d,
                 bool has_copy, bool do_ycentering, bool do_xcentering, bool do_xnormalizing);
</code></pre>
where *x and *d are real symmetric / general, dense / sparse matrix of predictors and general penalty of regralization,<br>
and *y is real general dense vector (n = 1) of observed data.

if `has_copy` = true, `linregmodel` has own copy of *x, *y and *d.

if `do_ycentering` = true, y is replaced to y - mean(y),<br>
   `do_xcentering` = true, x(:, j) (column vector of x) is replaced to x(:, j) - mean( x(:, j) ),<br>
   `do_xnormalizing` = true, x(:, j) is normalized x(:, j) /= norm( x(:, j) ),<br>
so, x is sparse and `do_xcentering` = true, x is replaced to dense matrix.