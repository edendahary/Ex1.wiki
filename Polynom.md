# Polynom Class
This class represents a Polynom with add, multiply functionality, it also
should support the following: 
1. Riemann's Integral:
https://en.wikipedia.org/wiki/Riemann_integral 
2. Finding a numerical value
between two values (currently support root only f(x)=0).
# Methods
## public Polynom(String s)
This Method taking the string and creating a new Polynom.
##public Polynom(Polynom copy)
This Method create and copy of a Polynom 
## public double root(double x0, double x1, double eps)
This Method calculates a Polynomial root by using the intermediate value.
## public void multiply(Monom m1)
This Method multiply m1 with this Polynom.