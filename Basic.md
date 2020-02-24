C# 
- 초기 속도 성능개선, 지원영역 확대로 각광받기 시작
- c, c++, java의 장점을 모아 ms에서 개발
- 크게 두부분 class library(BCL, window form, asp.net, ado.net) 와 CLR(CL로 만들어진 코드를 컴파일하여 전달받고 기계어로 빌드/실행)로 구성
- 두가지 runtime 구조 ( App -> CL -> CLR, 또는 WebApp -> asp.net runtime -> IIS) -> OS/Hardware

CTS (Common Type System) - 공통 데이터형과 형식 정의 (객체)
CLS (Common Language Spec) - 언어가 지켜야할 최소 코드 규칙

C#은 포인터를 사용하지 않는다. (사용할 수 있는 여지는 존재)
메모리 관리 필요없다.(by Garbage Collector)
단지 객체생성(new)만 존재.(해제는 신경쓰지 않아도 됨)

실행과정
소스 -> 컴파일 -> 어셈블리(IL, .exe/.dll) -> CLR -> 실행

## print (WriteLine)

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

## Keyword 
총 32가지 (c++과 유사)

## Data Type

c#에 모든 데이터형은 데이터형 객체로 파생된 객체이다. 
bool(1byte) : System.Boolean - true/false를 대신한 0과 그 이외값등으로 사용하면 안된다.
char(2byte) : System.Char - 키보드에 있는 문자들에 대해서는 ASCII 나 Unicode나 동일한 값을 가진다.
byte(1byte) : System.Byte - 부호없는 0-255 범위
sbyte(1byte) : System.SBYte
short(2b) : System.Int16 - -32768 ~ 32767
ushort(2b) : System.UInit16 - 0 ~ 65535
int(4b) : System.Int32
unit(4b) : System.UInt32
long(8b) : System.Int64
ulong(8b) : System.UInt64
float(4b) : System.Single
double (8b) : System.Double
decimal (16b) : System.Decimal
string : System.String - c에서 사용하던 배열과 동적배열을 위한 포인터를 대체한다.

String을 통하여 문자열 표현
c/c++ 와 달리 끝에 null 문자를 고려해줄 필요없다.
strcmp대신 ==로 비교 가능
주소/경로 표현방법 두가지 가능
 - string url = @"c:\temp\test"
 - string url = "c:\\temp\\test"
```
        static void Main(string[] args)
        {
            string str1 = "Hello";
            string str2 = "World";
            string str3 = str1 + str2;
            string str4 = "program" + "ming";
            string str5 = @"c:\temp\test";

            Console.WriteLine("{0} {1}", str3, str4);
            Console.WriteLine(str3[4]);

            if(str3 == "HelloWorld")
            {
                Console.WriteLine("OK");
            }
            else
            {
                Console.WriteLine("error");
            }

            Console.WriteLine("str length = {0}", str3.Length);
            Console.WriteLine("url = {0}", str5);
        }
```

var 형 데이터

- 암시적 데이터형으로 초기화 하지 않고 선언가능
- null이나 클래스에 멤버로 사용 x
- 선언하면서 초기화 안됨

nullable 형
null을 허용하지 않는 데이터형이 null값을 허용
data type에 ?를 붙여서 null을 허용토록 할수 있다. 
ex) int? num; 
```
static void Main(string[] args)
        {
            int? Num1 = null;
            if (Num1.HasValue)
                Console.WriteLine("Has a value");
            else
                Console.WriteLine("Value of Null");

            Console.WriteLine("null: {0}", Num1);
        }
```
```
Value of Null
null:
C:\_dev\_dotnet\ConsoleApp\ConsoleApp\bin\Debug\netcoreapp3.1\ConsoleApp.exe (process 15056) exited with code 0.
Press any key to close this window . . .
```

## 변환

ToString () - 문자형으로 변환, 문자로 잘라서 사용하고 싶을때
기본데이터형.Parse() - 문자형을 다시 데이터 형으로 변환
Convert.ToInt32(), 
Convert.ToSingle() - float 형으로 전환
Convert.ToXXX()
(* Convert 는 클래스에서 온 Method)