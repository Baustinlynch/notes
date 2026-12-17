Integration is the inverse of [[Differentiation]].
## Integrable form
Before integrating, we need to get the equation into **integrable form**
i.e. no roots, no variables in denominators, no un-expanded brackets.
### Examples:
1. $\int \frac{4}{x^3}dx=\int{4}x^{-3}dx$
   $\underline{=\frac{4x^{-2}}{-2}+c}$
   $\underline{=-2x^{-2}+c}$
   $\underline{=-\frac{2}{x^2}+c}$
2. $\int \frac{dx}{x^7}=\int \frac{1}{x^7}dx$
   $=\int x^{-7}dx$
   $\underline{=\frac{x^{-6}}{-6}+c}$
   $\underline{=-\frac{1}{6x^6}+c}$
3. $\int \sqrt[3]{ x }~dx=\int x^\frac 13dx$
   $\underline{=\frac{x^{\frac{4}{3}}}{\frac 43}+c}$
   $\underline{=\frac{3}{4}x^{\frac{4}{3}}+c}$
4. $\int\frac{t^2+2}{\sqrt{ t }}dt=\int\left( \frac{t^2}{t^{\frac 12}}+\frac{2}{t^{\frac 12}} \right)dt$
   $=\int (t^{\frac 32}+2t^{-\frac 12})dt$
   $=\frac{t^{\frac 52}}{\frac{5}{2}}+\frac{2t^{\frac 12}}{\frac 12}+c$
   $=\frac{2t^{\frac 52}}{5}+4t^{\frac 12}$
5. $\int\frac{(x-5)(x+5)}{x^2}dx=\int\frac{x^2-25}{x^2}dx$
   $=\int\left( \frac{x^2}{x^2}-\frac{25}{x^2} \right)dx$
   $=\int(1-25x^{-2})dx$
   $\underline{=x-\frac{25}{-1}x^{-1}+c}$
   $=x+\frac{25}{x}+c$

## Basic integration
To integrate with respect to $x$:
![[Integration of ax^n.excalidraw|520]]
**Steps:**
- ==🔴Increase power== by 1,
- ==🔵divide== by new power
- add "==🟢constant of integration=="

### Examples:
1. 
	1. Integrate $x^6$ with respect to $x$
	   $\int x^6dx\underline{=\frac{x^7}{7}+c}$
	2. Integrate $4x^5$ with respect to $x$
	   $\int4x^5dx\underline{=\frac{4x^6}{6}+c}$
	   $\underline{=\frac{2x^6}{3}+c}$
	3. Find $\int x^{-2}dx$
	   $\int x^{-2}dx\underline{=\frac{x^{-1}}{-1}+c}$
	   $=-\frac{1}{x}+c$

## Integrating multiple terms
When integrating multiple terms, integrate each one individually.
Find$\int\left( \frac{1}{2}x^3-3x^{-\frac12 }+6\right)dx$
$\underline{=\frac{1}{2}\times \frac{x^4}{4}-3\times \frac{x^{\frac12}}{\frac{1}{2}}+6x+c}$
$\underline{=\frac{x^4}{8}-6x^{\frac12}+6x+c}$

## Definite integrals
![[Definite and indefinite integral.excalidraw|676]]
### Examples:
1. Evaluate $\int^4_{1}3x~dx$
   $=\left[ \frac{3x^2}{2} \right]^4_{1}$
   $=\frac{3}{2}(4)^2-\frac{3}{2}(1)^2$
   $=24-\frac{3}{2}$
   $=\frac{48}{2}-\frac{3}{2}$
   $\underline{=\frac{45}{2}}$
2. Evaluate $\int^3_{-1}(4x-3)~dx$
   $=[2x^2-3x]^3_{-1}$
   $=(2(3)^2-3(3))-(2(-1)^2-3(-1))$
   $=(18-9)-(2+3)$
   $\underline{=4}$

## Integrating $(ax+b)^n$
$$\int(ax+b)^ndx=\frac{1}{a(n+1)}(ax+b)^{n+1}+c$$
$n \neq -1$
### Examples:
1. $\int(5x+4)^3dx=\frac{1}{5\times{4}}(5x+4)^4+c$

