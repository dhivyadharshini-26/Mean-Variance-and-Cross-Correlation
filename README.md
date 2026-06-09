
# EXPT NO. 8 - Mean and Variance Simulation Using Scilab

## Aim

To write a Scilab program for calculating the mean, variance, and cross correlation of a signal and verify the output.

## Requirements

- Scilab
- Computer/Laptop

## Algorithm

1. Define the function.
2. Compute the mean using integration.
3. Compute the second moment E[X²].
4. Calculate variance using:

   Var(X) = E[X²] - (E[X])²

5. Define a sample sequence.
6. Calculate cross correlation.
7. Display the results.
8. Plot the correlation graph.

## Program

```scilab
function X=f(x),
z=2*(2-x)^2,
X=x*z
endfunction 
a=0;
b=1;
EX=intg(a,b,f); 
function Y=c(y)
z=2*(2-y)^2,
Y=y*z
endfunction 
EY=intg(a,b,c);
disp(EX,"i)Mean of X =") 
disp(EY," Mean of Y =")
function X=g(x),
z=2*(2-x)^2,
X=x^2*z
endfunction 
a=0;
b=1;
EX2=intg(a,b,g); 
function Y=h(y)
z=2*(2-y)^2,
Y=y^2*z
endfunction 
EY2=intg(a,b,h);
vX2=EX2-(EX)^2;
vY2=EY2-(EY)^2; 
disp(vX2,"ii)Variance of X"); 
disp(vY2," Variance of Y");
x= input("type in the reference sequence="); 
y= input("type in the second sequence="); 
n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3('gnn',r);
````
## Tabulation 

<img width="655" height="1016" alt="image" src="https://github.com/user-attachments/assets/07f1a363-b794-41db-8651-8267b112b51d" />

<img width="699" height="700" alt="WhatsApp Image 2026-06-09 at 8 13 09 PM" src="https://github.com/user-attachments/assets/3af9458f-b18d-44af-b903-36ef282c7990" />

<img width="771" height="1209" alt="image" src="https://github.com/user-attachments/assets/bf61256e-2c8d-4194-a181-9e0813f21b4d" />

## Calculation 

1.Mean of X=1.8333
 

2.Variance of X:-2.294
  

Cross correlation
Type in the reference sequence =[1 2 3 4 5 6 7 8] 

Type in the second sequence = [2 1 3 5 6 3 5 9]

## Output

<img width="1918" height="1197" alt="image" src="https://github.com/user-attachments/assets/6c5868c6-ea21-4e75-bfa8-71042bc907b4" />

## Result

The mean, variance, and cross correlation were successfully computed and verified using Scilab.

```
```
