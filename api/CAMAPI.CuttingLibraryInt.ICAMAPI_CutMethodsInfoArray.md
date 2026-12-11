# <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_CutMethodsInfoArray"></a> Interface ICAMAPI\_CutMethodsInfoArray

Namespace: [CAMAPI.CuttingLibraryInt](CAMAPI.CuttingLibraryInt.md)  
Assembly: CAMAPI.CuttingLibraryInt.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6E072928-56F5-417E-98FD-46E59025DBED")]
public interface ICAMAPI_CutMethodsInfoArray
```

## Properties

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_CutMethodsInfoArray_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_CutMethodsInfoArray_Value_System_Int32_"></a> this\[int\]

```csharp
ICAMAPI_CutMethodsInfo this[int i] { get; }
```

#### Property Value

 [ICAMAPI\_CutMethodsInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_CutMethodsInfo.md)

## Methods

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_CutMethodsInfoArray_Add_CAMAPI_CuttingLibraryInt_ICAMAPI_CutMethodsInfo_"></a> Add\(ICAMAPI\_CutMethodsInfo\)

```csharp
int Add(ICAMAPI_CutMethodsInfo CutMethodsInfo)
```

#### Parameters

`CutMethodsInfo` [ICAMAPI\_CutMethodsInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_CutMethodsInfo.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_CutMethodsInfoArray_Clear"></a> Clear\(\)

```csharp
void Clear()
```

