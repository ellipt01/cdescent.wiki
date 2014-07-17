<code>cdescent</code> is an object of coordinate descent algorithm for L1 penalized problem.

** include/cdescent.h **
<pre><code>typedef struct s_cdescent	cdescent;

struct s_cdescent {
	const linregmodel  *lreg;       // linear regression model

	double             tolerance;   // tolerance of convergence

	double             lambda1;     // regularization parameter of L1 penalty
	double             lambda1_max;	// maximum value of lambda1

	double             b;           // intercept
	double             nrm1;        // = sum_j |beta_j|
	mm_real            *beta;       // solution

	mm_real            *mu;         // mu = X * beta, estimate of y
	mm_real            *nu;         // nu = D * beta

	bool               parallel;    // enable parallel calculation
	int                total_iter;  // total number of iterations
};</code></pre>
