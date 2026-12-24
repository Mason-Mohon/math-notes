# L'Hopital's Rule, Euler's Method, and Solving Initial Value Problems Using Separation of Variables 3
2026-12-23
Math Academy
Subject: Calculus II Multistep
Topics: Euler's Method [L'Hopital's Rule](../Calculus%20I/L%27Hopital%27s%20Rule.md) IVPs [Solving First-Order IVPs Using Separation of Variables](../Calculus%20II/Solving%20First-Order%20IVPs%20Using%20Separation%20of%20Variables.md)


$$y^{\prime}=2xy-y,y\left(2\right)=1$$

## Q1
$$\displaylines{L\left(x\right)=f\left(a\right)+f^{\prime}\left(a\right)\left(x-a\right)\\ \\ L\left(x\right)=1+3\left(x-2\right)=3x-5}$$

## Q2
$$y\left(3\right)\approx4$$

## Q3
$$\displaylines{\Delta x=\frac12\\ \\ \begin{array}{cccc}x & y & y^{\prime} & \Delta y\\ \hline2 & 1 & 3 & \frac32\\ \frac52 & \frac52 & 10 & 5\\ 3 & \frac{15}{2} &  & \\  &  &  & \end{array}\\ y^{\prime}=\frac{25}{2}-\frac52=10\\ }$$

## Q4
$$\begin{array}{cccc}x & y & y^{\prime} & \Delta y\\ \hline2 & 1 & 3 & \frac32\\ \frac52 & \frac52 & 10 & 5\\ 3 & \frac{15}{2} &  & \\  &  &  & \end{array}$$

## Q5
$$\lim\limits_{x\to2}\dfrac{y(x)-1}{x^2+x-6}=\frac{y^{\prime}\left(x\right)}{2x+1}\Rightarrow\frac35$$

## Q6
$$\displaylines{\mathrm{d} y=2xy-y\\ \\ \frac{1}{y}\mathrm{d} y=2x-1\\ \\ \int\frac{1}{y}\mathrm{d} y=\int\left(2x-1\right)\mathrm{d} x\\ \\ \ln y=x^2-x\\ \\ y=Ke^{x^2-x}}$$

## Q7
$$\displaylines{y=Ke^{x^2-x}\\ \\ 1=Ke^2,K=\frac{1}{e^2}\\ \\ y=e^{x^2-x-2}}$$
