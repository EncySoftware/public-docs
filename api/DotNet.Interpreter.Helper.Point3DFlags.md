# <a id="DotNet_Interpreter_Helper_Point3DFlags"></a> Struct Point3DFlags

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Structure for storing axis coordinate change flags.
Provides named access to flags for X, Y, and Z axes.

```csharp
public struct Point3DFlags
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="DotNet_Interpreter_Helper_Point3DFlags_X"></a> X

Change flag for X axis.

```csharp
public bool X { readonly get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_Point3DFlags_Y"></a> Y

Change flag for Y axis.

```csharp
public bool Y { readonly get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_Point3DFlags_Z"></a> Z

Change flag for Z axis.

```csharp
public bool Z { readonly get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_Point3DFlags_Item_System_Int32_"></a> this\[int\]

Indexer for accessing flags by index (1 – X, 2 – Y, 3 – Z).

```csharp
public bool this[int index] { readonly get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Exceptions

 [IndexOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.indexoutofrangeexception)

If index is not 1, 2, or 3.

## Methods

### <a id="DotNet_Interpreter_Helper_Point3DFlags_Reset"></a> Reset\(\)

Resets all flags to false.

```csharp
public void Reset()
```

