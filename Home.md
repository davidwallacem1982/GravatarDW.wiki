## How to use

## ## Add package
---
dotnet add package
---
## ## Code
---csharp

using Gravatar;

    public class MyClass
    {
        public void MyMethod(string email)
        {
            var gravatar = email.ToGravatar();
        }
    }
---