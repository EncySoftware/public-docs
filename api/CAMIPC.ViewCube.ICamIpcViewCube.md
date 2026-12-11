# <a id="CAMIPC_ViewCube_ICamIpcViewCube"></a> Interface ICamIpcViewCube

Namespace: [CAMIPC.ViewCube](CAMIPC.ViewCube.md)  
Assembly: CAMIPC.ViewCube.dll  

```csharp
[Guid("8917FA71-A58F-40A6-8896-382ECA75DFA6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcViewCube
```

## Methods

### <a id="CAMIPC_ViewCube_ICamIpcViewCube_GetVisible_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVisible\(ref TExecuteContext\)

```csharp
bool GetVisible(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ViewCube_ICamIpcViewCube_Rotate_CAMAPI_ViewCube_TViewCubeRotateMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> Rotate\(TViewCubeRotateMode, ref TExecuteContext\)

```csharp
void Rotate(TViewCubeRotateMode Mode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Mode` [TViewCubeRotateMode](CAMAPI.ViewCube.TViewCubeRotateMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewCube_ICamIpcViewCube_SetVisible_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVisible\(bool, ref TExecuteContext\)

```csharp
void SetVisible(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