## Integration of sinx and cosx
$$\int \sin x~dx=-\cos x+c$$
$$\int \cos x~dx=\sin x+c$$
==🔴This **is** on the formula list==
### Examples
1. Find $\int 7\sin x~dx=\color{blue}7\int \sin x~dx$
   $=\color{blue}-7\cos x+c$
2. Find $\int\left( 8\cos y-5\sin y+\frac{6}{y^3} \right)~dy=\color{blue}\int(8\cos y-5\sin y+6y^{-3})~dy$
   $\color{blue}=8\sin y+5\cos y+\frac{6}{-2}$


---
- **Subject map:** [[Maths|Maths]]

## Past Paper Questions (exambank.scot)
### Integrating
| Year | Question | Task | Marks | Worked answer |
| ---- | -------- | ---- | ----- | ------------- |
| 2026 | [2026 Paper 1 Q2](https://exambank.scot/higher-mathematics/question/modern_2026_p1_q2) | Integrating | 4 | |
| 2025 | [2025 Paper 1 Q3](https://exambank.scot/higher-mathematics/question/modern_2025_p1_q3) | Integrating | 4 | |
| 2025 | [2025 Paper 2 Q7](https://exambank.scot/higher-mathematics/question/modern_2025_p2_q7) | Integrating | 2 | |
| 2023 | [2023 Paper 1 Q6](https://exambank.scot/higher-mathematics/question/modern_2023_p1_q6) | Integrating | 4 | |
| 2023 | [2023 Paper 2 Q3](https://exambank.scot/higher-mathematics/question/modern_2023_p2_q3) | Integrating | 2 | |
| 2021 | [2021 Paper 1 Q7](https://exambank.scot/higher-mathematics/question/modern_2021_p1_q7) | Integrating | 2 | |
| 2021 | [2021 Paper 2 Q2](https://exambank.scot/higher-mathematics/question/modern_2021_p2_q2) | Integrating | 3 | |
| 2019 | [2019 Paper 1 Q17b](https://exambank.scot/higher-mathematics/question/modern_2019_p1_q17) | Integrating | 2 | |
| 2019 | [2019 Paper 2 Q2](https://exambank.scot/higher-mathematics/question/modern_2019_p2_q2) | Integrating | 4 | |
| 2017 | [2017 Paper 1 Q13](https://exambank.scot/higher-mathematics/question/modern_2017_p1_q13) | Integrating | 4 | |
| 2016 | [2016 Paper 1 Q5](https://exambank.scot/higher-mathematics/question/modern_2016_p1_q5) | Integrating | 2 | |
| 2016 | [2016 Paper 2 Q10b](https://exambank.scot/higher-mathematics/question/modern_2016_p2_q10) | Integrating | 1 | |
| 2015 | [2015 Paper 2 Q7a](https://exambank.scot/higher-mathematics/question/modern_2015_p2_q7) | Integrating | 2 | |
| 2015 | [2015 Paper 2 Q7c](https://exambank.scot/higher-mathematics/question/modern_2015_p2_q7) | Integrating | 2 | |

### Definite integrals
| Year | Question | Task | Marks | Worked answer |
| ---- | -------- | ---- | ----- | ------------- |
| 2026 | [2026 Paper 1 Q10](https://exambank.scot/higher-mathematics/question/modern_2026_p1_q10) | Definite integrals | 4 | |
| 2024 | [2024 Paper 2 Q5](https://exambank.scot/higher-mathematics/question/modern_2024_p2_q5) | Definite integrals | 3 | |
| 2023 | [2023 Paper 1 Q11a](https://exambank.scot/higher-mathematics/question/modern_2023_p1_q11) | Definite integrals | 3 | |
| 2023 | [2023 Paper 1 Q11b](https://exambank.scot/higher-mathematics/question/modern_2023_p1_q11) | Definite integrals | 1 | |
| 2022 | [2022 Paper 1 Q6](https://exambank.scot/higher-mathematics/question/modern_2022_p1_q6) | Definite integrals | 4 | |
| 2019 | [2019 Paper 1 Q11](https://exambank.scot/higher-mathematics/question/modern_2019_p1_q11) | Definite integrals | 4 | |
| 2018 | [2018 Paper 1 Q14](https://exambank.scot/higher-mathematics/question/modern_2018_p1_q14) | Definite integrals | 5 | |
| 2015 | [2015 Paper 1 Q12](https://exambank.scot/higher-mathematics/question/modern_2015_p1_q12) | Definite integrals | 2 | |

### Areas by integration
| Year | Question | Task | Marks | Worked answer |
| ---- | -------- | ---- | ----- | ------------- |
| 2026 | [2026 Paper 2 Q7](https://exambank.scot/higher-mathematics/question/modern_2026_p2_q7) | Areas by integration | 4 | |
| 2025 | [2025 Paper 2 Q3](https://exambank.scot/higher-mathematics/question/modern_2025_p2_q3) | Areas by integration | 4 | |
| 2024 | [2024 Paper 2 Q7](https://exambank.scot/higher-mathematics/question/modern_2024_p2_q7) | Areas by integration | 5 | |
| 2023 | [2023 Paper 2 Q8](https://exambank.scot/higher-mathematics/question/modern_2023_p2_q8) | Areas by integration | 5 | |
| 2022 | [2022 Paper 2 Q4a](https://exambank.scot/higher-mathematics/question/modern_2022_p2_q4) | Areas by integration | 4 | |
| 2022 | [2022 Paper 2 Q4b](https://exambank.scot/higher-mathematics/question/modern_2022_p2_q4) | Areas by integration | 3 | |
| 2021 | [2021 Paper 1 Q9b](https://exambank.scot/higher-mathematics/question/modern_2021_p1_q9) | Areas by integration | 5 | |
| 2021 | [2021 Paper 2 Q6b](https://exambank.scot/higher-mathematics/question/modern_2021_p2_q6) | Areas by integration | 4 | |
| 2019 | [2019 Paper 1 Q8a](https://exambank.scot/higher-mathematics/question/modern_2019_p1_q8) | Areas by integration | 1 | |
| 2019 | [2019 Paper 1 Q8b](https://exambank.scot/higher-mathematics/question/modern_2019_p1_q8) | Areas by integration | 3 | |
| 2018 | [2018 Paper 2 Q1](https://exambank.scot/higher-mathematics/question/modern_2018_p2_q1) | Areas by integration | 4 | |
| 2017 | [2017 Paper 1 Q10a](https://exambank.scot/higher-mathematics/question/modern_2017_p1_q10) | Areas by integration | 5 | |
| 2017 | [2017 Paper 1 Q10b](https://exambank.scot/higher-mathematics/question/modern_2017_p1_q10) | Areas by integration | 4 | |
| 2016 | [2016 Paper 2 Q3b (ii)](https://exambank.scot/higher-mathematics/question/modern_2016_p2_q3) | Areas by integration | 4 | |
| 2015 | [2015 Paper 2 Q4b](https://exambank.scot/higher-mathematics/question/modern_2015_p2_q4) | Areas by integration | 7 | |

### Differential equations
| Year | Question | Task | Marks | Worked answer |
| ---- | -------- | ---- | ----- | ------------- |
| 2025 | [2025 Paper 1 Q12](https://exambank.scot/higher-mathematics/question/modern_2025_p1_q12) | Differential equations | 4 | |
| 2023 | [2023 Paper 2 Q12](https://exambank.scot/higher-mathematics/question/modern_2023_p2_q12) | Differential equations | 4 | |
| 2022 | [2022 Paper 2 Q6](https://exambank.scot/higher-mathematics/question/modern_2022_p2_q6) | Differential equations | 5 | |
| 2021 | [2021 Paper 2 Q10b](https://exambank.scot/higher-mathematics/question/modern_2021_p2_q10) | Differential equations | 4 | |
| 2019 | [2019 Paper 2 Q13](https://exambank.scot/higher-mathematics/question/modern_2019_p2_q13) | Differential equations | 5 | |
| 2018 | [2018 Paper 1 Q10](https://exambank.scot/higher-mathematics/question/modern_2018_p1_q10) | Differential equations | 4 | |
| 2016 | [2016 Paper 2 Q9](https://exambank.scot/higher-mathematics/question/modern_2016_p2_q9) | Differential equations | 4 | |
| 2015 | [2015 Paper 1 Q15](https://exambank.scot/higher-mathematics/question/modern_2015_p1_q15) | Differential equations | 6 | |
