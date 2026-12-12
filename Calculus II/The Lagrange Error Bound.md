# The Lagrange Error Bound
2026-12-08
Math Academy
Subject: Calculus II
Topics: Taylor Polynomials

Error between Taylor polynomial and the function.
$$\displaylines{P_2\left(x\right)=f\left(a\right)+f^{\prime}\left(a\right)\left(x-a\right)+\frac12f^{\prime\prime}\left(a\right)\left(x-a\right)^2\\ \\ R_2\left(x\right)=f\left(x\right)-P_2\left(x\right)}$$

Lagrange error bound states that upper bound is given by
$$\displaylines{\left|R_2\right|\le\frac{M}{3!}\left|x-a\right|^3\\ \\ M=\left|f^{\left(3\right)}\left(x\right)\right|}$$

## Q1
$$\displaylines{f(x)=(1+x)^{3/2},x=0.9\\ \\ f^{\prime}\left(x\right)=\frac32\sqrt{1+x}\\ \\ f^{\prime\prime}\left(x\right)=\frac{3}{4\sqrt{1+x}}\\ \\ P_2\left(x\right)=1+\frac32x\sqrt{1+x}+\frac{3x^2}{4\sqrt{1+x}}\\ \\ f^{\left(3\right)}\left(x\right)=-\frac{3}{8\left(1+x\right)^{\frac32}}\\ \\ M=\left|f^{\left(3\right)}\left(0.9\right)\right|=\frac38\left(1.9\right)^{-\frac32}=0.375\\ \\ R_2\left(0.9\right)\le\frac{\frac38}{6}\left(0.9\right)^3=0.0455625}$$

## Q2
$$\displaylines{f(x)=e^{x}\\ \\ M=e^{0.7}=2.013\\ \\ |R_2|\leq0.115}$$


$$\displaylines{R_{n}\left(x\right)=f\left(x\right)-P_{n}\left(x\right)\\ \\ \left|R_{n}\left(x\right)\right|\le\frac{M}{\left(n+1\right)!}\left|x-a\right|^{n+1}}$$

## Q3
$$\displaylines{f(x)=e^{x},e^{0.5},a=1\\ \\ f^{\left(4\right)}\left(x\right)=e^{0.5}\\ \\ \left|R_3\right|\le\frac{e^{0.5}}{24}\left(0.5^{}\right)^4=0.0043}$$

## Q4
$$\displaylines{f(x)=e^{-x},a=0,x=1\\ \\ M=1\\ \\ \quad\left|R_3\right|\leq\dfrac{1}{24}}$$

## Q5
$$\displaylines{f(x)=\sqrt{x+1},a=0,x=0.6\\ \\ f^{\prime}\left(x\right)=\frac{1}{2\sqrt{x+1}}\Rightarrow f^{\prime\prime}\left(x\right)=-\frac{1}{4\left(x+1\right)^{\frac32}}\Rightarrow f^{\left(3\right)}\left(x\right)=\frac38\left(x+1\right)^{-\frac52}\\ \\ M=\left|f^{\left(4\right)}\left(x\right)\right|=\frac{15}{16}\left(x+1\right)^{-\frac52}=0.2895151666\\ \\ \left|R_3\right|\le\frac{0.2895151666}{24}\left(0.6\right)^4=0.0016}$$


# Review

## Q1
$$\displaylines{f(x)=x^{3/2},x=4\\ \\ P_2\left(x\right)=8+3\left(x-4\right)+\frac12f^{\prime\prime}\left(a\right)\left(x-a\right)^2\\ \\ M=f^{\left(3\right)}\left(4\right)=\frac{3}{64}\\ \\ \left|R_2\right|\le\frac{1}{128}\left|x-4\right|^3\le\frac{1}{16}}$$

## Q2
$$\displaylines{f(x)=\ln x,a=1,x=1.4\\ \\ M=f^{\left(3\right)}\left(1.4\right)}$$

## Q3
$$\displaylines{f\left(x\right)=\ln x,P_3(x)\\ \\ f^{\left(3\right)}\left(x\right)=\frac{2}{x^3},f^{\left(4\right)}\left(x\right)=-\frac{6}{x^4}\\ \\ a=1,x=2\\ \\ R_2\le\frac{-6}{24}}$$

## Q4
$$\displaylines{f(x)=(4+x)^{3/2},a=0,x=4.5\\ \\ f^{\prime}\left(x\right)=\frac32\sqrt{4+x}\\ \\ f^{\prime\prime}\left(x\right)=\frac{3}{4\sqrt{4+x}}\\ \\ f^{\left(3\right)}\left(x\right)=-\frac{3}{8\sqrt{\left(4+x\right)^3}}\\ f^{\left(3\right)}\left(0\right)=-\frac{3}{64}=-M\\ f^{\left(3\right)}\left(4.5\right)=-\frac{3}{8\cdot9.545941546018392}\\ \\ R_2=\frac{729}{1024}}$$
