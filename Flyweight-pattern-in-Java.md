There is an interesting Flyweight pattern used in Jave for integer.

If we look at the source for valueOf, we can get a hint: Source of java.lang.Integer lines 638-643:

public static Integer valueOf(int i) {
        assert IntegerCache.high >= 127;
        if (i >= IntegerCache.low && i <= IntegerCache.high)
             return IntegerCache.cache[i + (-IntegerCache.low)];
         return new Integer(i);
}

As a result when comparing reference between a and b for an int less that 127 as shown below, it returns true, as follows:

int a = 56;
int b = a;


C# does not use flyweight in this scenario.

