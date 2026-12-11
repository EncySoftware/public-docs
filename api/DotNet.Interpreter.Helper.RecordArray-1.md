# <a id="DotNet_Interpreter_Helper_RecordArray_1"></a> Class RecordArray<T\>

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

[Helper](DotNet.Interpreter.Helper.md) class for working with a collection of records.
Provides search for an element index by string key.

```csharp
public class RecordArray<T>
```

#### Type Parameters

`T` 

Type of collection element.

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RecordArray<T\>](DotNet.Interpreter.Helper.RecordArray\-1.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="DotNet_Interpreter_Helper_RecordArray_1__ctor"></a> RecordArray\(\)

```csharp
public RecordArray()
```

## Methods

### <a id="DotNet_Interpreter_Helper_RecordArray_1_Add__0_"></a> Add\(T\)

Adds an element to the collection.

```csharp
public void Add(T item)
```

#### Parameters

`item` T

Element to add.

### <a id="DotNet_Interpreter_Helper_RecordArray_1_IndexOfTextKey_System_String_System_Int32_"></a> IndexOfTextKey\(string, int\)

Searches for an element index in the array by string key, starting from the specified index.
For string types, comparison is performed case-insensitive.

```csharp
public int IndexOfTextKey(string key, int startIndex)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

String key for search.

`startIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index from which to start the search.

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of the found element or -1 if the element is not found.

