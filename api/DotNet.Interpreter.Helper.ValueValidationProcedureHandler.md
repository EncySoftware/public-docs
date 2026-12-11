# <a id="DotNet_Interpreter_Helper_ValueValidationProcedureHandler"></a> Delegate ValueValidationProcedureHandler

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Delegate for validating a register value against specified conditions.

```csharp
public delegate bool ValueValidationProcedureHandler(double value)
```

#### Parameters

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

Value to be validated.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the value satisfies the validation conditions.

