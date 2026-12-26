# Approximating Integrals Using Taylor Series
2026-12-15
Math Academy
Subject: Calculus II
Topics: Integrals [Taylor Series](Taylor%20Series.md)

[Recognizing Standard Maclaurin Series](Recognizing%20Standard%20Maclaurin%20Series.md)
[Representing Functions as Power Series](Representing%20Functions%20as%20Power%20Series.md)
$$\displaylines{f\left(x\right)=a_0+a_1x+a_2x^2+\cdots\\ \\ \int f\left(x\right)\mathrm{d} x=a_0\int\mathrm{d} x+a_1\int x\mathrm{d} x+a_2\int x^2\mathrm{d} x+\cdots\\ \\ =C+a_0x+a_1\frac{x^2}{2}+a_2\frac{x^3}{3}+\cdots}$$

## Q1
$$\displaylines{{\displaystyle{\int\dfrac{1}{1+x^3}\mathrm{d} x}}\\ \\ {\displaystyle{\int\dfrac{1}{1+x^3}\mathrm{d} x=C+x-\dfrac{x^4}{4}+\dfrac{x^7}{7}+\cdots}}}$$

## Q2
$$\displaylines{{\displaystyle{\int\dfrac{1}{1+2x^2}\mathrm{d} x}}=1-2x^2+4x^4-\ldots\\ \\ =C+x-\frac23x^3+\frac45x^5-\cdots}$$

## Q3
$$\displaylines{{\displaystyle{\int_0^{1/2}\dfrac{\ln{(1+x)}}{x}\mathrm{d} x}}=\int\left(1-\frac12x+\frac13x^2-\cdots\right)\mathrm{d} x\\ \\ =\left\lbrack x-\frac14x^2+\frac19x^3\right\rbrack_0^{\frac12}=\frac12-\frac{1}{16}+\frac{1}{72}-\cdots}$$

## Q4
$$\displaylines{{\displaystyle\int_0^{1/2}\dfrac{1}{1-2x^3}\mathrm{d} x=\int\left(1+2x^3+4x^6+\cdots\right)\mathrm{d} x}\\ \\ =\left\lbrack x+\frac12x^4+\frac47x^7+\cdots\right\rbrack_0^{\frac12}=\frac12+\frac{1}{32}+\frac{1}{224}+\cdots}$$


# Review

## Q1
$${\displaystyle{\arctan{x}=\int_0^{x}\dfrac{1}{1+t^2}}}\mathrm{d} t \\
\\
=\int\left(1-t^2+t^4-t^6+\cdots\right)\mathrm{d} x=x-\frac{x^3}{3}+\frac{x^5}{5}-\frac{x^7}{7}+\cdots
$$

## Q2
$${\displaystyle\int x\cos\left(x^2\right)\mathrm{d} x} \\
\\
=\int x\left(1-\frac{1}{2!}x^4+\frac{1}{4!}x^8-\cdots\right)\mathrm{d} x=\int\left(x-\frac{1}{2!}x^5+\frac{1}{4!}x^9-\cdots\right)\mathrm{d} x \\
\\
=C+\frac{x^2}{2}-\frac{x^6}{12}+\frac{x^{10}}{240}-\cdots
$$

## Q3
$$\int_0^{x}\frac{\cos t-1}{t}\mathrm{d}t \\
\\
=\int\frac{1}{x}\left(1-\frac{1}{2!}x^2+\frac{1}{4!}x^4-\cdots\right)\mathrm{d} x-\ln x \\
\\
{\displaystyle\int_0^{x}\dfrac{\cos{t}-1}{t}\mathrm{d} t=-\dfrac14x^2+\dfrac{1}{96}x^4-\dfrac{1}{4\,320}x^6+\cdots}
$$
