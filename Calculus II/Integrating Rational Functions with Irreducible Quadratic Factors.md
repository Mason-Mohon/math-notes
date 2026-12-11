# Integrating Rational Functions with Irreducible Quadratic Factors
2026-12-02
Math Academy
Subject: Calculus II
Topics: Rational Functions Integrals


$$\displaylines{\frac{2x+3}{\left(x^2+4\right)\left(x-1\right)}=\frac{Ax+B}{\left(x^2+4\right)}+\frac{C}{\left(x-1\right)}\\ \\ x^2+c,c>0\text{ irreducible}\\ \\ ax^2+bx+c\text{ irreducible if }D=b^2-4ac<0\\ \\ \text{If }D\text{  }\ne\text{ perfect square, quadratic term }\\ \text{does not factor over rational numbers}}$$

## Q1
$$\displaylines{\dfrac{x^2+14x-25}{(x^2+10)(x+5)}=\dfrac{3x-1}{x^2+10}+\dfrac{D}{x+5}\\ \\ {\displaystyle{\int\dfrac{x^2+14x-25}{(x^2+10)(x+5)}\,\textrm{d}x}=?}\\ \\ x^2+14x-25=\left(3x-1\right)\left(x+5\right)+D\left(x^2+10\right)\\ \\ x=-5\\ \\ -70=35D,D=-2\\ \\ {\int\dfrac{x^2+14x-25}{(x^2+10)(x+5)}\,\textrm{d}x}=\int\frac{3x-1}{x^2+10}\mathrm{d} x-2\int\frac{1}{x+5}\mathrm{d} x\\ \\ =\dfrac32\ln\left(x^2+10\right)-\dfrac{\sqrt{10}}{10}\arctan\left(\dfrac{\sqrt{10}x}{10}\right)-2\ln|x+5|+C}$$

## Q2
$$\displaylines{\dfrac{2x^2-5x-16}{x\left(x^2+16\right)}=\dfrac{3x+B}{x^2+16}-\dfrac{1}{x}\\ \\ 2x^2-5x-16=x\left(3x+B\right)-\left(x^2+16\right)\\ \\ x=1\Rightarrow-19=B-14,B=-5\\ \\ {\displaystyle{\int\dfrac{2x^2-5x-16}{x(x^2+16)}\,\textrm{d}x}=\int}\dfrac{3x-5}{x^2+16}\mathrm{d} x-\int\dfrac{1}{x}\mathrm{d} x\\ \\ \dfrac32\ln\left(x^2+16\right)-\dfrac54\arctan\left(\dfrac{x}{4}\right)-\ln|x|+C}$$

$$ \int_{}^{}uv^{\prime}dx=uv-\int_{}^{}vu^{\prime}dx $$
## Q3
$$\displaylines{\dfrac{3x+1}{(x-1)(x^2+1)}\\ \\ 3x+1=\left(Ax+B\right)\left(x-1\right)+C\left(x^2+1\right)\\ \\ x=1\Rightarrow2C=4,C=2\\ \\ x=0\Rightarrow1=-B+2,B=1\\ \\ x=2\Rightarrow7=2A+1+10,A=-2\\ \\ \int\dfrac{3x+1}{(x-1)(x^2+1)}\mathrm{d} x=\int\frac{1}{x^2+1}\mathrm{d} x-2\int\frac{x}{x^2+1}\mathrm{d} x+2\int\frac{1}{x-1}\mathrm{d} x\\ \\ =2\ln\vert x-1\vert-\ln\left(x^2+1\right)+\arctan x+K}$$

## Q4
$$\displaylines{{\displaystyle\int\dfrac{-3x^2-7x-22}{(x+1)(x^2+5)}\,\textrm{d}x}\\ \\ -3x^2-7x-22=\left(Ax+B\right)\left(x+1\right)+C\left(x^2+5\right)\\ \\ x=-1\Rightarrow-18=6C,C=-3\\ \\ x=0\Rightarrow-22=B-15,B=-7\\ \\ x=1\Rightarrow-32=2A-14-18,A=0\\ \\ =-7\int\frac{1}{x^2+5}\mathrm{d} x-3\int\frac{1}{x+1}\mathrm{d} x\\ \\ =-3\ln|x+1|-\dfrac{7}{\sqrt5}\arctan\left(\dfrac{x}{\sqrt5}\right)+K}$$

