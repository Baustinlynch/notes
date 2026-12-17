## General Equation of a Circle
$$x^2+y^2+2gx+2fy+c=0$$
$$\text{Centre}(-g,-f)~~r=\sqrt{g^2+f^2-c}$$
### Examples
1. Find the centre and radius of each of these circles:
    a) $x^2+y^2-14x+6y\color{red}-6\color{black}=0$
    $\color{red}c=-6$
    **Centre:**$(-g,-f)$
    $2g=-14$
    $g=-7$
    $2f=6$
    $f=3$
    $\text{Centre=}(7,-3)$
    **Radius:**
    $r=\sqrt{ g^2+f^2-c }$
    $r=\sqrt{ (-7)^2+3^2-(-6) }$
    $r=\sqrt{ 49+9+6 }$
    $r=\sqrt{ 64 }$
    $\underline{r=8}$
    
## Equation of a Circle, centre (a,b), radius r
$P(x,y)$ is any point on the circumference of the circle, with centre $C(a,b)$ and radius length $r$

![[https://cdn.hackclub.com/01a25b13-c2f5-7a26-8fd5-c25e775c312c/Pasted%20image%2020261204091203.png|275]]
$$(x-a)^2+(y-b)^2=r^2$$
==🔴Is on formula sheet :3==
### Examples:
1. State the equation of the circle, centre (3,-5) with radius of length 6.
   $(x-3)^2+(y+5)^2=6^2$
   $(x-3)^2+(y+5)^2=36$
2. Write down the centre and radius of the circle.
   $(x-5)^2+y^2=49$
   Centre $(5,0)$, radius = $7$
3. Find the equation of the circle which has $P(2,10)$ and $Q(4,6)$ as the endpoints of  its diameter.
   **Midpoint of PQ**
   $(\frac{2+4}2,\frac{10-6}2)=(3,2)$
   **Radius**
   $r^2=(3-2)^2+(2-10)^2$
   $r^2=1^2+(-8)^2$
   $r^2=1+64$
   $r=\sqrt{ 65 }$
   $(x-3)^2+(y-2)^2=65$

## Intersection of a line and a circle
![[Circle intersections.excalidraw|692]]
### Example:
1. Find the points of intersection of the line $y=x+1$ and the circle $x^2+y^2=5$
   Substitute $x+1$ for $y$ into the equation of the circle:
   $x^2+(x+1)^2=5$
   $x^2+x^2+2x+1=5$
   $2x^2+2x-4=0$
   Remove common factor:
   $2(x^2+x-2)=0$
   Factorise:
   $2(x+2)(x-1)=0$
   Extract solutions:
   $x=-2$, $x=1$
   **Sub into line equation:**
%% col-start %%

%% col-break:b:primary %%

$y=-2+1$
$y=-1$
$(-2,-1)$

%% col-break:b:primary %%

$y=1+1$
$y=2$
$(1,2)$

%% col-end %%
## Tangents to a circle
A tangent to a circle has <u>one point of contact</u>
There are two ways to show this.
- Find the single POC
- Show that the discriminant of the quadratic form from the the circle and the line is zero
### Example:
Show that the line $y=3x+10$ is a tangent to the circle $x^2+y^2-8x-4y-20=0$
**Sub in $y$:**
$x^2+(3x+10)^2-8x-4(3x+10)-20=0$
$x^2+9x^2+60x+100-8x-12x-40-20=0$
$10x^2+40x+40=0$
$10(x^2+4x+4)=0$
**==🟠There are two valid methods. Choose depending on the question.==**
%% col-start %%

%% col-break:b:primary %%

==🟠Discriminant==
$b^2-4ac=4^2-4(1)(4)$
$=0$
$\to$ Equal roots
$\to$ Single point of contact
$\therefore$ Line is a tangent

%% col-break:b:primary %%

==🟠Find POC==
$10(x+2)(x+2)=0$
$x=-2$
$\to$ Single point of contact
$\therefore$ Line is a tangent

%% col-end %%
## Equation of a Tangent to a Circle
![[Circle centre (s,t).excalidraw|644]]
A tangent makes a right angle with the radius at the point of contact so:
$$m_{\tan}\times m_{rad}=-1$$
Then we can find the equation of the tangent using:
$$y-t=m_{\tan}(x-s)$$
### Example:
Find the equation of the tangent to the circle $x^2+y^2\color{yellow} -4\color{black}x+\color{green}6\color{black}y-4=0$ at the point (3,1) ==🔴(a,b)==.
![[Circle equation.excalidraw]]
$\color{yellow}2g\color{black}=-4$
$g=-2$
$\color{green}2f\color{black}=6$
$f=3$

**Centre=**
$=(-g,f)$
$=(2,-3)$

**Gradient of radius**:
(2,-3) (3,1)
$(x_{1},y_{2}) (x_{2},y_{2})$
$M=\frac{1-(-3)}{3-2}$
$M=4$

**Gradient of tangent**
$=-\frac{1}{4}$
$\color{green}(m_{rad}\times M_{\tan}=-1)$

**Equation of tangent**
$y-b=M(x-a)$
$y-1=-\frac{1}{4}(x-3)$
$y-1=-\frac{1}{4}x+\frac{3}{4}$
$y=-\frac{1}{4}x+\frac{7}{4}$ or $4y=-x+7$

## Intersecting circles
### Example:
1. Determine how, if at all, the following circles intersect:
   - $x^2+y^2-8x+6y-11=0$
   - $x^2+y^2+4x-10y+4=0$
![[Two circles intersection.excalidraw|692]]

Determine how, if at all the following circles intersect:
- $x^2+y^2-2x-4y-4=0$
- $(x-4)^2+(y-6)^2=4$

## Past Paper Questions (exambank.scot)
### Circles
| Year | Question | Task | Marks | Worked answer |
| ---- | -------- | ---- | ----- | ------------- |
| 2026 | [2026 Paper 1 Q3](https://exambank.scot/higher-mathematics/question/modern_2026_p1_q3) | Circles | 4 | |
| 2026 | [2026 Paper 2 Q4](https://exambank.scot/higher-mathematics/question/modern_2026_p2_q4) | Circles | 2 | |
| 2025 | [2025 Paper 1 Q9](https://exambank.scot/higher-mathematics/question/modern_2025_p1_q9) | Circles | 4 | |
| 2025 | [2025 Paper 2 Q14a](https://exambank.scot/higher-mathematics/question/modern_2025_p2_q14) | Circles | 2 | |
| 2025 | [2025 Paper 2 Q14b](https://exambank.scot/higher-mathematics/question/modern_2025_p2_q14) | Circles | 2 | |
| 2025 | [2025 Paper 2 Q14c](https://exambank.scot/higher-mathematics/question/modern_2025_p2_q14) | Circles | 3 | |
| 2024 | [2024 Paper 1 Q7](https://exambank.scot/higher-mathematics/question/modern_2024_p1_q7) | Circles | 4 | |
| 2024 | [2024 Paper 1 Q13b](https://exambank.scot/higher-mathematics/question/modern_2024_p1_q13) | Circles | 4 | |
| 2024 | [2024 Paper 2 Q10a](https://exambank.scot/higher-mathematics/question/modern_2024_p2_q10) | Circles | 2 | |
| 2024 | [2024 Paper 2 Q10b](https://exambank.scot/higher-mathematics/question/modern_2024_p2_q10) | Circles | 2 | |
| 2023 | [2023 Paper 2 Q11a](https://exambank.scot/higher-mathematics/question/modern_2023_p2_q11) | Circles | 3 | |
| 2023 | [2023 Paper 2 Q11b](https://exambank.scot/higher-mathematics/question/modern_2023_p2_q11) | Circles | 3 | |
| 2023 | [2023 Paper 2 Q15](https://exambank.scot/higher-mathematics/question/modern_2023_p2_q15) | Circles | 4 | |
| 2022 | [2022 Paper 1 Q14a (i)](https://exambank.scot/higher-mathematics/question/modern_2022_p1_q14) | Circles | 2 | |
| 2022 | [2022 Paper 1 Q14a (ii)](https://exambank.scot/higher-mathematics/question/modern_2022_p1_q14) | Circles | 2 | |
