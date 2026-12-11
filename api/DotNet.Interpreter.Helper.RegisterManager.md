# <a id="DotNet_Interpreter_Helper_RegisterManager"></a> Class RegisterManager

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class responsible for working with a list of registers.
Implements the [INCT\_RegisterList](STNCInterpreter.INCT_RegisterList.md) interface.

```csharp
public sealed class RegisterManager : INCT_RegisterList
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md)

#### Implements

[INCT\_RegisterList](STNCInterpreter.INCT_RegisterList.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Remarks

Constructor that initializes the register list with an axis movement command.

## Constructors

### <a id="DotNet_Interpreter_Helper_RegisterManager__ctor_DotNet_Interpreter_Helper_RegisterCommandHandler_"></a> RegisterManager\(RegisterCommandHandler\)

Class responsible for working with a list of registers.
Implements the [INCT\_RegisterList](STNCInterpreter.INCT_RegisterList.md) interface.

```csharp
public RegisterManager(RegisterCommandHandler axisMoveCommandHandler)
```

#### Parameters

`axisMoveCommandHandler` [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)

Handler for the axis movement command.

#### Remarks

Constructor that initializes the register list with an axis movement command.

## Fields

### <a id="DotNet_Interpreter_Helper_RegisterManager_OnLinkAdded"></a> OnLinkAdded

Event for adding a connection between a register index in the system and a register in the local list.

```csharp
public RegisterManager.RegisterLinkAddedHandler OnLinkAdded
```

#### Field Value

 [RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md).[RegisterLinkAddedHandler](DotNet.Interpreter.Helper.RegisterManager.RegisterLinkAddedHandler.md)

## Properties

### <a id="DotNet_Interpreter_Helper_RegisterManager_Count"></a> Count

Number of registers in the list.

```csharp
public int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_RegisterManager_Item_System_Int32_"></a> this\[int\]

Indexer for accessing registers.

```csharp
public INCT_Register this[int index] { get; }
```

#### Property Value

 [INCT\_Register](STNCInterpreter.INCT_Register.md)

## Methods

### <a id="DotNet_Interpreter_Helper_RegisterManager_AddArgument_System_String_System_String_System_String_DotNet_Interpreter_Helper_RegisterCommandHandler_System_Double___System_String_STNCInterpreter_TNCSign_STNCInterpreter_TNCPoint_System_Int32_System_Int32_System_Boolean_System_Boolean_STNCInterpreter_TNCValueAvailType_System_Boolean_"></a> AddArgument\(string, string, string, RegisterCommandHandler?, double\[\], string, TNCSign, TNCPoint, int, int, bool, bool, TNCValueAvailType, bool\)

Adds an argument register to the list.

```csharp
public void AddArgument(string address, string name, string comment, RegisterCommandHandler? command = null, double[] values = null, string id = "", TNCSign sign = TNCSign.sgnMinus, TNCPoint point = TNCPoint.pntAlwaysPoint, int beforePoint = 5, int afterPoint = 3, bool isLeadingZeros = false, bool isTrailingZeroes = false, TNCValueAvailType valueAvailability = TNCValueAvailType.vatValue, bool isModal = false)
```

#### Parameters

`address` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) address.

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique register name.

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) comment.

`command` [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)?

Executable command handler.

`values` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

List of register values.

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) identifier in the machine kinematic schema.

`sign` [TNCSign](STNCInterpreter.TNCSign.md)

[Register](DotNet.Interpreter.Helper.Register.md) sign type (unsigned / negative only / positive and negative).

`point` [TNCPoint](STNCInterpreter.TNCPoint.md)

[Register](DotNet.Interpreter.Helper.Register.md) decimal point type (no point / point may or may not be present / point always present).

`beforePoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits before the decimal point.

`afterPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits after the decimal point.

`isLeadingZeros` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of leading zeros.