## Q5
$$\displaylines{{\displaystyle\int\dfrac{15-25x}{(2x^2-6x+9)(x-4)}\,\textrm{d}x}\\ \\ 15-25x=\left(Ax+B\right)\left(x-4\right)+C\left(2x^2-6x+9\right)\\ \\ x=4\Rightarrow-85=17C,C=-5\\ \\ x=0\Rightarrow15=-4B-45,B=-15\\ \\ x=1\Rightarrow-10=-3A+20,A=10\\ \\ \frac52\int\frac{4x-6}{2x^2-6x+9}\mathrm{d} x-5\int\frac{1}{x-4}\mathrm{d} x\\ \\ \dfrac52\ln\left(2x^2-6x+9\right)-5\ln\vert x-4\vert+K}$$

## Q6
$$\displaylines{{\displaystyle\int\dfrac{4x^2-3x+4}{x(x^2-x+2)}\,\textrm{d}x}\\ \\ 4x^2-3x+4=x\left(Ax+B\right)+C(x^2-x+2)\\ \\ x=0\Rightarrow4=2C,C=2\\ x=1\Rightarrow5=A+B+4,A=1-B\\ x=-1\Rightarrow11=A-B+8,3=A-B\\ \\ A=2,C=2,B=-1\\ \\ \int\frac{2x-1}{x^2-x+2}\mathrm{d} x+2\int\frac{1}{x}\mathrm{d} x\\ \\ 2\ln|x|+\ln(x^2-x+2)+K}$$


# Review

## Q1
$$\displaylines{{\displaystyle\int\dfrac{x^2+2x+17}{(x^2+7)(x+1)}\,\textrm{d}x}\\ \\ x^2+2x+17=\left(Ax+B\right)\left(x+1\right)+C\left(x^2+7\right)\\ \\ x=-1\Rightarrow16=8C,C=2\\ x=0\Rightarrow17=B+14,B=3\\ x=1\Rightarrow20=2A+22,A=-1\\ \\ \int\dfrac{x^2+2x+17}{(x^2+7)(x+1)}\,\textrm{d}x=3\int\frac{1}{x^2+7}\mathrm{d} x-\int\frac{x}{x^2+7}\mathrm{d} x+\int\frac{2}{x+1}\mathrm{d} x\\ \\ =-\dfrac12\ln\left(x^2+7\right)+\dfrac{3}{\sqrt7}\arctan\left(\dfrac{x}{\sqrt7}\right)+2\ln\vert x+1\vert+K}$$

## Q2
$$\displaylines{{\displaystyle\int\dfrac{-2x^2-14x+15}{(x+2)(x^2+3)}\,\textrm{d}x}\\ \\ -2x^2-14x+15=\left(Ax+B\right)\left(x+2\right)+C\left(x^2+3\right)\\ \\ x=-2\Rightarrow35=7C,C=5\\ x=0\Rightarrow15=2B+15,B=0\\ x=1\Rightarrow-1=3A+20,A=-7\\ \\ {\displaystyle\int\dfrac{-2x^2-14x+15}{(x+2)(x^2+3)}\,\textrm{d}x}=-7\int\frac{x}{x^2+3}\mathrm{d} x+5\int\frac{1}{x+2}\mathrm{d} x\\ \\ =5\ln|x+2|-\dfrac72\ln\left(x^2+3\right)+K}$$

## Q3
$$\displaylines{{\displaystyle\int\dfrac{2x^2-3x-9}{(x+3)(x^2-4x-3)}\,\textrm{d}x}\\ \\ 2x^2-3x-9=\left(Ax+B\right)\left(x+3\right)+C\left(x^2-4x-3\right)\\ \\ x=-3\Rightarrow18=18C,C=1\\ x=0\Rightarrow-9=3B-3,B=-2\\ x=1\Rightarrow-10=4A-14,A=1\\ \\ {\displaystyle\int\dfrac{2x^2-3x-9}{(x+3)(x^2-4x-3)}\,\textrm{d}x}=\int\frac{x-2}{x^2-4x-3}\mathrm{d} x+\int\frac{1}{x+3}\mathrm{d} x\\ \\ \ln\vert x+3\vert+\dfrac12\ln\vert x^2-4x-3\vert+K}$$
