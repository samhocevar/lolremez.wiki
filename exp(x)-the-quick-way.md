# Remez tutorial 1/5: exp(x) the quick way

This is a hands-on example of the Lol Remez toolkit.

In this section we are going to approximate the *exp(x)* function on [-1,1] using a polynomial.

## Getting started

If you do not have the full Lol Engine source code, download and unpack the latest [wiki:oss/lolremez LolRemez] tarball.

The file you should edit is `remez.cpp`.

## What does Remez do?

Given a function *f* and a range *[a,b]*, the Remez algorithm looks for the polynomial *P(x)* that minimises the following error value *E*:

![f1]

Note that *E* is not a parameter. It is a value that the algorithm computes together with the polynomial. Though we will see ways to fine-tune the error, a general rule is: if you want a smaller error, ask for a polynomial of higher degree.

## Invocation

```sh
lolremez -d 4 -r -1:1 "exp(x)"
```

What does this mean?

 * `exp(x)` is the function we want to approximate.
 * `-d 4` asks for a **4th-degree polynomial**.
 * `-r -1:1` runs the solver on the **[-1,1] range**.

After all the iterations the output should look like this:

```cpp
/* Approximation of f(x) = exp(x)
 * on interval [ -1.0000000000000000000, 1.0000000000000000000 ]
 * with a polynomial of degree 4. */
float f(float x)
{
    float u = 4.4155517622880223000e-2f;
    u = u * x + 1.7734527436884122688e-1f;
    u = u * x + 4.9883511709023591553e-1f;
    u = u * x + 9.9730925167444643205e-1f;
    return u * x + 1.0000900001021276399f;
}
```

## Additional options

Adding the `--progress` flag will also output the actual polynomial at each iteration of the algorithm:

```
   1.0000900001021276399
 + 9.9730925167444643205e-1 * x
 + 4.9883511709023591553e-1 * x**2
 + 1.7734527436884122688e-1 * x**3
 + 4.4155517622880223000e-2 * x**4
```

Adding the `--stats` flag will show timing information as well as the final maximal error:

```
 -:- timing for extrema: 44.765423 ms
 -:- error: 5.4666760051379794745e-4
 -:- timing for inversion: 1.138785 ms
```

## Analysing the results

Plotting the real exponential function and our `fastexp` function gives the following curves:

[[Image(fastexp.png, nolink)]]

The curves are undistinguishable. Actually they differ by no more than 5.46668e-4, which is the value the `lolremez` output gave.

It can be verified on the following error curve:

[[Image(fastexp-error.png, nolink)]]

## Conclusion

You should now be all set up for your own minimax polynomial computation!

Please report any trouble you may have had with this document to sam@hocevar.net. You may then carry on to the next section: [wiki:doc/maths/remez/tutorial-relative-error switching to relative error].

[f1]: http://mathurl.com/yatkdhoe.png