`isTrailingZeroes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of trailing (non-significant) zeros.

`valueAvailability` [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

[Register](DotNet.Interpreter.Helper.Register.md) type (register consists of address and value / register consists of address only / register may consist of either address only or address and value).

`isModal` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating register modality.

### <a id="DotNet_Interpreter_Helper_RegisterManager_AddAuxFunction_System_String_System_String_System_String_System_Double___DotNet_Interpreter_Helper_RegisterCommandHandler_System_String_STNCInterpreter_TNCSign_STNCInterpreter_TNCPoint_System_Int32_System_Int32_System_Boolean_System_Boolean_STNCInterpreter_TNCValueAvailType_System_Boolean_"></a> AddAuxFunction\(string, string, string, double\[\], RegisterCommandHandler?, string, TNCSign, TNCPoint, int, int, bool, bool, TNCValueAvailType, bool\)

Adds an auxiliary function register to the list.

```csharp
public void AddAuxFunction(string address, string name, string comment, double[] values, RegisterCommandHandler? command, string id = "", TNCSign sign = TNCSign.sgnNoSign, TNCPoint point = TNCPoint.pntNoPoint, int beforePoint = 2, int afterPoint = 0, bool isLeadingZeros = true, bool isTrailingZeroes = false, TNCValueAvailType valueAvailability = TNCValueAvailType.vatValue, bool isModal = true)
```

#### Parameters

`address` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) address.

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique register name.

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) comment.

`values` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

List of register values.

`command` [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)?

Executable command handler.

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) identifier in the machine kinematic schema.

`sign` [TNCSign](STNCInterpreter.TNCSign.md)

[Register](DotNet.Interpreter.Helper.Register.md) sign type (unsigned / negative only / positive and negative).

`point` [TNCPoint](STNCInterpreter.TNCPoint.md)

[Register](DotNet.Interpreter.Helper.Register.md) decimal point type (no point / point may or may not be present / point always present).

`beforePoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits before the decimal point.

`afterPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits after the decimal point.

`isLeadingZeros` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of leading zeros.

`isTrailingZeroes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of trailing (non-significant) zeros.

`valueAvailability` [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

[Register](DotNet.Interpreter.Helper.Register.md) type (register consists of address and value / register consists of address only / register may consist of either address only or address and value).

`isModal` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating register modality.

### <a id="DotNet_Interpreter_Helper_RegisterManager_AddLinearMotionRegister_STNCInterpreter_INCT_BaseReg_"></a> AddLinearMotionRegister\(INCT\_BaseReg\)

Adds a register linked to an axis for movements, if it is not already registered.

```csharp
public void AddLinearMotionRegister(INCT_BaseReg baseRegister)
```

#### Parameters

`baseRegister` [INCT\_BaseReg](STNCInterpreter.INCT_BaseReg.md)

System base register.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

If <code class="paramref">baseRegister</code> is null.

### <a id="DotNet_Interpreter_Helper_RegisterManager_AddPrepFunction_System_String_System_String_System_String_System_Double___DotNet_Interpreter_Helper_RegisterCommandHandler_System_String_STNCInterpreter_TNCSign_STNCInterpreter_TNCPoint_System_Int32_System_Int32_System_Boolean_System_Boolean_STNCInterpreter_TNCValueAvailType_System_Boolean_"></a> AddPrepFunction\(string, string, string, double\[\], RegisterCommandHandler?, string, TNCSign, TNCPoint, int, int, bool, bool, TNCValueAvailType, bool\)

Adds a preparatory function register to the list.

```csharp
public void AddPrepFunction(string address, string name, string comment, double[] values, RegisterCommandHandler? command, string id = "", TNCSign sign = TNCSign.sgnNoSign, TNCPoint point = TNCPoint.pntPoint, int beforePoint = 2, int afterPoint = 1, bool isLeadingZeros = false, bool isTrailingZeroes = false, TNCValueAvailType valueAvailability = TNCValueAvailType.vatValue, bool isModal = true)
```

#### Parameters

`address` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) address.

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique register name.

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) comment.

`values` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

List of register values.

`command` [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)?

Executable command handler.

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) identifier in the machine kinematic schema.

`sign` [TNCSign](STNCInterpreter.TNCSign.md)

[Register](DotNet.Interpreter.Helper.Register.md) sign type (unsigned / negative only / positive and negative).

`point` [TNCPoint](STNCInterpreter.TNCPoint.md)

[Register](DotNet.Interpreter.Helper.Register.md) decimal point type (no point / point may or may not be present / point always present).

`beforePoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits before the decimal point.

`afterPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits after the decimal point.

`isLeadingZeros` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of leading zeros.

