# Euler's Method for Ordinary Differential Equations

Group Members:
* Tiffany Rodriguez
* Anthony Raphael
* Xavier Baquero-Iglesias

## 1. Abstract

This project is a Python program that implements Euler’s Method to numerically solve ordinary differential equations (ODEs). The program hosts a web application that takes a first-order ODE, an initial condition, step size, and a final point as inputs. The UI is able to render input ODEs in LaTeX, increasing ease-of-use and opening the program to users without knowledge of SymPy’s syntax. Using SymPy, the ODE is parsed and converted into a numerical function. NumPy is used to efficiently iterate through Euler’s approximation process, and iterations are stored as nodes in a LinkedList structure. The program outputs a table of computed values and a graphical comparison of the approximation and numerical solution using Matplotlib. This implementation aims to provide an easy-to-use and flexible approach for approximating solutions to differential equations in a variety of applications, including science and engineering, especially for users with little software engineering experience.

## 2. Introduction

This project was motivated by a desire to create an accessible interface for computational analysis of ODEs using Euler’s Method. It provides a method of obtaining approximations to first order equations in situations where an explicit analytical solution may not exist. This program would be useful to STEM professionals in fields that regularly deal with first-order ODEs, such as the many branches of engineering, and that have a need for a program to evaluate their mathematical models.


## 3. Background

The program utilizes Euler’s method to approximate solutions to a first order differential equation with given initial conditions.
The numerical procedure for Euler’s method is as follows:
Given a first order differential equation and an initial condition, the tangent slope of the curve at the initial point can be computed. Moving along the tangent line by a small step gives an approximated point close to the solution curve, at which the tangent slope can again be found. This process is repeated until the desired point is reached.  
For example, consider the differential equation $f'(x) = \frac{1}{2 \sqrt{x}}$. If we are given that $f(1)=1$, then we calculate the slope of the solution $f(x)$ at $x=1$ to be

$$m_0=f'\left(1\right)=\frac{1}{2}$$

The tangent line at $x=1$ is then

$$y_0=12x+12$$

Moving along the tangent line with a step size of $h=0.5$ yields the point

$$y_1=12(1.5)+12=1.25$$

This is an approximation of the solution curve at $x=1.5$, or $f(1.5) \approx 1.25$. Repeating the previous steps yields:

$$m_1=f'(1.5)=0.408$$

$$y_1=0.408x+0.638$$

$$y_2=0.408(2)+0.638=1.454$$

So $f(2) \approx 1.454$. The process can be generalized into the equation 

$$y_{n+1}=y_n+f'(x_n)h$$

Repeating this process indefinitely will yield solution curve approximations of any first-order differential equation. Smaller step sizes lower the error of the approximation but increase the number of necessary repetitions. For more accurate approximations, the brute-force power of computational technology is required; thousands of these calculations can be completed within a minute by an optimized Python program, so step sizes on the order of thousandths of a unit can be used for extreme accuracy.


## 4. Methodology
### 4.1 Computational Tools

* NumPy - package for dealing with numerical math. Useful for numerically evaluating expressions.
* SymPy - package for dealing with symbolic math. Useful for converting string expressions into mathematical expressions.
* SciPy - using to find the analytical solution, if possible, using ‘solve_ivp()’.
* matplotlib - used to create visualization of numerical vs. analytical solution.
* Flask - used to create a front-end/UI for the program.

### 4.2 Workflow

![workflow](https://github.com/user-attachments/assets/aa455896-cb59-480e-ab7d-01b26d445a40)


### 4.3 Algorithms

The pseudocode for our Euler’s method algorithm is:
1. Gather necessary input: f’(x), y_0, x_0, h, and x_f
2. Find number of repetitions: n = (x_f ⎼ x_0) / h
3. Round n up to next integer if needed
4. Parse the input for f’(x) into a SymPy expression
5. While current repetition < n:
   - if current repetition == 0:
       - x_i = x0
       - y_i = y0
6. y_n = y_i + h * f’(x).subs(x, x0)
7. x_n = x_0 + h
8. Print current repetition, y_1, x_1
9. y_0 = y_1
10. x_0 = x_1

Important note: 
The initial program used SymPy’s parse_expr function to convert the differential equation, which was input as a string via terminal, into an expression type suitable for symbolic calculations with SymPy and SciPy. When the web-based frontend was implemented, parse_expr was replaced with parse_latex, as the input differential equation is now typed in $\LaTeX$ syntax and must be parsed differently than a standard string expression.

## 6. Discussion 
Given a first-order differential equation and various other inputs, the EMODE program can successfully produce a table of values for both the numerical and analytical solution (if one exists). It works well, as the program is able to translate string inputs into mathematical expressions. However, implementing this feature took a fair amount of trial and error. In general, the numerical solutions become more accurate when the step size is reduced. However, the absolute and relative errors tend to become larger as the program iterates away from the initial condition. This behavior is also expected when computing Euler’s Method by hand.

## 7. Conclusion
Being able to calculate numerical solutions is extremely important in real-life scenarios, especially in engineering contexts. Having a user-friendly application such as ours is good for end users, who may not have the time to make all of the computations by hand. Additionally, doing everything manually on paper may result in mathematical errors, which is not the case when solving differential equations using our program. 

Developing this project helped improve our skills in various areas. For example, we became more familiar with the various packages available for Python, including SymPy and Flask. Additionally, we sharpened our project management skills, as the code base was developed dynamically between the three of us. In order to organize everything, we used GitHub, which contains a repository for the source code, in addition to update history and other features. 

In the future, we could expand the program to include other methods of numerically solving differential equations, such as Runge-Kutta methods. We would also like to reimplement the solution and approximation curve graphing feature that was removed when the frontend was added. Incorporating an interactive version into the web UI that allows for dynamic scaling and individual point differentiation on mouseover (i.e. similar to Desmos) would be the next step in the development of EMODE.

## 8. Code Appendix
Demonstration video: https://drive.google.com/file/d/1OSejPT2Me1NkV6ReV2Q_SDGX3mlYz4Gj/view?resourcekey

## 9. References

“A Computer Science Portal for Geeks.” GeeksforGeeks, www.geeksforgeeks.org/. Accessed 31 Mar. 2025.

“Pauls Online Math Notes.” Pauls Online Math Notes, tutorial.math.lamar.edu/. Accessed 01 Apr. 2025.

SymPy 1.14.0 Documentation. https://docs.sympy.org/latest/index.html. Accessed 30 Apr. 2025.

Zill, Dennis G. A First Course in Differential Equations with Modeling Applications. Cengage Learning, 2018. Accessed 1 Apr. 2025.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0c3d71cc-7fff-41a0-0dd4-e66bfa74e02d"><div dir="ltr" style="margin-left:-39.75pt;" align="left">
EMODE Solution Approximation Data and Graphs
--
Example | Data Table | Solution and Approximation Graphs
  |   |  
  |   |  
  |   |  
  |   |  

</div></b><!--EndFragment-->
</body>
</html>
