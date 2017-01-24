Example usage:

    FibonacciSource =
    @"using System;
      namespace CodeRunner.Generated
      {
        public class Calc
        {
          public long Fibonacci(int n)
          {
            long a = 0;
            long b = 1;
            if (n == a) return a;
            if (n == b) return b;
            for (var i = 0; i < (n-1); i++)
            {
              var t = b;
              b = a + b;
              a = t;
            }
            return b;
          }
        }
      }";
      var fib = FibonacciSource.Build().Calc.New().Fibonacci(92);
      Debug.WriteLine(fib);

Output:

7540113804746346429
