# <a id="DotNet_Interpreter_Helper_PersistentNullable_1"></a> Struct PersistentNullable<T\>

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Wrapper for nullable types that preserves the value even when HasValue is false.

```csharp
public struct PersistentNullable<T> where T : struct
```

#### Type Parameters

`T` 

Value type

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Remarks

Creates a new instance with the specified value.

## Constructors

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1__ctor__0_"></a> PersistentNullable\(T\)

Wrapper for nullable types that preserves the value even when HasValue is false.

```csharp
public PersistentNullable(T value)
```

#### Parameters

`value` T

Initial value

#### Remarks

Creates a new instance with the specified value.

## Properties

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_HasValue"></a> HasValue

Gets or sets the flag indicating whether a value is present.

```csharp
public bool HasValue { readonly get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_Value"></a> Value

Gets or sets the value.

```csharp
public T Value { readonly get; set; }
```

#### Property Value

 T

## Methods

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_GetValueOrDefault__0_"></a> GetValueOrDefault\(T\)

Returns the value if HasValue is true, otherwise returns the default value.

```csharp
public readonly T GetValueOrDefault(T defaultValue = default)
```

#### Parameters

`defaultValue` T

Default value

#### Returns

 T

The value or the default value

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_Reset"></a> Reset\(\)

Resets HasValue to false, preserving the value.

```csharp
public void Reset()
```

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_ToString"></a> ToString\(\)

Returns a string representation of the object.

```csharp
public override readonly string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Operators

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_op_Explicit_DotNet_Interpreter_Helper_PersistentNullable__0____0"></a> explicit operator T\(PersistentNullable<T\>\)

Explicit conversion from [PersistentNullable\<T\>](DotNet.Interpreter.Helper.PersistentNullable-1.md#DotNet_Interpreter_Helper_PersistentNullable_1) to <code class="typeparamref">T</code>.

```csharp
public static explicit operator T(PersistentNullable<T> value)
```

#### Parameters

`value` [PersistentNullable](DotNet.Interpreter.Helper.PersistentNullable\-1.md)<T\>

#### Returns

 T

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_op_Implicit__0__DotNet_Interpreter_Helper_PersistentNullable__0_"></a> implicit operator PersistentNullable<T\>\(T\)

Implicit conversion from <code class="typeparamref">T</code> to [PersistentNullable\<T\>](DotNet.Interpreter.Helper.PersistentNullable-1.md#DotNet_Interpreter_Helper_PersistentNullable_1).

```csharp
public static implicit operator PersistentNullable<T>(T value)
```

#### Parameters

`value` T

#### Returns

 [PersistentNullable](DotNet.Interpreter.Helper.PersistentNullable\-1.md)<T\>

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_op_Implicit_System_Nullable__0___DotNet_Interpreter_Helper_PersistentNullable__0_"></a> implicit operator PersistentNullable<T\>\(T?\)

Implicit conversion from `System.Nullable`1` to [PersistentNullable\<T\>](DotNet.Interpreter.Helper.PersistentNullable-1.md#DotNet_Interpreter_Helper_PersistentNullable_1).

```csharp
public static implicit operator PersistentNullable<T>(T? nullable)
```

#### Parameters

`nullable` T?

#### Returns

 [PersistentNullable](DotNet.Interpreter.Helper.PersistentNullable\-1.md)<T\>

### <a id="DotNet_Interpreter_Helper_PersistentNullable_1_op_Implicit_DotNet_Interpreter_Helper_PersistentNullable__0___System_Nullable__0_"></a> implicit operator T?\(PersistentNullable<T\>\)

Implicit conversion from [PersistentNullable\<T\>](DotNet.Interpreter.Helper.PersistentNullable-1.md#DotNet_Interpreter_Helper_PersistentNullable_1) to `System.Nullable`1`.

```csharp
public static implicit operator T?(PersistentNullable<T> persistent)
```

#### Parameters

`persistent` [PersistentNullable](DotNet.Interpreter.Helper.PersistentNullable\-1.md)<T\>

#### Returns

 T?

