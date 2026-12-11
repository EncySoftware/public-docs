# <a id="CAMAPI_ResultStatus_IWrapperBase"></a> Interface IWrapperBase

Namespace: [CAMAPI.ResultStatus](CAMAPI.ResultStatus.md)  
Assembly: CAMAPI.ResultStatus.dll  

```csharp
[Guid("DBE6E8DE-87DC-4BA4-85CD-361A3DF6CE2C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IWrapperBase
```

## Properties

### <a id="CAMAPI_ResultStatus_IWrapperBase_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ResultStatus_IWrapperBase_WrappingObject"></a> WrappingObject

```csharp
IWrappingObject WrappingObject { get; set; }
```

#### Property Value

 [IWrappingObject](CAMAPI.ResultStatus.IWrappingObject.md)

## Methods

### <a id="CAMAPI_ResultStatus_IWrapperBase_Execute_System_String_System_String_System_String__System_String__"></a> Execute\(string, string, out string, out string\)

```csharp
void Execute(string MethodName, string JsonParams, out string JsonResult, out string JsonError)
```

#### Parameters

`MethodName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonParams` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonError` [string](https://learn.microsoft.com/dotnet/api/system.string)

