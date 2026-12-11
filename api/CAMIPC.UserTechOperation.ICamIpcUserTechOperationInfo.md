# <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationInfo"></a> Interface ICamIpcUserTechOperationInfo

Namespace: [CAMIPC.UserTechOperation](CAMIPC.UserTechOperation.md)  
Assembly: CAMIPC.UserTechOperation.dll  

```csharp
[Guid("43D57F8C-26FA-43FA-AEBE-F7D8649F0281")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcUserTechOperationInfo
```

## Properties

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationInfo_BaseOperationTypeId"></a> BaseOperationTypeId

```csharp
string BaseOperationTypeId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationInfo_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationInfo_GUID"></a> GUID

```csharp
string GUID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationInfo_XMLProp"></a> XMLProp

```csharp
ICamIpcXmlPropPointer XMLProp { get; set; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

## Methods

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

