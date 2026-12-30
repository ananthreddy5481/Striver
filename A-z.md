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

# 4. Palindrome Number

```
class Solution {
    public boolean isPalindrome(int n) {
        int temp = n;
        int rev = 0 ;
        while (temp != 0){
            rev = rev * 10 + (temp%10);
            temp = temp /10;
        }


        if( rev == n){
            return true;
        }
        else{
            return false;
        }
    }

}
```

# 5. Return the Largest Digit in a Number

```
class Solution {
    public int largestDigit(int n) {
        if(n ==0){
            return 0;
        }
        n = Math.abs(n);
        int largest = Integer.MIN_VALUE;
        int temp = n;
        int digit = 0;
        while(temp != 0){
            digit = temp % 10;
            if(largest < digit){
                largest = digit;
            }
            temp = temp /10;
        }
        return largest;


    }
}
```

# 6. Factorial of a given number

```
class Solution {
    public int factorial(int n) {
        if(n < 0){  // negitive numbers factorial is undefined so '0'
            return 0;
        }
        if(n == 0){
            return 1;
        }
        int t = 1;
        int answer = 1;

        while( t <= n){
            answer = answer * t;
            t++;
        }
        return answer;

    }
}
```

# 7. Check if the Number is Armstrong
```
class Solution {
    public boolean isArmstrong(int n) {
        if( n < 0){
            return false;
        }
        int temp = n;
        int count = 0;
        int sum = 0;

        while(temp != 0){
            temp = temp/10;
            count ++;
        }
         temp = n;
        while( temp != 0){
            int digit = temp % 10;
            sum = sum + (int) Math.pow(digit,count);
            temp = temp /10;
        }
        if(sum == n){
            return true;
        }
        else{
            return false;
        }

    }
}
```

# 8. Check for Perfect Number
```
class Solution {
    public boolean isPerfect(int n) {

        if( n <= 0){
            return false;
        }
        int i = 1;
        int sum = 0;
        while(i <= n/2){
            if(n % i == 0){
                sum = sum + i;
            }
            i++;
        }
        if(sum == n){
            return true;
        }
        else{
            return false;
        }


    }
}
```

# 9. Check for Prime Number
```
class Solution {
    public boolean isPrime(int n) {
        if(n <= 1){
            return false;
        }
        int count = 0;
        for(int i = 1; i <= n; i++){
            if(n % i == 0){
                count++;
            }
        }
        if(count >2){
            return false;
        }
        else{
            return true;
        }
    }
}
```

# 10. Count of Prime Numbers till N
```
class Solution {
    public int primeUptoN(int n) {
        if(n <= 1){
            return 0;
        }

        int count = 0; 
        int div_count = 0;
        for (int i = 2 ; i <= n ; i++){
            for (int j = 1; j <= i ; j++){
                
                if(i%j == 0){
                    div_count ++;
                }
            }
            if(div_count == 2){
                count++;
            }
            div_count = 0;
        }
        return count;
        
    }
}
```


# 11. GCD of Two Numbers
```
class Solution {
    public int GCD(int n1, int n2) {

        int min = Math.min(n1,n2);
        int gcd = 0;

        for (int i = 1 ; i <= min ; i++){
            
            if( n1 % i == 0 && n2 % i == 0){
                gcd = i;
            }
        }
        return gcd;
```      


# 12. LCM of two numbers
```
class Solution {
    public int LCM(int n1, int n2) {
        if( n1 <= 0 || n2 <= 0){
            return 0;
        }
        
        int max = n1*n2;
        int lcm = 0;

        for( int i = 1 ; i <= max ; i++){
            if( i%n1 == 0 && i%n2 == 0){
                lcm = i;
                break; 
            }
        }
        return lcm;
    }
}
```

# 13. Divisors of a Number
```
import java.util.Arrays;

class Solution {
    public int[] divisors(int n) {

        int k = 0;
        int[] arr = new int[n];
        for (int i =1 ; i <= n; i++){

            if(n%i == 0){
                arr[k] = i;

                k++;
            }

        }
        return Arrays.copyOf(arr, k);

    }
}
```
