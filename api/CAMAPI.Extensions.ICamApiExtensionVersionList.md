# <a id="CAMAPI_Extensions_ICamApiExtensionVersionList"></a> Interface ICamApiExtensionVersionList

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("4B182C14-838B-4EDC-9C1C-F420073C4935")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExtensionVersionList
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionVersionList_StoreLink"></a> StoreLink

```csharp
string StoreLink { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionVersionList_Add_CAMAPI_Extensions_ICamApiExtensionVersion_CAMAPI_ResultStatus_TResultStatus__"></a> Add\(ICamApiExtensionVersion, out TResultStatus\)

```csharp
void Add(ICamApiExtensionVersion Version, out TResultStatus ret)
```

#### Parameters

`Version` [ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionVersionList_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_ICamApiExtensionVersionList_Get_System_Int32_"></a> Get\(int\)

```csharp
ICamApiExtensionVersion Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)

