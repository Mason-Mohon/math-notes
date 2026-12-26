# Volumes of Revolution Using the Washer Method - Rotations Around Other Axes
2026-12-21
Math Academy
Subject: Calculus II
Topics: Volumes of Revolution Integrals

![](../assets/Pasted%20image%2020261221063132.png)



$$\displaylines{V_{\text{outer}}=\pi\int_{a}^{b}\left\lbrack\left(upper\right)-\left(lower\right)\right\rbrack^2\mathrm{d} x\\ \\ V_{\text{inner}}=\pi\int_{a}^{b}\left\lbrack\left(upper\right)-\left(lower\right)\right\rbrack^2\mathrm{d} x\\ \\ V=V_{\text{outer}}-V_{\text{inner}}}$$

## Q1
![](../assets/Pasted%20image%2020261221063342.png)
$$\displaylines{y=x-2,y=\sqrt{2x-4},y=-1\\ \\ x-2=\sqrt{2x-4}\Rightarrow x^2-6x+8=0=\left(x-4\right)\left(x-2\right),x=2,4\\ \\ V_{o}=\pi\int_2^4\left\lbrack\left(\sqrt{2x-4}\right)+1\right\rbrack^2\mathrm{d} x\\ \\ V_{i}=\pi\int_2^4\left\lbrack\left(x-2\right)+1\right\rbrack^2\mathrm{d} x\\ \\ V={\displaystyle\pi\int_2^4\left(\left[\sqrt{2x-4}+1\right]^2-\left[x-1\right]^2\right)\,\,\textrm{d}x}}$$

## Q2
![](../assets/Pasted%20image%2020261221063758.png)
$$\displaylines{y=e^{x^2},y=e^{x+2},x\in\left\lbrack-1,2\right\rbrack,y=-2\\ \\ e^{x^2}=e^{x+2}\Rightarrow x^2-x-2=0=\left(x-2\right)\left(x+1\right)\\ \\ V_{o}=\pi\int_{-1}^2\left\lbrack\left(e^{x+2}\right)+2\right\rbrack^2\mathrm{d} x\\ \\ V_{i}=\pi\int_{-1}^2\left\lbrack e^{x^2}+2\right\rbrack^2\mathrm{d} x\\ \\ V={\displaystyle\pi\int_{-1}^2\left(\left[e^{x+2}+2\right]^2-\left[e^{x^2}+2\right]^2\right)\textrm{d}x}}$$

## Q3
![](../assets/Pasted%20image%2020261221070356.png)
$$\displaylines{y=x+1,y=\dfrac{x^2}{2}+1,y=\frac12\\ \\ 2x+2=x^2+2,0=x\left(x-2\right),x=0,2\\ \\ V_{o}=\pi\int_0^2\left(x+\frac12\right)^2\mathrm{d}x\\ \\ V_{i}=\pi\int_0^2\left(\frac{x^2}{2}+\frac12\right)^2\mathrm{d} x\\ \\ V=\pi\int_0^2\left(x^2+x+\frac14-\frac{x^4}{4}-\frac{x^2}{2}-\frac14\right)\mathrm{d} x\\ \\ V=\frac{\pi}{4}\int_0^2\left(2x^2+4x-x^4\right)\mathrm{d} x=\frac{\pi}{4}\left\lbrack\frac23x^3+2x^2-\frac15x^5\right\rbrack_0^2\\ \\ =\frac{\pi}{4}\left(\frac{16}{3}+\frac{24}{3}-\frac{32}{5}\right)=\frac{26\pi}{15}}$$

## Q4
![](../assets/Pasted%20image%2020261221090947.png)
$$\displaylines{y=-x^3,y=-\sqrt[3]{x},y=1\\ \\ x=0,1\\ \\ V_{i}=\pi\int_0^1\left(-x^3-1\right)^2\mathrm{d}x\\ \\ V_{o}=\pi\int_0^1\left(-\sqrt[3]{x}-1\right)^2\mathrm{d}x\\ \\ V=\pi\int_0^1\left(x^{\frac23}+2\sqrt[3]{x}-x^6-2x^3\right)\mathrm{d}x\\ \\ =\pi\left\lbrack\frac35x^{\frac53}+\frac32x^{\frac43}-\frac17x^7-\frac12x^4\right\rbrack_0^1=\frac{3\pi}{5}+\frac{3\pi}{2}-\frac{\pi}{7}-\frac{\pi}{2}=\frac{51\pi}{35}}$$

