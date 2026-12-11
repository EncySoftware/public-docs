# <a id="CAMAPI_ResultStatus_IWrapperBase2"></a> Interface IWrapperBase2

Namespace: [CAMAPI.ResultStatus](CAMAPI.ResultStatus.md)  
Assembly: CAMAPI.ResultStatus.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3F2A6C14-8B7D-4E59-9A0C-2D5E7148B6F3")]
public interface IWrapperBase2
```

## Properties

### <a id="CAMAPI_ResultStatus_IWrapperBase2_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ResultStatus_IWrapperBase2_WrappingObject"></a> WrappingObject

```csharp
IWrappingObject WrappingObject { get; set; }
```

#### Property Value

 [IWrappingObject](CAMAPI.ResultStatus.IWrappingObject.md)

## Methods

### <a id="CAMAPI_ResultStatus_IWrapperBase2_ExecuteFromSender_System_String_System_String_System_String_System_String__System_String__"></a> ExecuteFromSender\(string, string, string, out string, out string\)

```csharp
void ExecuteFromSender(string MethodName, string JsonParams, string SenderIdent, out string JsonResult, out string JsonError)
```

#### Parameters

`MethodName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonParams` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SenderIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonError` [string](https://learn.microsoft.com/dotnet/api/system.string)

