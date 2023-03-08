Difference between = and IN operators

1. = - gives an error if the subquery returns more than one value.
   IN - doesn't give any error. 

2. There is no difference between the following: both are functionally equivalent and equally efficient.

SELECT COUNT (*)
   FROM products
      WHERE t2 IN ('?', 'P?', 'P??')

SELECT COUNT (*)
   FROM products
      WHERE (t2 = '?' OR t2 = 'P?' OR t2 = 'P??')

The former gets rewritten as the latter during processing by the optimiser.

3.  INs of this form limits to 1000 items, ORs don't have such a limitation.