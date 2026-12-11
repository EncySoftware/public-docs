# <a id="CAMIPC_Application_ICamIpcLicenseInfo"></a> Interface ICamIpcLicenseInfo

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[Guid("033030F4-7354-4189-B72A-C4F3CF0D0118")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLicenseInfo
```

## Methods

### <a id="CAMIPC_Application_ICamIpcLicenseInfo_GetDaysLeft_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDaysLeft\(ref TExecuteContext\)

```csharp
int GetDaysLeft(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcLicenseInfo_GetEdition_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEdition\(ref TExecuteContext\)

```csharp
string GetEdition(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcLicenseInfo_GetExpirationDate_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExpirationDate\(ref TExecuteContext\)

```csharp
string GetExpirationDate(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcLicenseInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcLicenseInfo_GetIsTrial_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsTrial\(ref TExecuteContext\)

```csharp
bool GetIsTrial(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

