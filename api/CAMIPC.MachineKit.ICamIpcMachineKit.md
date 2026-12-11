# <a id="CAMIPC_MachineKit_ICamIpcMachineKit"></a> Interface ICamIpcMachineKit

Namespace: [CAMIPC.MachineKit](CAMIPC.MachineKit.md)  
Assembly: CAMIPC.MachineKit.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C41D8E73-2B96-4A07-9F3E-7E05B2D6A1C8")]
public interface ICamIpcMachineKit
```

## Properties

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_FileName"></a> FileName

```csharp
string FileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_IsModified"></a> IsModified

```csharp
bool IsModified { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_AddSocketConnection_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSocketConnection\(string, string, string, ref TExecuteContext\)

```csharp
void AddSocketConnection(string ComponentID, string SocketID, string ConnectionID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_Close_CAMIPC_ExecuteContext_TExecuteContext__"></a> Close\(ref TExecuteContext\)

```csharp
void Close(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_CopyFrom_CAMIPC_MachineKit_ICamIpcMachineKit_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CopyFrom\(ICamIpcMachineKit, string, ref TExecuteContext\)

```csharp
string CopyFrom(ICamIpcMachineKit Source, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Source` [ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_CreateComponent_CAMAPI_MachineKit_TMachineKitComponentType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateComponent\(TMachineKitComponentType, string, ref TExecuteContext\)

```csharp
string CreateComponent(TMachineKitComponentType ComponentType, string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentType` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_CreateComponentFromModel_System_String_System_String_CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateComponentFromModel\(string, string, out TMachineKitRecognitionStatus, ref TExecuteContext\)

```csharp
string CreateComponentFromModel(string Name, string FileName, out TMachineKitRecognitionStatus RecognitionStatus, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`RecognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_CreateComponentWithModel_CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateComponentWithModel\(TMachineKitComponentType, string, string, bool, out TMachineKitRecognitionStatus, ref TExecuteContext\)

```csharp
string CreateComponentWithModel(TMachineKitComponentType ComponentType, string Name, string FileName, bool RunRecognition, out TMachineKitRecognitionStatus RecognitionStatus, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentType` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`RunRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RecognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_CreateConnection_CAMAPI_MachineKit_TMachineKitConnectionType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateConnection\(TMachineKitConnectionType, string, ref TExecuteContext\)

```csharp
string CreateConnection(TMachineKitConnectionType ConnectionType, string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ConnectionType` [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_DeleteComponent_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteComponent\(string, ref TExecuteContext\)

```csharp
void DeleteComponent(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_DeleteConnection_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteConnection\(string, ref TExecuteContext\)

```csharp
void DeleteConnection(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetComponentModel_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponentModel\(string, ref TExecuteContext\)

```csharp
string GetComponentModel(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetComponentOption_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponentOption\(string, string, ref TExecuteContext\)

```csharp
string GetComponentOption(string ComponentID, string Key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetComponentOptionValues_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponentOptionValues\(string, string, ref TExecuteContext\)

```csharp
IListString GetComponentOptionValues(string ComponentID, string Key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetComponentOptions_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponentOptions\(string, ref TExecuteContext\)

```csharp
IListString GetComponentOptions(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetComponentType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponentType\(string, ref TExecuteContext\)

```csharp
TMachineKitComponentType GetComponentType(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetComponents_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponents\(ref TExecuteContext\)

```csharp
IListString GetComponents(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetConnectionCode_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetConnectionCode\(string, ref TExecuteContext\)

```csharp
string GetConnectionCode(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetConnectionType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetConnectionType\(string, ref TExecuteContext\)

```csharp
TMachineKitConnectionType GetConnectionType(string ConnectionID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetConnections_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetConnections\(ref TExecuteContext\)

```csharp
IListString GetConnections(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetModelBodyCount_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModelBodyCount\(string, ref TExecuteContext\)

```csharp
int GetModelBodyCount(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetModelMatrix_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModelMatrix\(string, ref TExecuteContext\)

```csharp
TST3DMatrix GetModelMatrix(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetModelPartRole_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModelPartRole\(string, string, ref TExecuteContext\)

```csharp
TMachineKitModelPartRole GetModelPartRole(string ComponentID, string PartPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PartPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetModelParts_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModelParts\(string, ref TExecuteContext\)

```csharp
IListString GetModelParts(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(string, ref TExecuteContext\)

```csharp
string GetName(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetParameter_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParameter\(string, string, ref TExecuteContext\)

```csharp
double GetParameter(string Id, string Key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetParameters_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParameters\(string, ref TExecuteContext\)

```csharp
IListString GetParameters(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetPlug_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPlug\(string, ref TExecuteContext\)

```csharp
string GetPlug(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetRemoteID_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRemoteID\(string, ref TExecuteContext\)

```csharp
string GetRemoteID(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetSocketConnections_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSocketConnections\(string, string, ref TExecuteContext\)

```csharp
IListString GetSocketConnections(string ComponentID, string SocketID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetSockets_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSockets\(string, ref TExecuteContext\)

```csharp
IListString GetSockets(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_GetToolSubtype_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetToolSubtype\(string, ref TExecuteContext\)

```csharp
TMachineKitComponentType GetToolSubtype(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_ImportConnection_CAMIPC_MachineKit_ICamIpcMachineKit_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportConnection\(ICamIpcMachineKit, string, ref TExecuteContext\)

```csharp
void ImportConnection(ICamIpcMachineKit Source, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Source` [ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_RecognizeGeometry_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RecognizeGeometry\(string, ref TExecuteContext\)

```csharp
TMachineKitRecognitionStatus RecognizeGeometry(string ComponentID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_Reload_CAMIPC_ExecuteContext_TExecuteContext__"></a> Reload\(ref TExecuteContext\)

```csharp
void Reload(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_RemoveSocketConnection_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveSocketConnection\(string, string, string, ref TExecuteContext\)

```csharp
void RemoveSocketConnection(string ComponentID, string SocketID, string ConnectionID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_Save_CAMIPC_ExecuteContext_TExecuteContext__"></a> Save\(ref TExecuteContext\)

```csharp
void Save(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetComponentModel_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetComponentModel\(string, string, ref TExecuteContext\)

```csharp
void SetComponentModel(string ComponentID, string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetComponentOption_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetComponentOption\(string, string, string, ref TExecuteContext\)

```csharp
void SetComponentOption(string ComponentID, string Key, string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetConnectionCode_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetConnectionCode\(string, string, ref TExecuteContext\)

```csharp
void SetConnectionCode(string Id, string Code, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Code` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetModelMatrix_System_String_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModelMatrix\(string, TST3DMatrix, ref TExecuteContext\)

```csharp
void SetModelMatrix(string ComponentID, TST3DMatrix Matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetModelPartRole_System_String_System_String_CAMAPI_MachineKit_TMachineKitModelPartRole_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModelPartRole\(string, string, TMachineKitModelPartRole, ref TExecuteContext\)

```csharp
void SetModelPartRole(string ComponentID, string PartPath, TMachineKitModelPartRole Role, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PartPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Role` [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetName_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetName\(string, string, ref TExecuteContext\)

```csharp
void SetName(string Id, string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetParameter_System_String_System_String_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetParameter\(string, string, double, ref TExecuteContext\)

```csharp
void SetParameter(string Id, string Key, double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetPlug_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPlug\(string, string, ref TExecuteContext\)

```csharp
void SetPlug(string ComponentID, string ConnectionID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SetSocket_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSocket\(string, string, string, ref TExecuteContext\)

```csharp
void SetSocket(string ComponentID, string SocketID, string ConnectionID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ComponentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SocketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKit_SyncConnection_CAMIPC_MachineKit_ICamIpcMachineKit_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SyncConnection\(ICamIpcMachineKit, string, string, ref TExecuteContext\)

```csharp
void SyncConnection(ICamIpcMachineKit Source, string SourceID, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Source` [ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)

`SourceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

