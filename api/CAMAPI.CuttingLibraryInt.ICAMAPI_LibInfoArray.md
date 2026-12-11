# <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_LibInfoArray"></a> Interface ICAMAPI\_LibInfoArray

Namespace: [CAMAPI.CuttingLibraryInt](CAMAPI.CuttingLibraryInt.md)  
Assembly: CAMAPI.CuttingLibraryInt.dll  

```csharp
[Guid("3BAE51BD-2A1E-4CA9-99C2-B2F4AA5E9262")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_LibInfoArray
```

## Properties

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_LibInfoArray_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_LibInfoArray_Value_System_Int32_"></a> this\[int\]

```csharp
ICAMAPI_LibInfo this[int i] { get; }
```

#### Property Value

 [ICAMAPI\_LibInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_LibInfo.md)

## Methods

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_LibInfoArray_Add_CAMAPI_CuttingLibraryInt_ICAMAPI_LibInfo_"></a> Add\(ICAMAPI\_LibInfo\)

```csharp
int Add(ICAMAPI_LibInfo LibInfo)
```

#### Parameters

`LibInfo` [ICAMAPI\_LibInfo](CAMAPI.CuttingLibraryInt.ICAMAPI\_LibInfo.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingLibraryInt_ICAMAPI_LibInfoArray_Clear"></a> Clear\(\)

```csharp
void Clear()
```

