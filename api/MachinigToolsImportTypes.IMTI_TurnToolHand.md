# <a id="MachinigToolsImportTypes_IMTI_TurnToolHand"></a> Interface IMTI\_TurnToolHand

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("C7F498EB-A2B6-4E28-92EE-D3DE987C55A1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_TurnToolHand
```

## Properties

### <a id="MachinigToolsImportTypes_IMTI_TurnToolHand_Hand"></a> Hand

```csharp
TMTI_Hand Hand { get; set; }
```

#### Property Value

 [TMTI\_Hand](MachinigToolsImportTypes.TMTI\_Hand.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_TurnToolHand_IsHandApplicable_MachinigToolsImportTypes_TMTI_Hand_"></a> IsHandApplicable\(TMTI\_Hand\)

```csharp
bool IsHandApplicable(TMTI_Hand HandType)
```

#### Parameters

`HandType` [TMTI\_Hand](MachinigToolsImportTypes.TMTI\_Hand.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

