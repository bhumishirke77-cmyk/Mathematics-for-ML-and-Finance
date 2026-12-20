INTODUCTION TO DERIVATIVES

1.PHYSICAL INTERPRETATION

A derivative represents the instantaneous rate of change of one variable with respect to another.
For a function (y=f(x)), it describes how the output (y) changes when the input (x) changes.

2.GEOMETRIC INTERPRETATION OF DERIVATIVES

The derivative represents the slope of the tangent line to a curve at a particular point.
 Its slope is:

m_{\text{tangent}}=f'(x_0)
 
## Tangent Line
  A tangent line represents the limiting position of the secant line as the second point approaches the first point.
Its slope gives the derivative at the point.

Understanding the Concept:

Consider the function:
  y is a function of x
  Let the initial input x_0
  The x =x_0+h 
  m=slope of the line
  
  y-y_0=m(x-x_0) is the point slope form of straight line.
  The tangent line passes through the curve at the quadrant with  point where tangent and curve touch there P =(x_0,y_0)
  and slope become m=f'(x_0) (means first derivative)
  
  \
  f'(x_0) gives the slope of tangent at particular point.
  As another Line Q going through curve 
         Tangent Line=Limit of secant line PQ as Q->P (P is fixed, Q may vary)
         
        m_secant=f(x_0+h)-f(x_0)/h
         
Q slowly moves towards P at that time secant line limiting position is tangent line. 

## SECANT LINE:
     * P is fixed pt
     *Q is moving pt
     *P and Q joining line is secant line.
     *Q position change then secant line slope will also change.

the input changes by the amount(h).

                     f'(x_0)=lim_{h->0} f(x_0+h)-f(x_0)/h 
Ex: As P-coordinate(2,4)  means P(x_0,y_0)
and secant line Q->x_0=5
h=x_Q-x_P =5-2=3
h=3
Then total of y-coordinate 
x_0+h=2+3=5 
This ratio represents the average rate of change over the interval.

The tangent having P and Q point creating right-angled triangle the P point are fixed and Q will move towards the P 
the horizontal axis is denoted as Δ x and vertical line shows the function Δ f.

       m=lim{Δta x->0} Δ f/Δta x

here m=slope of the tangent line
lim=limit
Δ x= changes in the x-cordinate.
Δ f= changes in the function O/P meaning change in Y.

Δ x tells us how far Q is horizontally from P
Δ f tells us how far Q is vertically from P.

As Δ x approaches 0 , the secant line approaches tangent line.
  Suppose, x_0=2
  x_0=x_0+Δ x (2+1=3)
  Δ x       Q position
  1           3
  0.5         2.5
  0.001       2.001

As the Δ x moving towards 0 the position of Q horizontally coming towards 2 which is point of P means x_0.
we are changing x but y was getting changed automatically because y=f(x) and f(x)=x^2.

"Limiting the Slope of the secant becomes the slope of the tangent."

## 3.DERIVATIVE OF FIRST PRINCIPLE

Different mathematical notations represent the same derivative:

f(x) =x_n where n=1,2,3...

d/dx x_n =? 

Solution: Δ f/Δ x =(x+Δ x)_n - x_n / Δ x { where Δ x moves and x is fixed}

 Binomial Theorem: 
 
         (x*Δ x)_n = (x+Δ x)......(x+Δ x)=x_n+n*x_n-1*Δ x + junk (BIG O Notation 

 Δ f /Δ x =n x+n-1+O(Δ x)
 limit tends of Δ x->0 
   therefore,
   
            d/dx x_n=n x^n-1
            
 The derivate of notation is d/dx x_n=n x^n-1.

PRACTICE AND FURTHER STUDY:

Review the geometric and physical interpretations of derivatives.

Solve selected MIT 18.01 exercises.

Practise deriving derivatives using first principles.

Continue with the Chain Rule in the next lecture.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

Learning Source:  MIT OpenCourseWare — 18.01 Single Variable Calculus.

  

