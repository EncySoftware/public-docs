# <a id="DotNet_Interpreter_Helper_RegisterManager_RegisterLinkAddedHandler"></a> Delegate RegisterManager.RegisterLinkAddedHandler

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Delegate for the event of adding a connection between a register index in the system and a register in the local list.

```csharp
public delegate void RegisterManager.RegisterLinkAddedHandler(int systemStateIndex, int registerIndex)
```

#### Parameters

`systemStateIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Register index in the system.

`registerIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Register index in the local register list.

