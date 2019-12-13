# Monom Class
 This class represents a simple "Monom" of shape a*x^b, where a is a real
 number and a is an integer (summed a none negative), see:
  https://en.wikipedia.org/wiki/Monomial The class implements function and
  support simple operations as: construction, value at x, derivative, add and
  multiply.
# Methods
## Monom(Stirng s)
This Method create a new Monom From the string we get
## Monom(double a, int b)
This Method gets two numbers coefficient and power and creating from it a Monom

* @param a - the coefficient of the Monom

* @param b - the Power of the Monom
## Monom(Monom ot)
This Method get a Monom and build a new Monom
* @param ot -the Monom that as given(contains a coefficient and power )
# Arithmetic Method 
## add(Monom m)
This Method add our Monom With the Monom that as given
* @param m - The given Monom
## multipy(Monom d)
This Method Multiply our Monom with the Monom tahat as given
* @param d - The given Monom 
## derivative()
This Method derivative our Monom
* @return - The Derivative Monom
## f(double x)
This method getting a x(Real Number) and putting am in the Monom
* @param x - double number
* @return - the Monom with this x in is Monom
## isZero()
This Method checking if the Monom is equal to Zero
* @return - If the Monom is Zero return Ture Else Falase
## set_power(int p)
This function update the power
## set_coefficient
This function update the coefficient
## equals(Object other)
if other is instance of monom and equal to this monom : return true else return false

## initFromString(String s)
get one parameter of String and return function kind of monom

## copy()
* return copy of this monom