## Q5
![](../assets/Pasted%20image%2020261221091146.png)
$$\displaylines{x=-2,x_{i}=y^2,(x+2)^2-7y^2=8\\ \\ x_{o}=\sqrt{8+7y^2}-2\\ \\ y^4+4y^2+4=8+7y^2\Rightarrow y^4-3y^2-4=\left(y^2+1\right)\left(y^2-4\right),y=\pm2\\ \\ V=\pi\int_{-2}^2\left(\left\lbrack8+7y^2\right\rbrack-\left\lbrack y^4+4y^2+4\right\rbrack\right)\mathrm{d} y\\ \\ =\pi\left\lbrack4y+y^3-\frac15y^5\right\rbrack_{-2}^2}$$

## Q6
![](../assets/Pasted%20image%2020261221091644.png)
$$\displaylines{x_{i}=\frac{6}{y},x_{o}=7-y,y\in\left\lbrack1,6\right\rbrack,x=-3\\ \\ V=\pi\int_1^6\left(\left\lbrack10-y\right\rbrack^2-\left\lbrack\frac{6}{y}+3\right\rbrack^2\right)\mathrm{d} y}$$


## Q7
![](../assets/Pasted%20image%2020261221091955.png)
$$\displaylines{x=5,x_{o}=\frac{y}{3},x_{i}=\sqrt{y}\\ \\ V=\pi\int_0^9\left(\left\lbrack\frac{y}{3}-5\right\rbrack^2-\left\lbrack\sqrt{y}-5\right\rbrack^2\right)\mathrm{d} y\\ \\ =\pi\int_0^9\left(\frac{y^2}{9}-\frac{13}{3}y+10\sqrt{y}\right)\mathrm{d} y\\ \\ =\pi\left\lbrack\frac{1}{27}y^3-\frac{13}{6}y^2+\frac{20}{3}y^{\frac32}\right\rbrack_0^9=\frac{63\pi}{2}}$$

## Q8
$$\displaylines{x=3,x_{i}=y,x_{o}=y^2\\ \\ V=\pi\int_0^1\left(y^4-7y^2+6y\right)\mathrm{d} y\\ \\ \frac{\pi}{5}-\frac{7\pi}{3}+3\pi=\frac{3\pi-35\pi+45\pi}{15}=\frac{13\pi}{15}}$$


# Review

$$\displaylines{V_{\text{outer}}=\pi\int_{a}^{b}\left\lbrack\left(upper\right)-\left(lower\right)\right\rbrack^2\mathrm{d} x\\ \\ V_{\text{inner}}=\pi\int_{a}^{b}\left\lbrack\left(upper\right)-\left(lower\right)\right\rbrack^2\mathrm{d} x\\ \\ V=V_{\text{outer}}-V_{\text{inner}}}$$

## Q1
$$\displaylines{y_{o}=\dfrac{x}{3},y_{i}=\sqrt{x},y\in\left\lbrack0,3\right\rbrack,x=-3\\ \\ V=\pi\int_0^3\left(\left\lbrack3y+3\right\rbrack^2-\left\lbrack y^2+3\right\rbrack^2\right)\mathrm{d} y}$$

## Q2
$$x_{o}=\frac{3}{y},x_{i}=4-y \\
\\
V=\pi\int_1^3\left(\left\lbrack4-\frac{3}{y}\right\rbrack^2-y^2\right)\mathrm{d} y
$$

## Q3
$$y_{i}=x^2-2,y_{o}=-x^2,y=-2 \\
\\
V=\pi\int_{-1}^1\left(\left\lbrack-x^2+2\right\rbrack^2-x^4\right)\mathrm{d} x \\
\\
=4\pi\int_{-1}^1\left(x^2+1\right)\mathrm{d} x=4\pi\left\lbrack\frac13x^3+x\right\rbrack_{-1}^1 \\
\\
=\left(\frac{4\pi}{3}+\frac{12\pi}{3}\right)-\left(-\frac{4\pi}{3}+\frac{12\pi}{3}\right)=\frac{16\pi}{3}
$$

## Q4
$$x_{i}=9-y^2,x_{o}=9-3y \\
\\
V=\pi\int_0^3\left(9y^2-y^4\right)\mathrm{d} y=\pi\left\lbrack3y^3-\frac15y^5\right\rbrack_0^3 \\
\\
V=81\pi-\frac{243\pi}{5}=\frac{162\pi}{5}
$$

## Q5
$$y_{o}=x,y_{i}=4-x^2,y=5 \\
\\
V=\pi\int_0^1\left(x^2-10x+25-x^4-2x^2-1\right)\mathrm{d} x \\
\\
V=\pi\int_0^1\left(-10x+24-x^4-x^2\right)\mathrm{d} x=\pi\left\lbrack5x^2+24x-\frac15x^5-\frac13x^3\right\rbrack_0^1 \\
\\
=-5\pi+24\pi-\frac{\pi}{5}-\frac{\pi}{3}=\frac{277\pi}{15}
$$
