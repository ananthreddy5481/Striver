# 1. Sum of Array Elements
```
class Solution {
  public  int sum(int arr[], int n) {

    if(n <= 0){
        return 0;
    }

    int sum = 0;
    for (int i = 0 ; i < n ; i++){
        sum = sum +arr[i];
    }

    return sum;
      
    }
}
```

# 2. Count of odd numbers in Array
```
class Solution{
    public int countOdd(int[] arr, int n) {

        int count = 0;
        if(n <= 0){
            return 0;
        }
        for(int i =0;i <n ; i++){
            if(arr[i] % 2 != 0){
                count++;
            }
        }
        return count;
       
    }
}
```

# 3. Check if the Array is Sorted 
```
class Solution {
    boolean arraySortedOrNot(int[] arr, int n) {

        boolean istrue = true;
        for(int i = 0; i < n-1 ; i++){

            if(arr[i] > arr[i+1]){
                istrue = false;
            }
        }
        return istrue;

       
    }
}
```
# 4. Reverse an array
```
class Solution {
    public void reverse(int[] arr, int n) {

        int t = n-1;

        for(int i = 0 ; i < n/2 ; i++){
            int temp = arr[i];
            arr[i] = arr[t-i];
            arr[t-i] = temp;
        }
        for(int i = 0; i < n ; i++){
            System.out.println(arr[i]);
        } 
   
    }
}
```
