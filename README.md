   static void Main(string[] args)
   {
    List<int> list = new List<int>();
       int[] numbers = { 3, 5, 3, 4, 7 };
       for (int i = 0; i < numbers.Length; i++)
       {
           int temp = numbers[i];
           int j = i - 1;
           while(numbers [j] == temp && j>=0)
           {
               numbers[j + 1] = numbers[j]; //izbutva na dqsno
               j--;
           }
           numbers[j] = temp;

       }
       Console.WriteLine(string.Join(",", numbers));




   }
