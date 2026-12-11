# <a id="CAMAPI_MachineKit_ICamApiMachineKit"></a> Interface ICamApiMachineKit

Namespace: [CAMAPI.MachineKit](CAMAPI.MachineKit.md)  
Assembly: CAMAPI.MachineKit.dll  

```csharp
[Guid("94EFFC4E-0775-458A-8F52-2DBD35E1B221")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineKit
```

## Properties

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_FileName"></a> FileName

```csharp
string FileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_IsModified"></a> IsModified

```csharp
bool IsModified { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_AddSocketConnection_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddSocketConnection\(string, string, string, out TResultStatus\)

```csharp
void AddSocketConnection(string ComponentID, string SocketID, string ConnectionID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_Close_CAMAPI_ResultStatus_TResultStatus__"></a> Close\(out TResultStatus\)

```csharp
void Close(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_CopyFrom_CAMAPI_MachineKit_ICamApiMachineKit_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CopyFrom\(ICamApiMachineKit, string, out TResultStatus\)

```csharp
string CopyFrom(ICamApiMachineKit Source, string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Source` [ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_CreateComponent_CAMAPI_MachineKit_TMachineKitComponentType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateComponent\(TMachineKitComponentType, string, out TResultStatus\)

```csharp
string CreateComponent(TMachineKitComponentType ComponentType, string Name, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentType` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_CreateComponentFromModel_System_String_System_String_CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMAPI_ResultStatus_TResultStatus__"></a> CreateComponentFromModel\(string, string, out TMachineKitRecognitionStatus, out TResultStatus\)

```csharp
string CreateComponentFromModel(string Name, string FileName, out TMachineKitRecognitionStatus RecognitionStatus, out TResultStatus ResultStatus)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`RecognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_CreateComponentWithModel_CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMAPI_ResultStatus_TResultStatus__"></a> CreateComponentWithModel\(TMachineKitComponentType, string, string, bool, out TMachineKitRecognitionStatus, out TResultStatus\)

```csharp
string CreateComponentWithModel(TMachineKitComponentType ComponentType, string Name, string FileName, bool RunRecognition, out TMachineKitRecognitionStatus RecognitionStatus, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentType` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`RunRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RecognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_CreateConnection_CAMAPI_MachineKit_TMachineKitConnectionType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateConnection\(TMachineKitConnectionType, string, out TResultStatus\)

```csharp
string CreateConnection(TMachineKitConnectionType ConnectionType, string Name, out TResultStatus ResultStatus)
```

#### Parameters

`ConnectionType` [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_DeleteComponent_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteComponent\(string, out TResultStatus\)

```csharp
void DeleteComponent(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_DeleteConnection_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteConnection\(string, out TResultStatus\)

```csharp
void DeleteConnection(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetComponentModel_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponentModel\(string, out TResultStatus\)

```csharp
string GetComponentModel(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetComponentOption_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponentOption\(string, string, out TResultStatus\)

```csharp
string GetComponentOption(string ComponentID, string Key, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetComponentOptionValues_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponentOptionValues\(string, string, out TResultStatus\)

```csharp
IListString GetComponentOptionValues(string ComponentID, string Key, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetComponentOptions_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponentOptions\(string, out TResultStatus\)

```csharp
IListString GetComponentOptions(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetComponentType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponentType\(string, out TResultStatus\)

```csharp
TMachineKitComponentType GetComponentType(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetComponents_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponents\(out TResultStatus\)

```csharp
IListString GetComponents(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetConnectionCode_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetConnectionCode\(string, out TResultStatus\)

```csharp
string GetConnectionCode(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetConnectionType_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetConnectionType\(string, out TResultStatus\)

```csharp
TMachineKitConnectionType GetConnectionType(string ConnectionID, out TResultStatus ResultStatus)
```

#### Parameters

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetConnections_CAMAPI_ResultStatus_TResultStatus__"></a> GetConnections\(out TResultStatus\)

```csharp
IListString GetConnections(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetModelBodyCount_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetModelBodyCount\(string, out TResultStatus\)

```csharp
int GetModelBodyCount(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetModelMatrix_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetModelMatrix\(string, out TResultStatus\)

```csharp
TST3DMatrix GetModelMatrix(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetModelPartRole_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetModelPartRole\(string, string, out TResultStatus\)

```csharp
TMachineKitModelPartRole GetModelPartRole(string ComponentID, string PartPath, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PartPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetModelParts_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetModelParts\(string, out TResultStatus\)

```csharp
IListString GetModelParts(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetName_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetName\(string, out TResultStatus\)

```csharp
string GetName(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetParameter_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetParameter\(string, string, out TResultStatus\)

```csharp
double GetParameter(string Id, string Key, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetParameters_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetParameters\(string, out TResultStatus\)

```csharp
IListString GetParameters(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetPlug_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetPlug\(string, out TResultStatus\)

```csharp
string GetPlug(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetRemoteID_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetRemoteID\(string, out TResultStatus\)

```csharp
string GetRemoteID(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetSocketConnections_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetSocketConnections\(string, string, out TResultStatus\)

```csharp
IListString GetSocketConnections(string ComponentID, string SocketID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetSockets_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetSockets\(string, out TResultStatus\)

```csharp
IListString GetSockets(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_GetToolSubtype_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetToolSubtype\(string, out TResultStatus\)

```csharp
TMachineKitComponentType GetToolSubtype(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_ImportConnection_CAMAPI_MachineKit_ICamApiMachineKit_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportConnection\(ICamApiMachineKit, string, out TResultStatus\)

```csharp
void ImportConnection(ICamApiMachineKit Source, string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Source` [ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_RecognizeGeometry_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RecognizeGeometry\(string, out TResultStatus\)

```csharp
TMachineKitRecognitionStatus RecognizeGeometry(string ComponentID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_Reload_CAMAPI_ResultStatus_TResultStatus__"></a> Reload\(out TResultStatus\)

```csharp
void Reload(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_RemoveSocketConnection_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveSocketConnection\(string, string, string, out TResultStatus\)

```csharp
void RemoveSocketConnection(string ComponentID, string SocketID, string ConnectionID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_Save_CAMAPI_ResultStatus_TResultStatus__"></a> Save\(out TResultStatus\)

```csharp
void Save(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetComponentModel_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetComponentModel\(string, string, out TResultStatus\)

```csharp
void SetComponentModel(string ComponentID, string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetComponentOption_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetComponentOption\(string, string, string, out TResultStatus\)

```csharp
void SetComponentOption(string ComponentID, string Key, string Value, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetConnectionCode_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetConnectionCode\(string, string, out TResultStatus\)

```csharp
void SetConnectionCode(string Id, string Code, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Code` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetModelMatrix_System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> SetModelMatrix\(string, TST3DMatrix, out TResultStatus\)

```csharp
void SetModelMatrix(string ComponentID, TST3DMatrix Matrix, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetModelPartRole_System_String_System_String_CAMAPI_MachineKit_TMachineKitModelPartRole_CAMAPI_ResultStatus_TResultStatus__"></a> SetModelPartRole\(string, string, TMachineKitModelPartRole, out TResultStatus\)

```csharp
void SetModelPartRole(string ComponentID, string PartPath, TMachineKitModelPartRole Role, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PartPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Role` [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetName_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetName\(string, string, out TResultStatus\)

```csharp
void SetName(string Id, string Name, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetParameter_System_String_System_String_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetParameter\(string, string, double, out TResultStatus\)

```csharp
void SetParameter(string Id, string Key, double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetPlug_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetPlug\(string, string, out TResultStatus\)

```csharp
void SetPlug(string ComponentID, string ConnectionID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SetSocket_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetSocket\(string, string, string, out TResultStatus\)

```csharp
void SetSocket(string ComponentID, string SocketID, string ConnectionID, out TResultStatus ResultStatus)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKit_SyncConnection_CAMAPI_MachineKit_ICamApiMachineKit_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SyncConnection\(ICamApiMachineKit, string, string, out TResultStatus\)

```csharp
void SyncConnection(ICamApiMachineKit Source, string SourceID, string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Source` [ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)

`SourceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

