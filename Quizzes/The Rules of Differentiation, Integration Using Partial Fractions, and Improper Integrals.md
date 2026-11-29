# The Rules of Differentiation, Integration Using Partial Fractions, and Improper Integrals
2026-11-28
Math Academy
Subject: Calculus II Multistep
Topics: [Improper Integrals](../Calculus%20II/Improper%20Integrals.md) Integrals Partial Fractions Differentiation


$$f(x)=\dfrac{7}{2x^2-5x-3}=7\left(2x^2-5x-3\right)^{-1}$$

## Q1
$$f^{\prime}\left(x\right)=-\frac{28x-35}{\left(2x^2-5x-3\right)^2}=-\left(2x^2-5x-3\right)^{-2}\left(28x-35\right)$$

## Q2
$$m=f^{\prime}\left(2\right)=-\frac{56-35}{\left(8-10-3\right)^2}=-\frac{21}{25}$$

## Q3
$$\displaylines{g(2)=-2,g^{\prime}(2)=\dfrac12,h(x)=\dfrac{5-25f(x)}{g(x)+3},h^{\prime}\left(2\right)=?\\ \\ f\left(2\right)=-\frac75\\ \\ h^{\prime}\left(x\right)=\frac{-25f^{\prime}\left(x\right)\left(g\left(x\right)+3\right)-g^{\prime}\left(x\right)\left(5-25f\left(x\right)\right)}{\left(g\left(x\right)+3\right)^2}\\ \\ h^{\prime}\left(2\right)=\frac{21\cdot1-20}{1}=1}$$

## Q4
$$\displaylines{x\in\left(-\dfrac12,3\right)\\ \\ -\left(2x^2-5x-3\right)^{-2}\left(28x-35\right)=0\\ \\ x=\frac{35}{28}=\frac54}$$

## Q5
$$\displaylines{\int_4^{\infty}f(x)\,\textrm{d}x=A\int_4^{\infty}\dfrac{\textrm{d}x}{x-3}+B\int_4^{\infty}\dfrac{\textrm{d}x}{2x+1}\\ \\ \dfrac{7}{2x^2-5x-3}=\frac{A}{x-3}+\frac{B}{2x+1}\\ \\ 7=\left(2x+1\right)A+\left(x-3\right)B\\ \\ x=-\frac12\Rightarrow7=-\frac72B,B=-2\\ \\ x=3\Rightarrow7=7A,A=1}$$

## Q6
$$\displaylines{{\displaystyle\int_4^{\infty}f(x)\;\textrm{d}x=\,}\lim_{a\to\infty}\int_4^{a}\left(\frac{1}{x-3}-\frac{2}{2x+1}\right)\mathrm{d} x\\ \\ =\lim_{a\to\infty}\left\lbrack\ln\left|x-3\right|-\ln\left|2x+1\right|\right\rbrack_4^{a}=\ln\left(\frac92\right)}$$
