**Examples of polynomials:**
$$x^3-5x+4$$$$x^4+4x^3+6x^2+4x+1$$$$(y+3)(y-5)-y^2-2y-15$$
A **polynomial** is an expression with only one variable.
The **degree** of a polynomial is its highest power.
In the polynomial $x^4+3x^3+6x^2+4x+1$, the **coefficient** of $x^3$ is $4$.
The **root** of a polynomial function is the value of the variable that makes the function zero - it is $a$ such that $f(a)=0$ 

## Polynomial division
#### Grid Method
1. Write two expressions for the area of the rectangle by first filling in the boxes with the equation, then filling the parts on the sides to complete the grid. 
   ![[Polynomial terms 1.excalidraw]]
2. Write the second expressions for the area of each of these rectangles.
   ![[Factorising a cubic.excalidraw]]

We can use this method for any polynomial.
![[Polynomial division by (x-3).excalidraw]]

### Remainder Theorem
$$f(x)=(x-a)Q(x)+R$$
$$(x-a)=\text{divisor}~~~ Q=\text{quotient}~~~ R=\text{Remainder}$$

What happens if we put $x=a$?
$$f(a)=(a-a)Q(a)+R$$
$$f(a)=R$$
If a polynomial is divided by $(x-a)$, then the remainder is $f(a)$.

### Examples:
1. Find an expression for: 
   $\underline{(x^3+9x^2+26x+30)\div(x+3)}$
   ![[Polynomial terms 2.excalidraw]]

## Factor theorem
If $(x-a)$ is a factor of $f(x)$ then the remainder when we divide by $(x-a)$ is zero.

If $(x-a)$ is a factor then $\color{blue}f(a)=0$.
If $f(a)=0$ then $\color{blue}(x-a)\text{ is a factor of }f(x)$.

### Examples:
1. Show that $(x+3)$ is a factor of $(x^3+9x^2+26x+24)$
   $f(-3)=(-3)^3+9(-3)^2+26(-3)+24$
   $~~~=-27+81-78+24$
   $~~~=0$
   $f(-3)=0 \therefore (x+3)$ is a factor of $f(x)$

2. Show that $(x+1)$ is a factor of
   $f(x)=(x^3+2x^2-5x-6)$ and fully factorise $f(x)$
   $f(-1)=(-1)^3+2(-1)^2-5(-1)-6$
   $~~~=-1+2+5-6$
   $~~~=0$
   $f(-1)=0 \therefore (x+1)$ is a factor of $f(x)$

## Factorising Polynomials

### Show that ... is a factor of ...
To show that something (e.g. $(x+1)$) is a factor, solve using the **grid method** and state that the **remainder** is **equal to 0**.
#### Examples:
1. Show that $\underline{(x+1)}$ is a factor of $x^3+2x^2-5x-6$ and factorise fully
   ![[Polynomial division with remainder.excalidraw]]
   $\text{remainder}=0 \therefore (x+1) \text{ is a factor}$

### Factorise fully
1. Factorise fully $3x^3-2x^2-19x-6$
   We are **not** given any factors therefore we have to 'test' for different values of $a$ such that $f(a)=0$.
   $f(1)=3(1)^3-2(1)^2-19(1)-6 = -24$ ❌

## Solving polynomial equations
1. One solution of $x^3+3x^2-16x+48=0$ is $x=3$.
   Find the other solutions.
   ![[Polynomial terms 3.excalidraw]]
   $(x-3)(x^2-16)$
   $x=3$ or $x^2=16$
  $x=3$ or $x=\pm \sqrt{16}$
  $\underline{x=3}$ or $\underline{x=\pm{4}}$ 

## Finding missing Coefficients
1. Find $k$ if $(x-3)$ is a factor of
   $f(x)=2x^3-9x^2+kx-3$
   ==🔴Root x=3==
   $f(3)=0$ since $(x=3)$ is a factor
   $f(3)=2(3)^3-9(3)^2+k(3)-3$
   $0=54-81+3k-3$
   $0=3k-30$
   $30=3k$
   $k=10$
2. Find $m$ and $n$ if $(x-1)$ and $(x+1)$ are factors of $2x^3+3x^2+mx+n$
   ==🔴Roots x=1, x=-1==
   $f(1)=2(1)^3+3(1)^2+m(1)+n$
   $0=2+3+m+n$
   $-5=m+n$
   
   $f(-1)=2(-1)^3+3(-1)^2+m(-1)+n$
   $0=-2+3-m+n$
   $-1=-m+n$
   
   Solve simultaneously:
   $-1=-m+n$
   $-5=m+n$
   
   $-6=2n$
   $n=-3$
   Substitute in:
   $-5=m-3$
   $m=-2$
---
- **Subject map:** [[Maths|Maths]]

## Past Paper Questions (exambank.scot)
### Polynomials
| Year | Question | Task | Marks | Worked answer |
| ---- | -------- | ---- | ----- | ------------- |
| 2026 | [2026 Paper 1 Q11a (i)](https://exambank.scot/higher-mathematics/question/modern_2026_p1_q11) | Polynomials | 2 | |
| 2026 | [2026 Paper 1 Q11b](https://exambank.scot/higher-mathematics/question/modern_2026_p1_q11) | Polynomials | 4 | |
| 2025 | [2025 Paper 1 Q7a](https://exambank.scot/higher-mathematics/question/modern_2025_p1_q7) | Polynomials | 2 | |
| 2025 | [2025 Paper 1 Q7b](https://exambank.scot/higher-mathematics/question/modern_2025_p1_q7) | Polynomials | 3 | |
| 2024 | [2024 Paper 1 Q10a](https://exambank.scot/higher-mathematics/question/modern_2024_p1_q10) | Polynomials | 2 | |
| 2024 | [2024 Paper 1 Q10b](https://exambank.scot/higher-mathematics/question/modern_2024_p1_q10) | Polynomials | 4 | |
| 2024 | [2024 Paper 2 Q13](https://exambank.scot/higher-mathematics/question/modern_2024_p2_q13) | Polynomials | 3 | |
| 2023 | [2023 Paper 1 Q10a](https://exambank.scot/higher-mathematics/question/modern_2023_p1_q10) | Polynomials | 2 | |
| 2023 | [2023 Paper 1 Q10b](https://exambank.scot/higher-mathematics/question/modern_2023_p1_q10) | Polynomials | 5 | |
| 2022 | [2022 Paper 1 Q13a (i)](https://exambank.scot/higher-mathematics/question/modern_2022_p1_q13) | Polynomials | 2 | |
| 2022 | [2022 Paper 1 Q13a (ii)](https://exambank.scot/higher-mathematics/question/modern_2022_p1_q13) | Polynomials | 3 | |
| 2021 | [2021 Paper 1 Q9a](https://exambank.scot/higher-mathematics/question/modern_2021_p1_q9) | Polynomials | 2 | |
| 2021 | [2021 Paper 1 Q10](https://exambank.scot/higher-mathematics/question/modern_2021_p1_q10) | Polynomials | 4 | |
| 2019 | [2019 Paper 2 Q10a](https://exambank.scot/higher-mathematics/question/modern_2019_p2_q10) | Polynomials | 2 | |
| 2019 | [2019 Paper 2 Q10b](https://exambank.scot/higher-mathematics/question/modern_2019_p2_q10) | Polynomials | 5 | |
