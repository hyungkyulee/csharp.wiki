```csharp
namespace ExpressionEvaluator.Constants
{
    public class OpSymbols
    {
        public const char Add = '+';
        public const char Substract = '-';
        public const char StartBracket = '(';
        public const char EndBracket = ')';
    }
}

namespace ExpressionEvaluator.Constants
{
    public enum TokenType
    {
        Number,
        Operator,
        Bracket
    }
}
```

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using ExpressionEvaluator.Constants;

namespace ExpressionEvaluator.Domains
{
    public class Token
    {
        public TokenType Type { get; }
        public char? Character { get; }
        public double? Number { get; }

        public Token(TokenType type, char? character, double? number)
        {
            Type = type;
            Character = character;
            Number = number;
        }
        
        public static IEnumerable<Token> CreateTokenSet(string expression)
        {
            var tokens = new List<Token>();

            for (var count = 0; count < expression.Length; count++)
            {
                var currentChar = expression[count];
                if (char.IsDigit(currentChar))
                {
                    var nextChar = expression[count + 1];
                    var numberStringBuffer = new StringBuilder();
                    numberStringBuffer.Append(currentChar);
                    if (char.IsDigit(nextChar))
                    {
                        numberStringBuffer.Append(nextChar);
                        count += 1;
                    }
                    tokens.Add(new Token(TokenType.Number, 
                        null, 
                        double.Parse(numberStringBuffer.ToString())));
                }
                else if(char.IsWhiteSpace(currentChar))
                {
                    continue;
                }
                else
                {
                    switch (currentChar)
                    {
                        case OpSymbols.Add:
                        case OpSymbols.Substract:
                            tokens.Add(new Token(TokenType.Operator,
                                currentChar,
                                null));
                            continue;
                        case OpSymbols.StartBracket:
                        case OpSymbols.EndBracket:
                            tokens.Add(new Token(TokenType.Bracket,
                                currentChar,
                                null));
                            continue;
                        default:
                            continue;
                    }
                }

            } 
            
            return tokens;
        }
    }
}

using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using ExpressionEvaluator.Domains;

namespace ExpressionEvaluator
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
            var expression = Console.ReadLine();

            // tokeniser
            var tokens = Token.CreateTokenSet(expression);
            // tokens.Select(x => Console.WriteLine($"Type: {x.Type}, Char: {x.Character}, Number: {x.Number}"));

            // interpreter
                // unary operation
                // multiply/divide, order oeperation
                // variables
                // functions
        }
        
    }
}
```