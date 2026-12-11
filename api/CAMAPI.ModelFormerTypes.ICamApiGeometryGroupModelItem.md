# <a id="CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem"></a> Interface ICamApiGeometryGroupModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6A8B3919-0CB7-4913-868C-610C0FF1637A")]
public interface ICamApiGeometryGroupModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem_SubItemCount"></a> SubItemCount

```csharp
int SubItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem_GetSubItem_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSubItem\(int, out TResultStatus\)

```csharp
ICamApiModelItem GetSubItem(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem_RemoveSubItem_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveSubItem\(int, out TResultStatus\)

```csharp
void RemoveSubItem(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

