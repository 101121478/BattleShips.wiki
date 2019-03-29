## Naming Conventions
* Class names - Pascal Casing \n
`
public class Person
{
   ...
}
`
* Method names - Pascal Casing \n
`
int CalculateArea(int width, int length)
{
   ...
}
`
* Variables and method parameters - Camel Casing \n
`
int area = 0;
void CalculateArea(int width, int length)
{
   area = width * length;
}
`
* Private variables - Camel Casing with _ at the front (for example, `private string _name = "";`)
* Interfaces - PascalCasing with I at the front (for example, `IEntity`)
### General Rules
Do not abbreviate your variables or method names, use meaningful and descriptive variables. \n
**Don't** \n
`
string nme = "Bill";
string addr = "Downey Crescent";
` \n
**Do** \n
`
string name = "Bill";
string address = "Downey Crescent";
`
***
## Glossary
Pascal Casing - First character of all words are Upper Case and other characters are lower case.
Camel Casing - First character of all words, except the first word are Upper Case and other characters are lower case.