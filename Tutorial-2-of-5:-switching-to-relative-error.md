In the [[previous section|Tutorial-1-of-5:-exp(x)-the-quick-way]], we saw that `lolremez` looked for a polynomial *P(x)* and the smallest error value *E* such that:

![f1]

Where *f(x) = exp(x)*.

A look at the error graph indicates that the error values in -1 and 1 are the same but the **relative error** values are not: it is about 0.15% for -1 whereas it is about 0.02% for 1.

## Representing the relative error mathematically

We actually want a polynomial *P(x)* and the smallest error value *E* such that:

![f2]

Fortunately `lolremez` is able to find such a polynomial, too.

## Invocation

```sh
lolremez -d 4 -r -1:1 "exp(x)" "exp(x)"
```

See the subtle change? `exp(x)` is now passed twice; the second argument is called the **weight function**. We are now minimising the following expression:

![f3]

Where *f(x) = exp(x)*, just like before, and *g(x) = exp(x)*.

After all the iterations the output should be as follows:

```cpp
/* Approximation of f(x) = exp(x)
 * with weight function g(x) = exp(x)
 * on interval [ -1.0000000000000000000, 1.0000000000000000000 ]
 * with a polynomial of degree 4. */
float f(float x)
{
    float u = 3.9962914225208867552e-2f;
    u = u * x + 1.7648623219024696305e-1f;
    u = u * x + 5.0289865085404914825e-1f;
    u = u * x + 9.9793872910703643074e-1f;
    return u * x + 9.9962789571721377560e-1f;
}
```

## Analysing the results

Again, the polynomial and the original function are undistinguishable:

[[images/fastexp2.png]]

However, the error curve now looks like this:

[[images/fastexp2-error.png]]

We accomplished our goal: **the relative error is minimised**; it is about 0.05% for -1 and 0.05% for 1 (versus 0.15% and 0.02% respectively).

## Conclusion

You should now be able to weigh your error function to control the final error curve of the minimax polynomial!

Please report any trouble you may have had with this document to sam@hocevar.net. You may then carry on to the next section: [[changing variables for simpler polynomials|Tutorial-3-of-5:-changing-variables-for-simpler-polynomials]].

[f1]: http://mathurl.com/ycjwka7r.png "\max_{x \in [-1, 1]}{\big\vert f(x) - P(x)\big\vert} = E"
[f2]: http://mathurl.com/y96ol9qx.png "\max_{x \in [-1, 1]}{\bigg\lvert\dfrac{\exp(x) - P(x)}{\exp(x)}\bigg\rvert} = E"
[f3]: http://mathurl.com/y9e9aln9.png "\max_{x \in [-1, 1]}{\dfrac{\big\lvert f(x) - P(x)\big\rvert}{\big\lvert g(x)\big\rvert}} = E"

