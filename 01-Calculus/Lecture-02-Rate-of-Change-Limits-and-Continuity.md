LECTURE NO: 02 RATE OF CHANGE,LIMITS AND CONTINUITY.

1.Rate of change:
The derivative represents the rate at which one variable changes with respect to another variable.

AVERAGE RATE OF CHANGE

The average rate of change measures the change in the dependent variable relative to the change in the independent variable over an interval.
The average change --> Instantenous change 
Ex: q=charge, dq/dt=current

LIMITS AND CONTINUITY

1.Easy limits :   

     limit{x->4} x+3/x^2+1 =7/17


2.Derivatives are always harder: 
 limit{h-->0} f(x_0+x)-f(x_0)/x-x_0 

3.One-Sided Limits: 

A function can approach a particular point from either the left or the right.

f(x)={x+1 x>0;
     -x+2 x<0}

      limit x->0^+ x+1=1
     
     limti x->0^- -x+2=2

     Since the two limits are unequal, the two-sided limit does not exist.

4.Types of Continuity:
A function is discontinuous at a point if it fails the conditions of continuity there.
4a. Jump continuity: 

Occurs when the left-hand and right-hand limits exist but are unequal.
4b.Removeable Discontinuity:
Occurs when the left-hand and right-hand limits are equal and finite, but the function is either undefined at that point or its actual value differs from the limit.
The discontinuity can be removed by defining the function appropriately at that point.

ex: 
 g(x)=sinx/x and h(x) =1-cosx/x ; g(0) is undefined 

 g(0)=sinx/x=0 =1 means at g(0)=1 now function is defining
 h(0)=1-cosx/x=0 means at h(0)=0 the fraction is continuous at zero.


#LECTURE NO: 02 RATE OF CHANGE,LIMITS AND CONTINUITY.

1.Rate of change:
The derivative represents the rate at which one variable changes with respect to another variable.

AVERAGE RATE OF CHANGE

The average rate of change measures the change in the dependent variable relative to the change in the independent variable over an interval.
The average change --> Instantenous change 
Ex: q=charge, dq/dt=current

LIMITS AND CONTINUITY

1.Easy limits :   

     limit{x->4} x+3/x^2+1 =7/17


2.Derivatives are always harder: 
 limit{h-->x_0} f(x_0+x)-f(x_0)/x-x_0 

3.One-Sided Limits: 

A function can approach a particular point from either the left or the right.

f(x)={x+1 x>0;
     -x+2 x<0}

      limit x->0^+ x+1=1
     
     limti x->0^- -x+2=2

     Since the two limits are unequal, the two-sided limit does not exist.

4.Types of Continuity:
A function is discontinuous at a point if it fails the conditions of continuity there.
4a. Jump continuity: 

Occurs when the left-hand and right-hand limits exist but are unequal.
4b.Removeable Discontinuity:

Occurs when the left-hand and right-hand limits are equal and finite, but the function is either undefined at that point or its actual value differs from the limit.
The discontinuity can be removed by defining the function appropriately at that point.

ex: 
 g(x)=sinx/x and h(x) =1-cosx/x ; g(0) is undefined 

    g(0)=sinx/x=0 =1 means at g(0)=1 the fraction is continuos at zero.
    h(0)=1-cosx/x=0 means at h(0)=0 the fraction is continuous at zero.

# the original functions are undefined at zero. We assign new values to remove the discontinuity.
 4c.Infinite Discontinuity:
 Occurs when function becomes unbounded near the point.

     lim{x->0} 1/x

     lim{x->0^+} 1/x= infinite.
 
     lim{x->0^-} 1/x= negative infinity.

 4d.Oscillating disContinuity:
 
 Occurs when a function oscillates indefinitely near a point and does not approach a single limit.
 
     y=sin1/x
  as x->0 the function moves b/w 1 and -1 which moves in back and forth direction 
  therefore, Limit doesn't exists.

5.IMPORTANT THEOREM : DIFFERNETIABLITLY IMPLIES CONTINUITY

"If f is differnetiatable at x_0 then f is continuous at x_0.

    limit{x->x_0} f(x)-f(x_0)=0

    lim{x->x_0} f(x)-f(x_0)/x-x_0 * (x-x_0)

    lim{x->x_0}[f(x)-f(x_0) =f'(x_0)*0=0

    (lim{x->0} x-x_0=0)

1. First, we take the derivative using the first-principle definition of differentiation.
2. We get the difference quotient, where (f(x)-f(x_0)) is divided by (x-x_0).
3. We rearrange the equation by multiplying both sides by \(x-x_0\), the same term that was used in the denominator.
4. Now, we take the limit as (x) approaches (x_0).
5. The first factor approaches the derivative (f'(x_0)), while the second factor ((x-x_0)) approaches zero.
6. Therefore, the product becomes (f'(x_0)times 0=0).
7. This gives us the required continuity condition. Hence, differentiability implies continuity.




 4c.Infinite Discontinuity:
 Occurs when function becomes unbounded near the point.

    lim{x->0} 1/x

    lim{x->0^+} 1/x= infinite.
 
    lim{x->0^-} 1/x= negative infinity.

 4d.Oscillating Continuity:
 Occurs when a function oscillates indefinitely near a point and does not approach a single limit.
 y=sin1/x
  as x->0 the function moves b/w 1 and -1 which moves in back and forth direction 
  therefore, Limit doesn't exists.

5.IMPORTANT THEOREM : DIFFERNETIABLITLY IMPLIES CONTINUITY

"If f is differnetiatable at x_0 then f is continuous at x_0.

         limit{x->x_0} f(x)-f(x_0)=0
         lim{x->x_0} f(x)-f(x_0)/x-x_0 * (x-x_0)
         f'(x_0)=0  (lim{x->0} x-x_0=0)

1. First, we take the derivative using the first-principle definition of differentiation.
2. We get the difference quotient, where (f(x)-f(x_0)) is divided by (x-x_0).
3. We rearrange the equation by multiplying both sides by \(x-x_0\), the same term that was used in the denominator.
4. Now, we take the limit as (x) approaches (x_0).
5. The first factor approaches the derivative (f'(x_0)), while the second factor ((x-x_0)) approaches zero.
6. Therefore, the product becomes (f'(x_0)times 0=0).
7. This gives us the required continuity condition. Hence, differentiability implies continuity.

#
 Today I completed by 2nd Lecture of MIT Fall 2027 .I learned about limits,continuity,discontinuities and the relationships b/w differentiability and continuity.


