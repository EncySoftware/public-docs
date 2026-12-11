# <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolMaterialInfoArray"></a> Interface ICAMAPI\_ToolMaterialInfoArray

Namespace: [CAMAPI.CuttingLibraryInt](CAMAPI.CuttingLibraryInt.md)  
Assembly: CAMAPI.CuttingLibraryInt.dll  

```csharp
[Guid("33BB8658-9A4D-4F81-9E2F-2BB0B74A4868")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_ToolMaterialInfoArray
```

## Properties

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolMaterialInfoArray_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolMaterialInfoArray_Value_System_Int32_"></a> this\[int\]

```csharp
ICAMAPI_ToolMaterialInfo this[int i] { get; }
```

#### Property Value

 [ICAMAPI\_ToolMaterialInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_ToolMaterialInfo.md)

## Methods

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolMaterialInfoArray_Add_CAMAPI_CuttingLibraryInt_ICAMAPI_ToolMaterialInfo_"></a> Add\(ICAMAPI\_ToolMaterialInfo\)

```csharp
int Add(ICAMAPI_ToolMaterialInfo ToolMaterialInfo)
```

#### Parameters

`ToolMaterialInfo` [ICAMAPI\_ToolMaterialInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_ToolMaterialInfo.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_ToolMaterialInfoArray_Clear"></a> Clear\(\)

```csharp
void Clear()
```