`isTrailingZeroes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of trailing (non-significant) zeros.

`valueAvailability` [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

[Register](DotNet.Interpreter.Helper.Register.md) type (register consists of address and value / register consists of address only / register may consist of either address only or address and value).

`isModal` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating register modality.

### <a id="DotNet_Interpreter_Helper_RegisterManager_AddRegister_System_String_System_String_System_String_System_String_STNCInterpreter_TNCSign_STNCInterpreter_TNCPoint_System_Int32_System_Int32_System_Boolean_System_Boolean_STNCInterpreter_TNCValueAvailType_System_Double___System_Boolean_DotNet_Interpreter_Helper_RegisterCommandHandler_"></a> AddRegister\(string, string, string, string, TNCSign, TNCPoint, int, int, bool, bool, TNCValueAvailType, double\[\], bool, RegisterCommandHandler\)

Adds a new register to the list.

```csharp
public void AddRegister(string address, string id, string name, string comment, TNCSign sign, TNCPoint point, int beforePoint, int afterPoint, bool isLeadingZeros, bool isTrailingZeroes, TNCValueAvailType valueAvailability, double[] values, bool isModal, RegisterCommandHandler command)
```

#### Parameters

`address` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) address.

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) identifier in the machine kinematic schema.

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique register name.

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) comment.

`sign` [TNCSign](STNCInterpreter.TNCSign.md)

[Register](DotNet.Interpreter.Helper.Register.md) sign type (unsigned / negative only / positive and negative).

`point` [TNCPoint](STNCInterpreter.TNCPoint.md)

[Register](DotNet.Interpreter.Helper.Register.md) decimal point type (no point / point may or may not be present / point always present).

`beforePoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits before the decimal point.

`afterPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits after the decimal point.

`isLeadingZeros` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of leading zeros.

`isTrailingZeroes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of trailing (non-significant) zeros.

`valueAvailability` [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

[Register](DotNet.Interpreter.Helper.Register.md) type (register consists of address and value / register consists of address only / register may consist of either address only or address and value).

`values` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

List of register values.

`isModal` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating register modality.

`command` [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)

Executable command.

### <a id="DotNet_Interpreter_Helper_RegisterManager_ExecuteRegisterCommand_STNCInterpreter_INCT_BaseReg_"></a> ExecuteRegisterCommand\(INCT\_BaseReg\)

Executes the command linked to the base register.

```csharp
public void ExecuteRegisterCommand(INCT_BaseReg baseRegister)
```

#### Parameters

`baseRegister` [INCT\_BaseReg](STNCInterpreter.INCT_BaseReg.md)

Base register for which the command is executed.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

If <code class="paramref">baseRegister</code> is null.

### <a id="DotNet_Interpreter_Helper_RegisterManager_Finalize"></a> \~RegisterManager\(\)

Destructor for the [RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md) class.

```csharp
protected ~RegisterManager()
```

### <a id="DotNet_Interpreter_Helper_RegisterManager_Initialize_STNCInterpreter_INCT_SysState_"></a> Initialize\(INCT\_SysState\)

Initializes the list of registers, linking them to base system registers.

```csharp
public void Initialize(INCT_SysState systemState)
```

#### Parameters

`systemState` [INCT\_SysState](STNCInterpreter.INCT_SysState.md)

System state interface.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

If <code class="paramref">systemState</code> is null.

### <a id="DotNet_Interpreter_Helper_RegisterManager_ItemByName_System_String_"></a> ItemByName\(string\)

Returns a register by name.

```csharp
public Register ItemByName(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) name.

#### Returns

 [Register](DotNet.Interpreter.Helper.Register.md)

Found register or <code>null</code> if not found.

### <a id="DotNet_Interpreter_Helper_RegisterManager_ItemBySystemStateIndex_System_Int32_"></a> ItemBySystemStateIndex\(int\)

Returns a register by its system index.

```csharp
public Register ItemBySystemStateIndex(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

[Register](DotNet.Interpreter.Helper.Register.md) index in the system.

#### Returns

 [Register](DotNet.Interpreter.Helper.Register.md)

Found register or <code>null</code> if not found.

### <a id="DotNet_Interpreter_Helper_RegisterManager_UpdateEmptyValue_STNCInterpreter_INCT_BaseReg_System_String_"></a> UpdateEmptyValue\(INCT\_BaseReg, string\)

Updates the value of a base register if it is empty and if the register type allows it.

```csharp
public void UpdateEmptyValue(INCT_BaseReg baseRegister, string value)
```

#### Parameters

`baseRegister` [INCT\_BaseReg](STNCInterpreter.INCT_BaseReg.md)

Base register.

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

New value to be set.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

If <code class="paramref">baseRegister</code> or <code class="paramref">value</code> is null.

