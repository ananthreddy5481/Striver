# 1. Count all Digits of a Number

```
class Solution {
    public int countDigit(int n) {

        if( n ==0){
            return 1;
        }

        int count = 0;
        int temp = n;
        while(temp != 0){
            temp = temp /10;
            count++;
        }
        return count;

    }
}    
```

# 2. Count number of odd digits in a number
```
class Solution {
    public int countOddDigit(int n) {
        int count = 0;
        int temp = n;
        
        if(n == 0){
            return 0;
        }
        while(temp != 0){
            digit = temp % 10;
            if(digit % 2 == 0){
                count = count+1;
            }
            temp = temp/10;
        }
        return count;

    }
}
```

# 3. Reverse an Integer
``` 
class Solution {
    public int reverse(int x) {
        String rev = "";
        int tmp = x;

        while (tmp != 0) {
            rev = rev + Math.abs(tmp % 10);
            tmp = tmp / 10;
        }

        if (x < 0) {
            rev = "-" + rev;
        }

        try {
            return Integer.parseInt(rev);
        } catch (NumberFormatException e) {
            return 0;
        }
    }
}
```

