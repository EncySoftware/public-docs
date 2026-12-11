# <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem"></a> Interface ICamIpcWeldSeamModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B6DE212B-8AE3-4C18-9A35-99E2E78F3184")]
public interface ICamIpcWeldSeamModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_MultipassOverrideEnabled"></a> MultipassOverrideEnabled

```csharp
bool MultipassOverrideEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_PassesCount"></a> PassesCount

```csharp
int PassesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_AddPass_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPass\(double, double, double, ref TExecuteContext\)

```csharp
void AddPass(double AxialOffset, double SideOffset, double LeanOffset, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LeanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_ClearPasses_CAMIPC_ExecuteContext_TExecuteContext__"></a> ClearPasses\(ref TExecuteContext\)

```csharp
void ClearPasses(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_DeletePass_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeletePass\(int, ref TExecuteContext\)

```csharp
void DeletePass(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_GetPass_System_Int32_System_Double__System_Double__System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPass\(int, out double, out double, out double, ref TExecuteContext\)

```csharp
void GetPass(int Index, out double AxialOffset, out double SideOffset, out double LeanOffset, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LeanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem_SetPass_System_Int32_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPass\(int, double, double, double, ref TExecuteContext\)

```csharp
void SetPass(int Index, double AxialOffset, double SideOffset, double LeanOffset, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LeanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

