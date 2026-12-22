class Solution {
    public int maxSubarraySum(int[] arr, int k) {
        // Code here
        int sum=0;
        int left=0;
        int max=0;
        for(int i=0;i<k;i++)
        {
            sum+=arr[i];
        }
        max=sum;
        for(int right=k;right<arr.length;right++)
         {
             sum=sum-arr[right-k]+arr[right];
             max=Math.max(max,sum);
         }
        return max;
    }
    
    
}