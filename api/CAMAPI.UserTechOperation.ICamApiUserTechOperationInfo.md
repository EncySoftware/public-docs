# <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo"></a> Interface ICamApiUserTechOperationInfo

Namespace: [CAMAPI.UserTechOperation](CAMAPI.UserTechOperation.md)  
Assembly: CAMAPI.UserTechOperation.dll  

```csharp
[Guid("22B72C40-D758-446D-BD23-9A6F38E73B41")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiUserTechOperationInfo
```

## Properties

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo_BaseOperationTypeId"></a> BaseOperationTypeId

```csharp
string BaseOperationTypeId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo_GUID"></a> GUID

```csharp
string GUID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo_XMLProp"></a> XMLProp

```csharp
IST_XMLPropPointer XMLProp { get; set; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

