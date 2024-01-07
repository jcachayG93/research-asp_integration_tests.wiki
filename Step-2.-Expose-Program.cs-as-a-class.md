
By default, the Net 8 template uses top level statements, so Program is not exposed as a class.

This exposes the Program as a class so we can use it in the test project.

In **ExampleApi/Program.cs, at the end**
```
public partial class Program
{}
```