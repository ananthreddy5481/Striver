# 1.Reverse a String
```
import java.util.Arrays;

class Solution {
    public void reverseString(char[] s) {

        if (s == null){
            System.out.println("empty string is not accepted");
        }
        int size = s.length;
        char temp = ' ';


        for(int i = 0 ; i < size/2 ; i++){

            temp = s[i];
            s[i] = s[size - 1 - i];
            s[size-1-i] = temp;
            
        }
        System.out.println(Arrays.toString(s));
        
    }
}
```

# 2. String Palindrome Check
```
class Solution {
    public boolean isPalindrome(String s) {
        s = s.replaceAll("[^a-zA-Z0-9]", "");
        s = s.toLowerCase();

        int size = s.length();
        String rev = "";
        for (int i = 0 ; i < size ; i++){
            char c = s.charAt(size-i-1);
            rev = rev + c;
        }
        
        if(s.equals(rev)){
            return true;
        }
        else{
            return false;
        }
    }
}
```
