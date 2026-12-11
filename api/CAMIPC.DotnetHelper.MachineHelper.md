# <a id="CAMIPC_DotnetHelper_MachineHelper"></a> Class MachineHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md).

```csharp
public static class MachineHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineHelper](CAMIPC.DotnetHelper.MachineHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineHelper_CreateEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachine__"></a> CreateEvaluator\(ComWrapper<ICamIpcMachine\>\)

Create a standalone kinematic solver over this machine. Seed it with
<code>ICamIpcTechOperation.InitMachineEvaluator</code> before solving positions.

```csharp
public static ComWrapper<ICamIpcMachineEvaluator> CreateEvaluator(this ComWrapper<ICamIpcMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

### <a id="CAMIPC_DotnetHelper_MachineHelper_XMLProp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachine__"></a> XMLProp\(ComWrapper<ICamIpcMachine\>\)

XML of the machine, the one the [Machine](CAMIPC.Machine.md) setup tab edits. Changes reach the built machine after
<code>ICamIpcProject.LoadMachineFromXmlProp</code>.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> XMLProp(this ComWrapper<ICamIpcMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

