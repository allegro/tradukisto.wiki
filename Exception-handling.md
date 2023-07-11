Tradukisto can handle only values with no more than two digits after the decimal point. 

Otherwise, `IllegalArgumentException` will be thrown. 

For that reason, you should either construct `BigDecimal` object based on the `String` value or use [setScale](http://docs.oracle.com/javase/7/docs/api/java/math/BigDecimal.html#setScale(int,%20java.math.RoundingMode))
method to ensure that the given value has appropriate precision.
