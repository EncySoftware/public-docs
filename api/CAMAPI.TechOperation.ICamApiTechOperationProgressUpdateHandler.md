# <a id="CAMAPI_TechOperation_ICamApiTechOperationProgressUpdateHandler"></a> Interface ICamApiTechOperationProgressUpdateHandler

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0F00F4CA-98A6-41B2-A873-5939FDE7C026")]
public interface ICamApiTechOperationProgressUpdateHandler
```

## Properties

### <a id="CAMAPI_TechOperation_ICamApiTechOperationProgressUpdateHandler_IsCancelled"></a> IsCancelled

```csharp
bool IsCancelled { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_TechOperation_ICamApiTechOperationProgressUpdateHandler_SetProgressStatus_System_String_System_Int32_"></a> SetProgressStatus\(string, int\)

```csharp
void SetProgressStatus(string ProgressStatus, int ProgressPercent)
```

#### Parameters

`ProgressStatus` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ProgressPercent` [int](https://learn.microsoft.com/dotnet/api/system.int32)

