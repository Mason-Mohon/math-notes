# The Arc Length of a Polar Curve
2026-12-21
Math Academy
Subject: Calculus II
Topics: Polar Coordinates Arc Length


$$L=\int_{\theta_1}^{\theta_2}\sqrt{r^2+\left(\frac{\mathrm{d} r}{\mathrm{d}\theta}\right)^2}\mathrm{d}\theta$$

## Q1
$$\displaylines{r=5+\sin(5\theta),0\leq\theta\leq\pi\\ \\ \frac{\mathrm{d} r}{\mathrm{d}\theta}=5\cos\left(5\theta\right)\\ \\ L=\int_0^{\pi}\sqrt{25+10\sin\left(5\theta\right)+\sin^2\left(5\theta\right)+25\cos^2\left(5\theta\right)}\mathrm{d}\theta\\ \\ \sin^2\left(5\theta\right)=1-\cos^2\left(5\theta\right)\\ \\ {\displaystyle{\int_0^{\pi}\sqrt{26+5\sin(5\theta)+24\cos^2(5\theta)}\:\textrm{d}\theta}}}$$

## Q2
$$\displaylines{r=1+\cos(2\theta),-\dfrac{\pi}{2}\leq\theta\leq\dfrac{\pi}{2}\\ \\ \frac{\mathrm{d}r}{\mathrm{d}\theta}=-2\sin\left(2\theta\right)\\ \\ L=\int_{-\frac{\pi}{2}}^{\frac{\pi}{2}}\sqrt{2+2\cos\left(2\theta\right)+3\sin^2\left(2\theta\right)}\mathrm{d}\theta}$$

## Q3
$$\displaylines{r=3\sin(4\theta),0\leq\theta\leq\dfrac{\pi}{4}\\ \\ \frac{\mathrm{d} r}{\mathrm{d}\theta}=12\cos\left(4\theta\right)\\ \\ L=\int_0^{\frac{\pi}{4}}\sqrt{9\sin^2\left(4\theta\right)+144\cos^2\left(4\theta\right)}\mathrm{d}\theta\\ \\ =3{\displaystyle{\int_0^{\pi/4}\sqrt{\sin^2(4\theta)+16\cos^2(4\theta)}\:\textrm{d}\theta}}}$$

## Q4
$$\displaylines{r=1-\cos\theta,0\leq\theta\leq\dfrac{\pi}{2}\\ \\ \sin{\left(\dfrac{x}{2}\right)}=\sqrt{\dfrac{1-\cos{x}}{2}}\\ \\ \frac{\mathrm{d}r}{\mathrm{d}\theta}=\sin\theta\\ \\ L=\int_0^{\frac{\pi}{2}}\sqrt{1-2\cos\theta+\cos^2\theta+\sin^2\theta}\mathrm{d}\theta\\ \\ =2\int_0^{\frac{\pi}{2}}\sqrt{\frac{1-\cos\theta}{2}}\mathrm{d}\theta=2\int_0^{\frac{\pi}{2}}\sin\left(\frac{\theta}{2}\right)\mathrm{d}\theta\\ \\ =4\left\lbrack-\cos\left(\frac{\theta}{2}\right)\right\rbrack_0^{\frac{\pi}{2}}=\left(-\frac{\sqrt2}{2}\cdot4\right)-\left(-4\right)=4-2\sqrt2}$$

## Q5
$$\displaylines{r=5^{\theta/2},0\leq\theta\leq2\\ \\ \frac{\mathrm{d} r}{\mathrm{d}\theta}=\frac125^{\frac{\theta}{2}}\ln5\\ \\ L=\int_0^2\sqrt{5^{\theta}+5^{\theta}\frac{\ln^25}{4}}\mathrm{d}\theta\\ \\ =\sqrt{1+\frac{\ln^25}{4}}\int_0^25^{\frac{\theta}{2}}\mathrm{d}\theta=2\sqrt{1+\frac{\ln^25}{4}}\left\lbrack\frac{5^{u}}{\ln5}\right\rbrack_0^1\\ \\ =\frac{4}{\ln5}\sqrt{4+\ln^25}}$$

# Review


$$L=\int_{\theta_1}^{\theta_2}\sqrt{r^2+\left(\frac{\mathrm{d} r}{\mathrm{d}\theta}\right)^2}\mathrm{d}\theta$$

## Q1
$$r=2e^{3\theta},-\dfrac{\pi}{2}\leq\theta\leq\dfrac{\pi}{2} \\
\\
L=\int_{-\frac{\pi}{2}}^{\frac{\pi}{2}}\sqrt{4e^{6\theta}+36e^{6\theta}}\mathrm{d}\theta=2\sqrt{10}\int_{-\frac{\pi}{2}}^{\frac{\pi}{2}}e^{3\theta}\mathrm{d}\theta \\
\\
=\left\lbrack\frac{2\sqrt{10}}{3}e^{3\theta}\right\rbrack_{-\frac{\pi}{2}}^{\frac{\pi}{2}}=\frac{2\sqrt{10}}{3}e^{\frac{3\pi}{2}}-\frac{2\sqrt{10}}{3}e^{-\frac{3\pi}{2}}
$$

## Q2
$$r=1-\sin\theta,0\leq\theta\leq\dfrac{\pi}{4} \\
\\
L=\int_0^{\frac{\pi}{4}}\sqrt{1-2\sin\theta+\sin^2\theta+\cos^2\theta}\mathrm{d}\theta=\int_0^{\frac{\pi}{4}}\sqrt{2-2\sin\theta}\mathrm{d}\theta \\
\\
L=\left\lbrack4\cos\left(\frac{\pi}{4}-\frac{\theta}{2}\right)\right\rbrack_0^{\frac{\pi}{4}}=
$$

## Q3
$$r=1+2\sin\theta,0\leq\theta\leq\pi \\
{\displaystyle{\int_0^{\pi}\sqrt{5+4\sin\theta}\,\textrm{d}\theta}}
$$
