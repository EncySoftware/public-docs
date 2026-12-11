# <a id="CAMAPI_MachineKit_ICamApiMachineKitManager"></a> Interface ICamApiMachineKitManager

Namespace: [CAMAPI.MachineKit](CAMAPI.MachineKit.md)  
Assembly: CAMAPI.MachineKit.dll  

```csharp
[Guid("3C32CDD2-49B8-4583-8573-EAC3FD0D3F6C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineKitManager
```

## Methods

### <a id="CAMAPI_MachineKit_ICamApiMachineKitManager_CreateKit_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateKit\(string, out TResultStatus\)

```csharp
ICamApiMachineKit CreateKit(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKitManager_GetSupportedComponentTypes_CAMAPI_ResultStatus_TResultStatus__"></a> GetSupportedComponentTypes\(out TResultStatus\)

```csharp
ICamApiMachineKitComponentTypes GetSupportedComponentTypes(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineKitComponentTypes](CAMAPI.MachineKit.ICamApiMachineKitComponentTypes.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKitManager_GetSupportedConnectionTypes_CAMAPI_ResultStatus_TResultStatus__"></a> GetSupportedConnectionTypes\(out TResultStatus\)

```csharp
ICamApiMachineKitConnectionTypes GetSupportedConnectionTypes(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineKitConnectionTypes](CAMAPI.MachineKit.ICamApiMachineKitConnectionTypes.md)

### <a id="CAMAPI_MachineKit_ICamApiMachineKitManager_OpenKit_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> OpenKit\(string, bool, out TResultStatus\)

```csharp
ICamApiMachineKit OpenKit(string FileName, bool ReadOnly, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ReadOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineKit](CAMAPI.MachineKit.ICamApiMachineKit.md)

