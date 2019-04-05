## Naming Conventions
* Class names - Pascal Casing\
`
public class Person
{
   ...
}
`
* Method names - Pascal Casing\
`
int CalculateArea(int width, int length)
{
   ...
}
`
* Variables and method parameters - Camel Casing\
`
int area = 0; 
`\
`
void CalculateArea(int width, int length)
{
   area = width * length;
}
`
* Private variables - Camel Casing with _ at the front (for example, `private string _name = "";`)
* Interfaces - PascalCasing with I at the front (for example, `IEntity`)

## General Rules
### Don't Abbreviate
Do not abbreviate your variables or method names, use meaningful and descriptive variables.\
**Don't**\
`string nme = "Bill";`\
`string addr = "Downey Crescent";`\
**Do**\
`string name = "Bill";`\
`string address = "Downey Crescent";`

### Indentation 
Please ensure to indent your code. Indent your appropriately with the tab delimiter [set to be the tab delimiter only no spaces](https://msdn.microsoft.com/en-us/library/999b219z(v=vs.71).aspx)\
**Don't**\
`public void Meme(magic) { return magic; }`\
**Do**
<pre>
public void Meme(magic)
{
    return magic;
}
</pre>
***
## .NET Visual Studio Plugin
[ReSharper](https://www.jetbrains.com/resharper/)\
It is free for uni students, enjoy!
### Useful keyboard short-cuts
`ctrl`+`alt`+`enter` - re-formats code\
`ctrl`+`shift`+`alt`+`up/down/left/right arrow` - Moves selected code around the file.

***
## Glossary
Pascal Casing - First character of all words are Upper Case and other characters are lower case.
Camel Casing - First character of all words, except the first word are Upper Case and other characters are lower case.