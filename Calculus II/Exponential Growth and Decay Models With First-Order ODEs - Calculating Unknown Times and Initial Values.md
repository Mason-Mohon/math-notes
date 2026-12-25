# Exponential Growth and Decay Models With First-Order ODEs - Calculating Unknown Times and Initial Values
2026-12-24
Math Academy
Subject: Calculus II
Topics: Growth and Decay ODEs Differentiation

If a population is growing, we are often interested to know how long it will take for the population to reach a particular size.

Since the rate of growth of a population is often modeled using a differential equation, we typically follow a three-step process:
- **Step 1:** Find the general solution of the differential equation.
- **Step 2:** Apply an initial condition to find a particular solution.
- **Step 3:** Use the particular solution to set up and solve an equation for the unknown quantity.


$$\displaylines{\frac{dP}{\mathrm{d} t}=rP,P=P\left(t\right)\\ \\ r>0\text{ is a constant of proportionality}\\ \\ P\left(t\right)=P_0e^{rt}\\ \\ P_0=P\left(0\right)\text{ is the general solution}}$$


$$\displaylines{B\left(t\right),\frac{\mathrm{d} B}{\mathrm{d} t}=0.05B\\ \\ B\left(t\right)=B_0e^{0.05t}\\ \\ B\left(t_1\right)=1.6B_0,t=?\\ \\ 1.6B_0=B_0e^{0.05t_1}\Rightarrow1.6=e^{0.05t_1}\Rightarrow\ln\left(1.6\right)=0.05t_1\Rightarrow t_1\approx9.40}$$

## Q1
$$\displaylines{\dfrac{\textrm{d}B}{\textrm{d}t}=0.06B,B_0=50000,B\left(t_1\right)=200000\\ \\ B\left(t\right)=50000\cdot e^{0.06t}\\ \\ 200000=50000\cdot e^{0.06t_1}\\ \\ t_1=\frac{\ln4}{0.06}\approx23}$$

## Q2
$$\displaylines{\frac{\mathrm{d} P}{\mathrm{d} t}=0.02P\\ \\ P\left(t_1\right)=2P_0\\ \\ P\left(t\right)=P_0e^{0.02t}\\ \\ t_1=\frac{\ln2}{0.02}\approx35}$$

## Q3
$$\displaylines{\dfrac{\textrm{d}B}{\textrm{d}t}=-0.012B,B_0=200,B\left(t_1\right)=180\\ \\ 180=200\cdot e^{-0.012t_1}\\ \\ e^{0.012t_1}=\frac{10}{9}\Rightarrow t_1=\frac{\ln\left(\frac{10}{9}\right)}{0.012}\approx9}$$

## Q4
$$\displaylines{\dfrac{\textrm{d}V}{\textrm{d}t}=-0.05V,V_0=150000,V\left(t_1\right)=125000\\ \\ t_1=\frac{\ln\left(\frac65\right)}{0.05}\approx4}$$

## Q5
$$\displaylines{V^{\prime}(t)=-rV(t),\\ \\ V\left(t_1\right)=\frac16V_0\Rightarrow t_1=\frac{\ln6}{r}\\ \\ V\left(10\right)=\frac14V_0\Rightarrow W_0e^{-10r}=\frac14W_0,r=\frac{\ln4}{10}\\ \\ t_1=10\cdot\frac{\ln6}{\ln4}\approx13}$$

## Q6
$$\displaylines{D^{\prime}(t)=-rD(t)\\ \\ D\left(t_1\right)=\frac13D_0\Rightarrow t_1=\frac{\ln3}{r}\\ \\ D\left(2\right)=\frac34D_0\Rightarrow e^{2r}=\frac43\Rightarrow r=\frac{\ln\left(\frac43\right)}{2}\\ \\ t_1=2\frac{\ln\left(3\right)}{\ln\left(\frac43\right)}\approx7.6}$$

## Q7
$$\displaylines{P^{\prime}(t)=-0.1P(t),P\left(5\right)=3200,P\left(9\right)=?\\ \\ P\left(t\right)=P_0e^{-0.1t}\\ \\ 3200\cdot e^{0.5}=P_0\\ \\ P\left(9\right)=3200\cdot e^{0.5-0.9}=\frac{3200}{e^{0.4}}\approx2145}$$

## Q8
$$\displaylines{E^{\prime}(t)=0.02E(t),E\left(4\right)=124.50\\ \\ E\left(t\right)=E_0\cdot e^{0.02t}\\ \\ \frac{124.50}{e^{0.08}}=E_0\approx114.93}$$

# Review

## Q1
$$$$

## Q2
$$$$

## Q3
$$$$
