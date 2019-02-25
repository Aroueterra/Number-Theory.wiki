# Project Specifications

The class Natural represents the set of natural numbers. As defined, the set of natural numbers are non-negative whole numbers meaning, these are counting numbers starting from 1 up until to positive infinity including 0.

The class contains two constructors and a list of different methods. Below are the specifications on how the implementation for these parts of the class will be done.

**Constructors**

- Natural() : default constructor which sets the value of the Natural number to 0.

- Natural(BigInteger value) : constructor which sets the value of the Natural Number with the given BigInteger value, throwing RuntimeException if the value is less than 0.

**Methods/Functions**

- add(Natural value) : add the value of this instance by another instance

- subtract(Natural value) : subtract the value of this instance by another instance

- multiply(Natural value) : multiply the value of this instance by another instance

- divide(Natural value) : divide the value of this instance by another instance

- modulo(Natural value) : divide the value of this instance by another instance then return the remainder

- divideAndRemainder(Natural value) : divide the value of this instance by another instance then return the quotient and remainder as an array

- max(Natural value) : returns the maximum value between this instance and another instance

- min(Natural value) : returns the minimum value between this instance and another instance

- compareTo(Natural value) : return 1 if this instance value is greater than another instance value, 0 if this instance value is equal to another instance value, or -1 if this instance value is less than another instance value

- pow(BigInteger power) : returns the value of the expression this

# value

- modPow(Natural exponent, Natural mod) : return the value of the expression this

# value
 % mod

- nextProbablePrime() : returns the next prime number greater than the value of this instance

- gcd(Natural value) : returns the greatest common denominator between the value of this instance and the value of another instance

- lcm(Natural value) : returns the least common multiple between the value of this instance and the value of another instance

- isPrime() : checks if the value of this instance is a prime number, return true if yes, otherwise false

- toString() : returns a String representation of the value of this instance

- toString(Integer base) : returns a String representation of the value of this instance given a specific base value, where 2 ≤ base ≤ 62 and symbols are {0,...,9} U {A,...,Z} U {a,...,z}

- countRelativelyPrimes() : returns the number of relatively prime numbers with respect to the value of this instance, implement Euler&#39;s totient function

- isRelativelyPrimeTo(Natural value) : checks whether the value of this instance is relatively prime to the value of another instance

- divisionAlgorithm(Natural value) : returns a String value with the format &quot;this.value = another.value \* quotient + remainder&quot;

- primeFactorize() : returns a list of prime factors of the value for this instance

- distinctPrimeFactors() : returns a set of prime factors of the value for this instance

- getIntValue() : returns the integer representation of the value of this instance

- getLongValue() : returns the long representation of the value of this instance