# <a id="CAMAPI_Utilities_ICamApiUtilitiesList"></a> Interface ICamApiUtilitiesList

Namespace: [CAMAPI.Utilities](CAMAPI.Utilities.md)  
Assembly: CAMAPI.Utilities.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("DFD59A3E-1E40-4AAE-B968-B676C779D20A")]
public interface ICamApiUtilitiesList
```

## Methods

### <a id="CAMAPI_Utilities_ICamApiUtilitiesList_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Utilities_ICamApiUtilitiesList_Get_System_Int32_"></a> Get\(int\)

```csharp
IUtilButtonContext Get(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

### <a id="CAMAPI_Utilities_ICamApiUtilitiesList_GetByUid_System_String_"></a> GetByUid\(string\)

```csharp
IUtilButtonContext GetByUid(string Uid)
```

#### Parameters

`Uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

### <a id="CAMAPI_Utilities_ICamApiUtilitiesList_GetIndex_System_String_"></a> GetIndex\(string\)

```csharp
int GetIndex(string Uid)
```

#### Parameters

`Uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

