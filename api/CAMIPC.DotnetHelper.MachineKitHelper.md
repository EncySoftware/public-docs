# <a id="CAMIPC_DotnetHelper_MachineKitHelper"></a> Class MachineKitHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Detached .mKit editing over IPC. Dispose every returned wrapper; saving is always explicit.
Mirrors CAMAPI.DotnetHelper.MachineKitHelper

```csharp
public static class MachineKitHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineKitHelper](CAMIPC.DotnetHelper.MachineKitHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_AddSocketConnection_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_System_String_"></a> AddSocketConnection\(ComWrapper<ICamIpcMachineKit\>, string, string, string\)

Add a connection to a socket

```csharp
public static void AddSocketConnection(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string socketID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_Close_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> Close\(ComWrapper<ICamIpcMachineKit\>\)

Discard unsaved changes. Dispose the wrapper separately

```csharp
public static void Close(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CopyFrom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> CopyFrom\(ComWrapper<ICamIpcMachineKit\>, ComWrapper<ICamIpcMachineKit\>, string\)

Clone a component/connection of another kit with its dependencies; returns the new ID

```csharp
public static string CopyFrom(this ComWrapper<ICamIpcMachineKit> kit, ComWrapper<ICamIpcMachineKit> source, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateComponent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_"></a> CreateComponent\(ComWrapper<ICamIpcMachineKit\>, TMachineKitComponentType, string\)

Create a standalone component of the specified type and name

```csharp
public static string CreateComponent(this ComWrapper<ICamIpcMachineKit> kit, TMachineKitComponentType type, string name = "")
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateComponentFromModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_CAMAPI_MachineKit_TMachineKitRecognitionStatus__"></a> CreateComponentFromModel\(ComWrapper<ICamIpcMachineKit\>, string, string, out TMachineKitRecognitionStatus\)

Import a model without choosing a family. Recognition selects the supported component family

```csharp
public static string CreateComponentFromModel(this ComWrapper<ICamIpcMachineKit> kit, string name, string fileName, out TMachineKitRecognitionStatus recognitionStatus)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateComponentFromModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> CreateComponentFromModel\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Import a model without choosing a family

```csharp
public static string CreateComponentFromModel(this ComWrapper<ICamIpcMachineKit> kit, string name, string fileName)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateComponentWithModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_"></a> CreateComponentWithModel\(ComWrapper<ICamIpcMachineKit\>, TMachineKitComponentType, string, string, bool\)

Import owned STEP/IGES geometry for a FlexAdapter or a custom tool. The requested family never changes

```csharp
public static string CreateComponentWithModel(this ComWrapper<ICamIpcMachineKit> kit, TMachineKitComponentType type, string name, string fileName, bool runRecognition = false)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`runRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateComponentWithModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_CAMAPI_MachineKit_TMachineKitRecognitionStatus__"></a> CreateComponentWithModel\(ComWrapper<ICamIpcMachineKit\>, TMachineKitComponentType, string, string, bool, out TMachineKitRecognitionStatus\)

Import owned STEP/IGES geometry for a FlexAdapter or a custom tool, with the recognition outcome

```csharp
public static string CreateComponentWithModel(this ComWrapper<ICamIpcMachineKit> kit, TMachineKitComponentType type, string name, string fileName, bool runRecognition, out TMachineKitRecognitionStatus recognitionStatus)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`runRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateConnection_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_MachineKit_TMachineKitConnectionType_System_String_"></a> CreateConnection\(ComWrapper<ICamIpcMachineKit\>, TMachineKitConnectionType, string\)

Create a standalone connection of the specified type and name

```csharp
public static string CreateConnection(this ComWrapper<ICamIpcMachineKit> kit, TMachineKitConnectionType type, string name = "")
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`type` [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_CreateKit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKitManager__System_String_"></a> CreateKit\(ComWrapper<ICamIpcMachineKitManager\>, string\)

Create an empty in-memory kit. The .mKit path must not exist; Save creates it

```csharp
public static ComWrapper<ICamIpcMachineKit> CreateKit(this ComWrapper<ICamIpcMachineKitManager> manager, string fileName)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKitManager](CAMIPC.MachineKit.ICamIpcMachineKitManager.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_DeleteComponent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> DeleteComponent\(ComWrapper<ICamIpcMachineKit\>, string\)

Delete a component

```csharp
public static void DeleteComponent(this ComWrapper<ICamIpcMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_DeleteConnection_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> DeleteConnection\(ComWrapper<ICamIpcMachineKit\>, string\)

Delete a connection. Fails if a component still references it

```csharp
public static void DeleteConnection(this ComWrapper<ICamIpcMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_FileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> FileName\(ComWrapper<ICamIpcMachineKit\>\)

Path of the .mKit file

```csharp
public static string FileName(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetComponentModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetComponentModel\(ComWrapper<ICamIpcMachineKit\>, string\)

Model resource ID, or the empty string when no model is assigned

```csharp
public static string GetComponentModel(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetComponentOption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> GetComponentOption\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Value of a structural option

```csharp
public static string GetComponentOption(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string key)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetComponentOptionValues_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> GetComponentOptionValues\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Allowed stable option values

```csharp
public static IReadOnlyList<string> GetComponentOptionValues(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string key)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetComponentOptions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetComponentOptions\(ComWrapper<ICamIpcMachineKit\>, string\)

Stable nonnumeric option keys

```csharp
public static IReadOnlyList<string> GetComponentOptions(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetComponentType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetComponentType\(ComWrapper<ICamIpcMachineKit\>, string\)

Type of a component

```csharp
public static TMachineKitComponentType GetComponentType(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetComponents_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> GetComponents\(ComWrapper<ICamIpcMachineKit\>\)

Snapshot of local component IDs

```csharp
public static IReadOnlyList<string> GetComponents(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetConnectionCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetConnectionCode\(ComWrapper<ICamIpcMachineKit\>, string\)

Code of a connection

```csharp
public static string GetConnectionCode(this ComWrapper<ICamIpcMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetConnectionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetConnectionType\(ComWrapper<ICamIpcMachineKit\>, string\)

Type of a connection

```csharp
public static TMachineKitConnectionType GetConnectionType(this ComWrapper<ICamIpcMachineKit> kit, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetConnections_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> GetConnections\(ComWrapper<ICamIpcMachineKit\>\)

Snapshot of local connection IDs

```csharp
public static IReadOnlyList<string> GetConnections(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetModelBodyCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetModelBodyCount\(ComWrapper<ICamIpcMachineKit\>, string\)

Nonempty geometry body count of the model

```csharp
public static int GetModelBodyCount(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetModelMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetModelMatrix\(ComWrapper<ICamIpcMachineKit\>, string\)

Model-to-component rigid matrix

```csharp
public static TST3DMatrix GetModelMatrix(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetModelPartRole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> GetModelPartRole\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Role of a model part

```csharp
public static TMachineKitModelPartRole GetModelPartRole(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string partPath)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`partPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetModelParts_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetModelParts\(ComWrapper<ICamIpcMachineKit\>, string\)

Part paths of the current model snapshot

```csharp
public static IReadOnlyList<string> GetModelParts(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetName\(ComWrapper<ICamIpcMachineKit\>, string\)

Display name of a component or connection

```csharp
public static string GetName(this ComWrapper<ICamIpcMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetParameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> GetParameter\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Native definition value of a parameter

```csharp
public static double GetParameter(this ComWrapper<ICamIpcMachineKit> kit, string id, string key)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetParameters_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetParameters\(ComWrapper<ICamIpcMachineKit\>, string\)

Stable numeric parameter keys

```csharp
public static IReadOnlyList<string> GetParameters(this ComWrapper<ICamIpcMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetPlug_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetPlug\(ComWrapper<ICamIpcMachineKit\>, string\)

Connection of the component plug, or the empty string when no plug is assigned

```csharp
public static string GetPlug(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetRemoteID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetRemoteID\(ComWrapper<ICamIpcMachineKit\>, string\)

Origin/revision ID. Unlike the local ID, it may change after editing

```csharp
public static string GetRemoteID(this ComWrapper<ICamIpcMachineKit> kit, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetSocketConnections_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> GetSocketConnections\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Connections assigned to a socket

```csharp
public static IReadOnlyList<string> GetSocketConnections(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string socketID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetSockets_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetSockets\(ComWrapper<ICamIpcMachineKit\>, string\)

Stable socket keys declared by the component definition

```csharp
public static IReadOnlyList<string> GetSockets(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetSupportedComponentTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKitManager__"></a> GetSupportedComponentTypes\(ComWrapper<ICamIpcMachineKitManager\>\)

Supported standalone component types

```csharp
public static IReadOnlyList<TMachineKitComponentType> GetSupportedComponentTypes(this ComWrapper<ICamIpcMachineKitManager> manager)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKitManager](CAMIPC.MachineKit.ICamIpcMachineKitManager.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetSupportedConnectionTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKitManager__"></a> GetSupportedConnectionTypes\(ComWrapper<ICamIpcMachineKitManager\>\)

Supported standalone connection types

```csharp
public static IReadOnlyList<TMachineKitConnectionType> GetSupportedConnectionTypes(this ComWrapper<ICamIpcMachineKitManager> manager)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKitManager](CAMIPC.MachineKit.ICamIpcMachineKitManager.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_GetToolSubtype_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> GetToolSubtype\(ComWrapper<ICamIpcMachineKit\>, string\)

Subtype of the actual cutting/insert part. None denotes a non-tool component

```csharp
public static TMachineKitComponentType GetToolSubtype(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_ImportConnection_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> ImportConnection\(ComWrapper<ICamIpcMachineKit\>, ComWrapper<ICamIpcMachineKit\>, string\)

Copies a connection from another kit keeping its ID

```csharp
public static void ImportConnection(this ComWrapper<ICamIpcMachineKit> kit, ComWrapper<ICamIpcMachineKit> source, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> IsClosed\(ComWrapper<ICamIpcMachineKit\>\)

True after Close

```csharp
public static bool IsClosed(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_IsModified_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> IsModified\(ComWrapper<ICamIpcMachineKit\>\)

True when the session has unsaved changes, and when the session fails to tell

```csharp
public static bool IsModified(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_IsReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> IsReadOnly\(ComWrapper<ICamIpcMachineKit\>\)

True when the session cannot be changed

```csharp
public static bool IsReadOnly(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_OpenKit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKitManager__System_String_System_Boolean_"></a> OpenKit\(ComWrapper<ICamIpcMachineKitManager\>, string, bool\)

Open one .mKit file. Files containing constructions or future versions are rejected

```csharp
public static ComWrapper<ICamIpcMachineKit> OpenKit(this ComWrapper<ICamIpcMachineKitManager> manager, string fileName, bool readOnly = true)
```

#### Parameters

`manager` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKitManager](CAMIPC.MachineKit.ICamIpcMachineKitManager.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`readOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_RecognizeGeometry_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_"></a> RecognizeGeometry\(ComWrapper<ICamIpcMachineKit\>, string\)

Recognize an owned model, preserving local ID, user port assignments and edited matrices

```csharp
public static TMachineKitRecognitionStatus RecognizeGeometry(this ComWrapper<ICamIpcMachineKit> kit, string componentID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_Reload_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> Reload\(ComWrapper<ICamIpcMachineKit\>\)

Reload the last saved state, discarding unsaved changes

```csharp
public static void Reload(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_RemoveSocketConnection_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_System_String_"></a> RemoveSocketConnection\(ComWrapper<ICamIpcMachineKit\>, string, string, string\)

Remove a connection from a socket

```csharp
public static void RemoveSocketConnection(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string socketID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__"></a> Save\(ComWrapper<ICamIpcMachineKit\>\)

Write the session to its file

```csharp
public static void Save(this ComWrapper<ICamIpcMachineKit> kit)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetComponentModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> SetComponentModel\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Replace the geometry without changing the component ID, parameters, connections or model matrix

```csharp
public static void SetComponentModel(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string fileName)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetComponentOption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_System_String_"></a> SetComponentOption\(ComWrapper<ICamIpcMachineKit\>, string, string, string\)

Change a structural option and normalize the component parameters

```csharp
public static void SetComponentOption(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string key, string optionValue)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`optionValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetConnectionCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> SetConnectionCode\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Set the code of a connection

```csharp
public static void SetConnectionCode(this ComWrapper<ICamIpcMachineKit> kit, string id, string code)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`code` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetModelMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_STTypes_TST3DMatrix_"></a> SetModelMatrix\(ComWrapper<ICamIpcMachineKit\>, string, TST3DMatrix\)

Set the model-to-component rigid matrix

```csharp
public static void SetModelMatrix(this ComWrapper<ICamIpcMachineKit> kit, string componentID, TST3DMatrix matrix)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetModelPartRole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_CAMAPI_MachineKit_TMachineKitModelPartRole_"></a> SetModelPartRole\(ComWrapper<ICamIpcMachineKit\>, string, string, TMachineKitModelPartRole\)

Reassign a part without changing other components that share the original resource

```csharp
public static void SetModelPartRole(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string partPath, TMachineKitModelPartRole role)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`partPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`role` [TMachineKitModelPartRole](CAMAPI.MachineKit.TMachineKitModelPartRole.md)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> SetName\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Rename a component or connection

```csharp
public static void SetName(this ComWrapper<ICamIpcMachineKit> kit, string id, string name)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetParameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_System_Double_"></a> SetParameter\(ComWrapper<ICamIpcMachineKit\>, string, string, double\)

Set a parameter. Component edits apply core constraints

```csharp
public static void SetParameter(this ComWrapper<ICamIpcMachineKit> kit, string id, string key, double number)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`number` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetPlug_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> SetPlug\(ComWrapper<ICamIpcMachineKit\>, string, string\)

Assigns a connection, or clears the plug with the empty string

```csharp
public static void SetPlug(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SetSocket_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_System_String_"></a> SetSocket\(ComWrapper<ICamIpcMachineKit\>, string, string, string\)

Replace the socket list with one connection, or clear it with the empty string

```csharp
public static void SetSocket(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string socketID, string connectionID)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`socketID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_SyncConnection_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_"></a> SyncConnection\(ComWrapper<ICamIpcMachineKit\>, ComWrapper<ICamIpcMachineKit\>, string, string\)

Replaces the definition of connection id with connection sourceId of another kit

```csharp
public static void SyncConnection(this ComWrapper<ICamIpcMachineKit> kit, ComWrapper<ICamIpcMachineKit> source, string sourceId, string id)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`sourceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_TryCreateComponent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateComponent\(ComWrapper<ICamIpcMachineKit\>, TMachineKitComponentType, string, out string, out TResultStatus\)

Create a component without throwing; false and the status when it fails

```csharp
public static bool TryCreateComponent(this ComWrapper<ICamIpcMachineKit> kit, TMachineKitComponentType type, string name, out string componentID, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_TryCreateComponentFromModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_System_String__CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateComponentFromModel\(ComWrapper<ICamIpcMachineKit\>, string, string, out string, out TMachineKitRecognitionStatus, out TResultStatus\)

Import a model without choosing a family and without throwing; false and the status when it fails

```csharp
public static bool TryCreateComponentFromModel(this ComWrapper<ICamIpcMachineKit> kit, string name, string fileName, out string componentID, out TMachineKitRecognitionStatus recognitionStatus, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_TryCreateComponentWithModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__CAMAPI_MachineKit_TMachineKitComponentType_System_String_System_String_System_Boolean_System_String__CAMAPI_MachineKit_TMachineKitRecognitionStatus__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateComponentWithModel\(ComWrapper<ICamIpcMachineKit\>, TMachineKitComponentType, string, string, bool, out string, out TMachineKitRecognitionStatus, out TResultStatus\)

Import owned STEP/IGES geometry for a FlexAdapter or a custom tool without throwing; false and the status
when it fails

```csharp
public static bool TryCreateComponentWithModel(this ComWrapper<ICamIpcMachineKit> kit, TMachineKitComponentType type, string name, string fileName, bool runRecognition, out string componentID, out TMachineKitRecognitionStatus recognitionStatus, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`type` [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`runRecognition` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`recognitionStatus` [TMachineKitRecognitionStatus](CAMAPI.MachineKit.TMachineKitRecognitionStatus.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineKitHelper_TrySetComponentModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineKit_ICamIpcMachineKit__System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetComponentModel\(ComWrapper<ICamIpcMachineKit\>, string, string, out TResultStatus\)

Replace the geometry without throwing; false and the status when it fails

```csharp
public static bool TrySetComponentModel(this ComWrapper<ICamIpcMachineKit> kit, string componentID, string fileName, out TResultStatus status)
```

#### Parameters

`kit` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)\>

`componentID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

