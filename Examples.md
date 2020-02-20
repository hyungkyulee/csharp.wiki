
## Print Line
```
using System;

namespace ConsoleApp
{
    class Program
    {
        static void Main(string[] args)
        {
            /*
            Console.WriteLine("Hello World!");
            Console.WriteLine("{0} {1}", 3.14f, 12);
            Console.WriteLine("{0} + {1} = {2}", 1, 2, 1 + 2);
            */
            // C = Korean Won, P = Percentage X = HEx
            Console.WriteLine("{0:C} {1:P} {0:X}", 123, 123.45);
        }
    }
}

```