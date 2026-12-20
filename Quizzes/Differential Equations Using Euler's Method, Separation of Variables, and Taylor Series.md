# Differential Equations Using Euler's Method, Separation of Variables, and Taylor Series
2026-12-19
Math Academy
Subject: Calculus II Multistep
Topics: Euler's Method [Solving First-Order ODEs Using Separation of Variables](../Calculus%20II/Solving%20First-Order%20ODEs%20Using%20Separation%20of%20Variables.md) [Taylor Series](../Calculus%20II/Taylor%20Series.md)


$$\frac{\mathrm{d} y}{\mathrm{d} x}=xy,y=f\left(x\right),y\left(0\right)=1$$

## Q1
$$\displaylines{f^{\prime\prime}\left(x\right)=x^2y+y\\ f^{\prime\prime}\left(0\right)=1}$$

## Q2
$$\displaylines{\Delta x=0.5\\ \\ \begin{array}{cccc}x & y & y^{\prime} & \Delta y\\ \hline0 & 1 & 0 & 0\\ 0.5 & 1 & 0.5 & 0.25\\ 1 & 1.25 &  & \end{array}}$$

## Q3
$$\displaylines{y=y\left(x\right)\\ \\ \int\frac{1}{y}\cdot\frac{\mathrm{d} y}{\mathrm{d} x}\mathrm{d} x=\int x\mathrm{d} x\\ \\ \ln y=\frac12x^2\\ \\ y=K\cdot e^{\frac{x^2}{2}}}$$

## Q4
$$f\left(x\right)=e^{\frac{x^2}{2}}$$

## Q5
$$\displaylines{e^{\frac{x^2}{2}}=1+\frac12x^2+\frac18x^4+\cdots\\ \\ f^{\prime}\left(x\right)=xe^{\frac{x^2}{2}}\\ \\ f^{\prime\prime}\left(x\right)=x^2e^{\frac{x^2}{2}}+e^{\frac{x^2}{2}},f^{\prime\prime}\left(0\right)=1\\ \\ f^{\left(3\right)}\left(x\right)=2xe^{\frac{x^2}{2}}+x^3e^{\frac{x^2}{2}}+xe^{\frac{x^2}{2}}=e^{\frac{x^2}{2}}\left(x^3+3x\right)\\ \\ f^{\left(4\right)}\left(x\right)=xe^{\frac{x^2}{2}}\left(x^3+3x\right)+e^{\frac{x^2}{2}}\left(3x^2+3\right),f^{\left(4\right)}\left(0\right)=3}$$

## Q6
$${\displaystyle\int_0^1f(x)\,\textrm{d}x\,\,\approx\,\,}\left\lbrack x+\frac16x^3+\frac{1}{40}x^5\right\rbrack_0^1=\frac76+\frac{1}{40}=\frac{140}{120}+\frac{3}{120}=\frac{143}{120}$$

## Q7
$$\displaylines{{\displaystyle f(x)=\sum_{n=0}^{\infty}\dfrac{x^{2n}}{2^{n}\cdot n!}}\\ \\ L=\lim_{n\to\infty}\left|\frac{x^{2n}\cdot x^2}{2\left(n+1\right)\cdot2^{n}\cdot n!}\cdot\frac{2^{n}\cdot n!}{x^{2n}}\right|=\frac{x^2}{2}\lim_{n\to\infty}\left(\frac{1}{2n+2}\right)\to0\\ \\ R=\infty}$$

## Q8
$$\displaylines{f^{\prime}\left(x\right)=y=xe^{\frac{x^2}{2}}\\ \\ f^{\prime}\left(x\right)\approx x+\frac12x^3+\frac18x^5\\ \\ y^{\prime}=x^2e^{\frac{x^2}{2}}+e^{\frac{x^2}{2}},y^{\prime}\left(0\right)=1\\ \\ y^{\left(3\right)}\left(x\right)=xe^{\frac{x^2}{2}}\left(x^3+3x\right)+e^{\frac{x^2}{2}}\left(3x^2+3\right)=e^{\frac{x^2}{2}}\left(x^4+6x^2+3\right)\\ \\ y^{\left(3\right)}\left(0\right)=3\\ \\ y^{\left(4\right)}\left(x\right)=xe^{\frac{x^2}{2}}\left(x^4+6x^2+3\right)+e^{\frac{x^2}{2}}\left(4x^3+12x\right)=e^{\frac{x^2}{2}}\left(x^5+10x^3+15x\right)}$$
