SQL Scripts can be loaded from an assemblies embedded resource collection. When adding *.sql files to your project, set the **Build Action** to _Embedded Resource_ and the **Copy To Output** value to _Do Not Copy_.

> This is the preferred method for managing SQL scripts, as it allows you to leverage the built-in SQL editor without having to deploy your SQL scripts externally.

---
In the following example, the project 'TestProject' contains a folder named '~/Resources/SqlScripts', which contains a collection of *.sql files marked as embedded resources.

```c#
var scripts = new SqlScriptCollection();
var assembly = Assembly.GetExecutingAssembly();
scripts.Add.FromAssembly(assembly, "TestProject.Resources.SqlScripts");
```
