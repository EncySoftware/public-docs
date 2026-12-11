# <a id="CAMIPC_DotnetHelper"></a> Namespace CAMIPC.DotnetHelper

### Classes

 [ApplicationHelper](CAMIPC.DotnetHelper.ApplicationHelper.md)

Helper functions for [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

 [ApplicationListHelper](CAMIPC.DotnetHelper.ApplicationListHelper.md)

Helper functions for [ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)

 [ApplicationMainFormHelper](CAMIPC.DotnetHelper.ApplicationMainFormHelper.md)

Helper functions for [ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)

 [ApproachReturnCommandHelper](CAMIPC.DotnetHelper.ApproachReturnCommandHelper.md)

Helper methods for [ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md). Position type, axis mode and
axis kind are integers mirroring the CAMAPI enums TCamApiApproachReturnPositionType /
TCamApiApproachReturnAxisMode / TCamApiApproachReturnAxisKind.

 [ApproachReturnRuleHelper](CAMIPC.DotnetHelper.ApproachReturnRuleHelper.md)

Helper methods for [ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)

 [AreaModelItemHelper](CAMIPC.DotnetHelper.AreaModelItemHelper.md)

Helper methods for [ICamIpcAreaModelItem](CAMIPC.ModelFormerTypes.ICamIpcAreaModelItem.md)

 [BaseSurfaceHelper](CAMIPC.DotnetHelper.BaseSurfaceHelper.md)

Helper methods for [ICamIpcBaseSurface](CAMIPC.ModelFormerTypes.ICamIpcBaseSurface.md)

 [BossHoleProbingCycleHelper](CAMIPC.DotnetHelper.BossHoleProbingCycleHelper.md)

Helper methods for [ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md), [ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)
and [ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md).

 [BoxPrimitiveModelItemHelper](CAMIPC.DotnetHelper.BoxPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

 [CamApiApplicationHelper](CAMIPC.DotnetHelper.CamApiApplicationHelper.md)

Helper methods for [ICamApiApplication](CAMAPI.Application.ICamApiApplication.md) that give CAMIPC objects

 [CastingPrimitiveModelItemHelper](CAMIPC.DotnetHelper.CastingPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcCastingPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCastingPrimitiveModelItem.md)

 [CoEdgeHelper](CAMIPC.DotnetHelper.CoEdgeHelper.md)

Helper functions for [ICamIpcCoEdge](CAMIPC.SurfaceTypes.ICamIpcCoEdge.md)

 [CoEdgeIteratorHelper](CAMIPC.DotnetHelper.CoEdgeIteratorHelper.md)

Helper functions for [ICamIpcCoEdgeIterator](CAMIPC.SurfaceTypes.ICamIpcCoEdgeIterator.md)

 [Curve2DModelItemHelper](CAMIPC.DotnetHelper.Curve2DModelItemHelper.md)

Helper methods for [ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)

 [Curve2DModelItemWithBridgesHelper](CAMIPC.DotnetHelper.Curve2DModelItemWithBridgesHelper.md)

Helper methods for [ICamIpcCurve2DModelItemWithBridges](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItemWithBridges.md) —
mixin on a 2D curve model item giving typed access to the list of bridges
(tabs) placed on this curve. Obtain via [AsWithBridges(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.Curve2DModelItemWithBridgesHelper.md#CAMIPC_DotnetHelper_Curve2DModelItemWithBridgesHelper_AsWithBridges_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from
an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md) returned by the curve2D former.
Mirrors ICamApiCurve2DModelItemWithBridges.

 [CurveBridgeModelItemHelper](CAMIPC.DotnetHelper.CurveBridgeModelItemHelper.md)

Helper methods for [ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md) — a single bridge (tab)
on a 2D curve model item. Obtain via
[GetBridge(ComWrapper\<ICamIpcCurve2DModelItemWithBridges\>, int)](CAMIPC.DotnetHelper.Curve2DModelItemWithBridgesHelper.md#CAMIPC_DotnetHelper_Curve2DModelItemWithBridgesHelper_GetBridge_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges__System_Int32_) or
[AddBridge(ComWrapper\<ICamIpcCurve2DModelItemWithBridges\>, double)](CAMIPC.DotnetHelper.Curve2DModelItemWithBridgesHelper.md#CAMIPC_DotnetHelper_Curve2DModelItemWithBridgesHelper_AddBridge_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges__System_Double_).

 [CylinderPrimitiveModelItemHelper](CAMIPC.DotnetHelper.CylinderPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

 [DoubleTripleWallProbingCycleHelper](CAMIPC.DotnetHelper.DoubleTripleWallProbingCycleHelper.md)

Helper methods for [ICamIpcDoubleWallInternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcDoubleWallInternalCornerCycle.md),
[ICamIpcDoubleWallExternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcDoubleWallExternalCornerCycle.md),
[ICamIpcTripleWallInternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcTripleWallInternalCornerCycle.md) and
[ICamIpcTripleWallExternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcTripleWallExternalCornerCycle.md).

 [DriveFaceModelItemHelper](CAMIPC.DotnetHelper.DriveFaceModelItemHelper.md)

Helper methods for [ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)

 [EdgeAnalyzerHelper](CAMIPC.DotnetHelper.EdgeAnalyzerHelper.md)

Helper functions for [ICamIpcEdgeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcEdgeAnalyzer.md)

 [EdgeFaceInfoHelper](CAMIPC.DotnetHelper.EdgeFaceInfoHelper.md)

Helper functions for [ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)

 [EdgeFaceInfoListHelper](CAMIPC.DotnetHelper.EdgeFaceInfoListHelper.md)

Helper functions for [ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)

 [EdgeHelper](CAMIPC.DotnetHelper.EdgeHelper.md)

Helper functions for [ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)

 [EmptyWorkpieceModelItemHelper](CAMIPC.DotnetHelper.EmptyWorkpieceModelItemHelper.md)

Helper methods for [ICamIpcEmptyWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcEmptyWorkpieceModelItem.md)

 [ExtensionLibraryBuildDiagnosticHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuildDiagnosticHelper.md)

Helper methods for [ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)

 [ExtensionLibraryBuildDiagnosticListHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuildDiagnosticListHelper.md)

Helper methods for [ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)

 [ExtensionLibraryBuildHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuildHelper.md)

Helper methods for [ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)

 [ExtensionLibraryBuilderHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuilderHelper.md)

Helper methods for [ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)

 [ExtensionLibraryInfoHelper](CAMIPC.DotnetHelper.ExtensionLibraryInfoHelper.md)

Helper functions for [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

 [ExtensionLibrarySettingsHelper](CAMIPC.DotnetHelper.ExtensionLibrarySettingsHelper.md)

Helper methods for [ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)

 [ExtensionManagerHelper](CAMIPC.DotnetHelper.ExtensionManagerHelper.md)

Helper functions for [IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)

 [ExtensionTypeGroupHelper](CAMIPC.DotnetHelper.ExtensionTypeGroupHelper.md)

Helper functions for [IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)

 [ExtensionTypeInfoGeomCLDataConverterHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoGeomCLDataConverterHelper.md)

Helper methods for [ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)

 [ExtensionTypeInfoHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoHelper.md)

Helper functions for [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

 [ExtensionTypeInfoMainTabHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoMainTabHelper.md)

Helper methods for [ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)

 [ExtensionTypeInfoModelFormerItemsHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoModelFormerItemsHelper.md)

Helper methods for [ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)

 [ExtensionTypeInfoUtilityHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoUtilityHelper.md)

Helper methods for [ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)

 [ExtensionTypeInfoUtilityRunnerHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoUtilityRunnerHelper.md)

Helper methods for [ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)

 [ExtensionVersionHelper](CAMIPC.DotnetHelper.ExtensionVersionHelper.md)

Helper methods for [ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)

 [ExtensionVersionListHelper](CAMIPC.DotnetHelper.ExtensionVersionListHelper.md)

Helper methods for [ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)

 [FaceHelper](CAMIPC.DotnetHelper.FaceHelper.md)

Helper functions for [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

 [FaceListBuilderHelper](CAMIPC.DotnetHelper.FaceListBuilderHelper.md)

Helper functions for [ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)

 [FaceListHelper](CAMIPC.DotnetHelper.FaceListHelper.md)

Helper functions for [ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)

 [FeatureFinderHelper](CAMIPC.DotnetHelper.FeatureFinderHelper.md)

Helper methods for [ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)

 [FeatureHelper](CAMIPC.DotnetHelper.FeatureHelper.md)

Helper methods for [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md) and specialised sub-interfaces.

 [FeatureListHelper](CAMIPC.DotnetHelper.FeatureListHelper.md)

Helper methods for [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

 [FiltersManagerHelper](CAMIPC.DotnetHelper.FiltersManagerHelper.md)

Helper methods for [ICamIpcFiltersManager](CAMIPC.ApplicationMainForm.ICamIpcFiltersManager.md)

 [FixtureComponentItemHelper](CAMIPC.DotnetHelper.FixtureComponentItemHelper.md)

Helper methods for [ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)

 [FixtureConnectorItemHelper](CAMIPC.DotnetHelper.FixtureConnectorItemHelper.md)

Helper methods for [ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)

 [FixtureNodeItemHelper](CAMIPC.DotnetHelper.FixtureNodeItemHelper.md)

Helper methods for [ICamIpcFixtureNodeItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureNodeItem.md)

 [Geom25DModelItemHelper](CAMIPC.DotnetHelper.Geom25DModelItemHelper.md)

Helper methods for [ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)

 [GeomImporterHelper](CAMIPC.DotnetHelper.GeomImporterHelper.md)

Helper functions for [ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)

 [GeomModelBoxPrimitiveModelItemHelper](CAMIPC.DotnetHelper.GeomModelBoxPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcGeomModelBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeomModelBoxPrimitiveModelItem.md)

 [GeometryEntityHelper](CAMIPC.DotnetHelper.GeometryEntityHelper.md)

Helper methods for [ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)

 [GeometryGroupModelItemHelper](CAMIPC.DotnetHelper.GeometryGroupModelItemHelper.md)

Helper methods for [ICamIpcGeometryGroupModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeometryGroupModelItem.md) — an item made of geometry items, one per object of
the geometry model it takes. Obtain it via [AsGeometryGroup(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.GeometryGroupModelItemHelper.md#CAMIPC_DotnetHelper_GeometryGroupModelItemHelper_AsGeometryGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md).
Mirrors ICamApiGeometryGroupModelItem.

 [GeometryModelHelper](CAMIPC.DotnetHelper.GeometryModelHelper.md)

Helper functions for [ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)

 [GeometryModelSketcherHelper](CAMIPC.DotnetHelper.GeometryModelSketcherHelper.md)

Helper methods for [ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)

 [GeometryPickResultHelper](CAMIPC.DotnetHelper.GeometryPickResultHelper.md)

Helper for [ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md): nodes of the geometry model under the points of one
ICamIpcViewPort.PickGeometryNodes call. The names came whole in that call: reading them does not go to the
application.

 [GeometryTreeNodeHelper](CAMIPC.DotnetHelper.GeometryTreeNodeHelper.md)

Helper methods for [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

 [GeometryTreeNodeIteratorHelper](CAMIPC.DotnetHelper.GeometryTreeNodeIteratorHelper.md)

Helper functions for [ICamIpcGeometryTreeNodeIterator](CAMIPC.GeomModel.ICamIpcGeometryTreeNodeIterator.md)

 [HoleCylinderPrimitiveModelItemHelper](CAMIPC.DotnetHelper.HoleCylinderPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)

 [HotkeyHelper](CAMIPC.DotnetHelper.HotkeyHelper.md)

Helper methods for [ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)

 [HotkeyManagerHelper](CAMIPC.DotnetHelper.HotkeyManagerHelper.md)

Helper methods for [ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)

 [IconManagerHelper](CAMIPC.DotnetHelper.IconManagerHelper.md)

Helper methods for [ICamIpcIconManager](CAMIPC.ApplicationMainForm.ICamIpcIconManager.md)

 [InstanceTagHelper](CAMIPC.DotnetHelper.InstanceTagHelper.md)

Helper methods for [ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)

 [InterfaceTextHelper](CAMIPC.DotnetHelper.InterfaceTextHelper.md)

Helper methods for [ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)

 [InterfaceTextListHelper](CAMIPC.DotnetHelper.InterfaceTextListHelper.md)

Helper methods for [ICamIpcInterfaceTextList](CAMIPC.ApplicationMainForm.ICamIpcInterfaceTextList.md)

 [IpcHelperHelper](CAMIPC.DotnetHelper.IpcHelperHelper.md)

Helper functions for [IIpcHelper](CAMIPC.Helper.IIpcHelper.md)

 [IteratorHelper](CAMIPC.DotnetHelper.IteratorHelper.md)

Helper functions for iterators

 [LcsModelItemHelper](CAMIPC.DotnetHelper.LcsModelItemHelper.md)

Helper methods for [ICamIpcLcsModelItem](CAMIPC.ModelFormerTypes.ICamIpcLcsModelItem.md) — the coordinate system of a model item.
Obtain it via [AsLcs(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.LcsModelItemHelper.md#CAMIPC_DotnetHelper_LcsModelItemHelper_AsLcs_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Mirrors ICamApiLcsModelItem.

 [LevelModelItemHelper](CAMIPC.DotnetHelper.LevelModelItemHelper.md)

Helper methods for [ICamIpcLevelModelItem](CAMIPC.ModelFormerTypes.ICamIpcLevelModelItem.md)

 [LibrariesHelper](CAMIPC.DotnetHelper.LibrariesHelper.md)

Helper methods for [ICamIpcLibraries](CAMIPC.Libraries.ICamIpcLibraries.md) — the libraries of CAM

 [LibraryBuilderExtensionHelper](CAMIPC.DotnetHelper.LibraryBuilderExtensionHelper.md)

Helper methods for [IIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.IIpcExtensionLibraryBuilder.md), the entry point of an extension of the library_builder group

 [LibraryHelper](CAMIPC.DotnetHelper.LibraryHelper.md)

Helper methods for [ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)

 [LicenseInfoHelper](CAMIPC.DotnetHelper.LicenseInfoHelper.md)

Helper methods for [ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)

 [ListExtensionTypeInfoHelper](CAMIPC.DotnetHelper.ListExtensionTypeInfoHelper.md)

Helper methods for [IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)

 [LoopHelper](CAMIPC.DotnetHelper.LoopHelper.md)

Helper functions for [ICamIpcLoop](CAMIPC.SurfaceTypes.ICamIpcLoop.md)

 [MachineCLDReceiverHelper](CAMIPC.DotnetHelper.MachineCLDReceiverHelper.md)

Helper methods for [ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md) — the machine-side aspect of
the IPC CLData receiver.

NOT REACHABLE over IPC yet: the receiver lives only for the duration of a solver call,
and a solver is an in-process CAMAPI plugin, so an external application is never handed
one. Mirrored for the G-code interpreter, which will run on the same commands. From a
plugin use CAMAPI.DotnetHelper.MachineCLDReceiverHelper instead.

 [MachineConfigurationHelper](CAMIPC.DotnetHelper.MachineConfigurationHelper.md)

Helper methods for [ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md), the machine axis state of a
technological operation. Obtained from <code>ICamIpcTechOperation.GetMachineConfiguration</code>.

 [MachineConfigurationRobot6thAxisControlHelper](CAMIPC.DotnetHelper.MachineConfigurationRobot6thAxisControlHelper.md)

Helper methods for [ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md).
Obtained from <code>MachineConfigurationHelper.Robot6thAxisControl</code>.

 [MachineConfigurationRobotRotaryTableHelper](CAMIPC.DotnetHelper.MachineConfigurationRobotRotaryTableHelper.md)

Helper methods for [ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md), the "Align tool" of the setup tab.
Obtained from <code>MachineConfigurationHelper.RobotRotaryTable</code>.

 [MachineEvaluatorHelper](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md)

Helper methods for [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md).

Obtained either from <code>ICamIpcMachine.CreateEvaluator</code> (a standalone kinematic
solver) or from <code>ICamIpcMcdChannel.GetMachineEvaluator</code> (the live evaluator of
the simulation cursor). For the live evaluator use the read methods
([AbsoluteMatrix(ComWrapper\<ICamIpcMachineEvaluator\>)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_AbsoluteMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__), [CurrentWorkpieceCSWorldMatrix(ComWrapper\<ICamIpcMachineEvaluator\>)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_CurrentWorkpieceCSWorldMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__)) to query
the current tool position; the mutating methods ([SetNextPos(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_),
[CalcNextPos5D(ComWrapper\<ICamIpcMachineEvaluator\>, TST5DPoint, bool, bool, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_CalcNextPos5D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_), [SetTcpmEnabled(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetTcpmEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_)) act on the live
simulation machine state.

 [MachineHelper](CAMIPC.DotnetHelper.MachineHelper.md)

Helper methods for [ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md).

 [MachineKitHelper](CAMIPC.DotnetHelper.MachineKitHelper.md)

Detached .mKit editing over IPC. Dispose every returned wrapper; saving is always explicit.
Mirrors CAMAPI.DotnetHelper.MachineKitHelper

 [MachinesLibraryHelper](CAMIPC.DotnetHelper.MachinesLibraryHelper.md)

Helper functions for [ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)

 [MacroBuilderHelper](CAMIPC.DotnetHelper.MacroBuilderHelper.md)

Helper methods for [ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md).

 [MacroBuilderLanguageSettingsHelper](CAMIPC.DotnetHelper.MacroBuilderLanguageSettingsHelper.md)

Helper methods for [ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md) (.NET-specific props).
For non-.NET settings the getters return empty and the setters are no-ops (server-side QI).

 [MacroBuilderSettingsHelper](CAMIPC.DotnetHelper.MacroBuilderSettingsHelper.md)

Helper methods for [ICamIpcMacroBuilderSettings](CAMIPC.Macros.ICamIpcMacroBuilderSettings.md) (RW).

 [MacroCommandDataHelper](CAMIPC.DotnetHelper.MacroCommandDataHelper.md)

Helper methods for [ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md) (read + write).
Setters work only on a bag created via <code>CommandsManager.CreateCommandData</code>.

 [MacroCommandFieldListHelper](CAMIPC.DotnetHelper.MacroCommandFieldListHelper.md)

Helper methods for [ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md) — the read-only list of
field descriptors returned by the command schema.

 [MacroCommandSchemaHelper](CAMIPC.DotnetHelper.MacroCommandSchemaHelper.md)

Helper methods for [ICamIpcMacroCommandSchema](CAMIPC.Macros.ICamIpcMacroCommandSchema.md).
Describes the field keys each command type expects (for CreateCommandData/Set*).

 [MacroCommandsManagerHelper](CAMIPC.DotnetHelper.MacroCommandsManagerHelper.md)

Helper methods for [ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md).

 [MacroInfoHelper](CAMIPC.DotnetHelper.MacroInfoHelper.md)

Helper methods for [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md) (IPC mirror of ICamApiMacroInfo, read side).

 [MacroManagerHelper](CAMIPC.DotnetHelper.MacroManagerHelper.md)

Helper methods for [ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md) (IPC mirror of ICamApiMacroManager).

 [MacroStepInfoHelper](CAMIPC.DotnetHelper.MacroStepInfoHelper.md)

Helper methods for [ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md) (IPC mirror of ICamApiMacroStepInfo).

 [MacroStepParamHelper](CAMIPC.DotnetHelper.MacroStepParamHelper.md)

Helper methods for [ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md) (IPC mirror of ICamApiMacroStepParam).

 [MainFormUiInfoHelper](CAMIPC.DotnetHelper.MainFormUiInfoHelper.md)

Helper methods for [ICamIpcMainFormUiInfo](CAMIPC.ApplicationMainForm.ICamIpcMainFormUiInfo.md)

 [MakeCncSettingsHelper](CAMIPC.DotnetHelper.MakeCncSettingsHelper.md)

Helper functions for [ICamIpcMakeCncSppxSettings](CAMIPC.NCMaker.ICamIpcMakeCncSppxSettings.md) and [ICamIpcMakeCncDotnetSettings](CAMIPC.NCMaker.ICamIpcMakeCncDotnetSettings.md)

 [MaterialRegistryHelper](CAMIPC.DotnetHelper.MaterialRegistryHelper.md)

Helper methods for [ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md) and [ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)

 [McdChannelHelper](CAMIPC.DotnetHelper.McdChannelHelper.md)

Helper methods for [ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)

 [McdNodeHelper](CAMIPC.DotnetHelper.McdNodeHelper.md)

Helper methods for [ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)

 [McdNodeIteratorHelper](CAMIPC.DotnetHelper.McdNodeIteratorHelper.md)

Helper methods for [ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)

 [McdTreeHelper](CAMIPC.DotnetHelper.McdTreeHelper.md)

Helper methods for [ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)

 [ModelFormerHelper](CAMIPC.DotnetHelper.ModelFormerHelper.md)

Helper methods for [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

 [ModelFormerWithAreasHelper](CAMIPC.DotnetHelper.ModelFormerWithAreasHelper.md)

Helper methods for [ICamIpcModelFormerWithAreas](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithAreas.md)

 [ModelFormerWithBaseSurfaceHelper](CAMIPC.DotnetHelper.ModelFormerWithBaseSurfaceHelper.md)

Helper methods for [ICamIpcModelFormerWithBaseSurface](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBaseSurface.md)

 [ModelFormerWithBoxPrimitivesHelper](CAMIPC.DotnetHelper.ModelFormerWithBoxPrimitivesHelper.md)

Helper methods for [ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)

 [ModelFormerWithBridgesHelper](CAMIPC.DotnetHelper.ModelFormerWithBridgesHelper.md)

Helper methods for [ICamIpcModelFormerWithBridges](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBridges.md) and [ICamIpcBridgeParams](CAMIPC.ModelFormerTypes.ICamIpcBridgeParams.md).
Mirrors the "Add tabs" UI dialog for contour-based operations (TSTCurveOp descendants).

 [ModelFormerWithCastingPrimitiveHelper](CAMIPC.DotnetHelper.ModelFormerWithCastingPrimitiveHelper.md)

Helper methods for [ICamIpcModelFormerWithCastingPrimitive](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCastingPrimitive.md)

 [ModelFormerWithChamferFacesHelper](CAMIPC.DotnetHelper.ModelFormerWithChamferFacesHelper.md)

Helper methods for [ICamIpcModelFormerWithChamferFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithChamferFaces.md)

 [ModelFormerWithCurve2DHelper](CAMIPC.DotnetHelper.ModelFormerWithCurve2DHelper.md)

Helper methods for [ICamIpcModelFormerWithCurve2D](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCurve2D.md)

 [ModelFormerWithCurve5DHelper](CAMIPC.DotnetHelper.ModelFormerWithCurve5DHelper.md)

Helper methods for [ICamIpcModelFormerWithCurve5D](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCurve5D.md)

 [ModelFormerWithCylinderPrimitivesHelper](CAMIPC.DotnetHelper.ModelFormerWithCylinderPrimitivesHelper.md)

Helper methods for [ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)

 [ModelFormerWithDriveFacesHelper](CAMIPC.DotnetHelper.ModelFormerWithDriveFacesHelper.md)

Helper methods for [ICamIpcModelFormerWithDriveFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithDriveFaces.md)

 [ModelFormerWithFacesHelper](CAMIPC.DotnetHelper.ModelFormerWithFacesHelper.md)

Helper methods for [ICamIpcModelFormerWithFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFaces.md)

 [ModelFormerWithFixturesHelper](CAMIPC.DotnetHelper.ModelFormerWithFixturesHelper.md)

Helper methods for [ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)

 [ModelFormerWithGeom25DHelper](CAMIPC.DotnetHelper.ModelFormerWithGeom25DHelper.md)

Helper methods for [ICamIpcModelFormerWithGeom25D](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithGeom25D.md)

 [ModelFormerWithHolesHelper](CAMIPC.DotnetHelper.ModelFormerWithHolesHelper.md)

Helper methods for [ICamIpcModelFormerWithHoles](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithHoles.md)

 [ModelFormerWithJobModeHelper](CAMIPC.DotnetHelper.ModelFormerWithJobModeHelper.md)

Helper methods for [ICamIpcModelFormerWithJobMode](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithJobMode.md)

 [ModelFormerWithLevelsHelper](CAMIPC.DotnetHelper.ModelFormerWithLevelsHelper.md)

Helper methods for [ICamIpcModelFormerWithLevels](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithLevels.md)

 [ModelFormerWithPnPItemsHelper](CAMIPC.DotnetHelper.ModelFormerWithPnPItemsHelper.md)

Helper methods for [ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)

 [ModelFormerWithPocketHelper](CAMIPC.DotnetHelper.ModelFormerWithPocketHelper.md)

Helper methods for [ICamIpcModelFormerWithPocket](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPocket.md)

 [ModelFormerWithPointWeldingItemsHelper](CAMIPC.DotnetHelper.ModelFormerWithPointWeldingItemsHelper.md)

Helper methods for [ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md).
<p>Template semantics: the <code>ClearanceXxx</code> / <code>EngageXxx</code> / <code>RetractXxx</code> /
<code>FixVX</code> properties are read when a weld point is created. Changing them later does
not retroactively update existing weld points.</p>

 [ModelFormerWithPolygonalPrismHelper](CAMIPC.DotnetHelper.ModelFormerWithPolygonalPrismHelper.md)

Helper methods for [ICamIpcModelFormerWithPolygonalPrism](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPolygonalPrism.md)

 [ModelFormerWithProbingItemsHelper](CAMIPC.DotnetHelper.ModelFormerWithProbingItemsHelper.md)

Helper methods for [ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)

 [ModelFormerWithProjectCurvesHelper](CAMIPC.DotnetHelper.ModelFormerWithProjectCurvesHelper.md)

Helper methods for [ICamIpcModelFormerWithProjectCurves](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProjectCurves.md)

 [ModelFormerWithReferenceToPreviousHelper](CAMIPC.DotnetHelper.ModelFormerWithReferenceToPreviousHelper.md)

Helper methods for [ICamIpcModelFormerWithReferenceToPrevious](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithReferenceToPrevious.md)

 [ModelFormerWithSharpEdgeHelper](CAMIPC.DotnetHelper.ModelFormerWithSharpEdgeHelper.md)

Helper methods for [ICamIpcModelFormerWithSharpEdge](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithSharpEdge.md)

 [ModelFormerWithSolidHelper](CAMIPC.DotnetHelper.ModelFormerWithSolidHelper.md)

Helper methods for [ICamIpcModelFormerWithSolid](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithSolid.md)

 [ModelFormerWithTurnGeometryHelper](CAMIPC.DotnetHelper.ModelFormerWithTurnGeometryHelper.md)

Helper methods for [ICamIpcModelFormerWithTurnGeometry](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnGeometry.md)

 [ModelFormerWithTurnMachineModelHelper](CAMIPC.DotnetHelper.ModelFormerWithTurnMachineModelHelper.md)

Helper methods for [ICamIpcModelFormerWithTurnMachineModel](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnMachineModel.md)

 [ModelFormerWithTurnWorkpieceHelper](CAMIPC.DotnetHelper.ModelFormerWithTurnWorkpieceHelper.md)

Helper methods for [ICamIpcModelFormerWithTurnWorkpiece](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnWorkpiece.md)

 [ModelFormerWithZonesHelper](CAMIPC.DotnetHelper.ModelFormerWithZonesHelper.md)

Helper methods for [ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)

 [ModelItemHelper](CAMIPC.DotnetHelper.ModelItemHelper.md)

Helper methods for [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

 [ModelItemReferenceHelper](CAMIPC.DotnetHelper.ModelItemReferenceHelper.md)

Helper methods for [ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)

 [NCGenerationResultsHelper](CAMIPC.DotnetHelper.NCGenerationResultsHelper.md)

Helper functions for [ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md) and [ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)

 [NCMakerHelper](CAMIPC.DotnetHelper.NCMakerHelper.md)

Helper functions for [ICamIpcNCMaker](CAMIPC.NCMaker.ICamIpcNCMaker.md)

 [NcActionFrameOutputProbingCycleHelper](CAMIPC.DotnetHelper.NcActionFrameOutputProbingCycleHelper.md)

Helper methods for [ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md) and
[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md).

 [NestingHelper](CAMIPC.DotnetHelper.NestingHelper.md)

Helper methods for [ICamIpcNesting](CAMIPC.GeomModel.ICamIpcNesting.md) and the nesting entry points of the geometry model

 [NotificationHelper](CAMIPC.DotnetHelper.NotificationHelper.md)

Helper methods for [ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)

 [NotificationListHelper](CAMIPC.DotnetHelper.NotificationListHelper.md)

Helper methods for [ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)

 [NotificationManagerHelper](CAMIPC.DotnetHelper.NotificationManagerHelper.md)

Helper methods for [ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)

 [NurbsSurfaceHelper](CAMIPC.DotnetHelper.NurbsSurfaceHelper.md)

Helper functions for [ICamIpcNurbsSurface](CAMIPC.SurfaceTypes.ICamIpcNurbsSurface.md), a read-only NURBS definition. The direction is 0 for U and
1 for V; knots and control points are indexed from 0

 [OperationCatalogHelper](CAMIPC.DotnetHelper.OperationCatalogHelper.md)

Helper methods for [ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)

 [OperationCatalogItemHelper](CAMIPC.DotnetHelper.OperationCatalogItemHelper.md)

Helper methods for [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

 [OperationCatalogItemIteratorHelper](CAMIPC.DotnetHelper.OperationCatalogItemIteratorHelper.md)

Helper functions for [ICamIpcOperationCatalogItemIterator](CAMIPC.Technologist.ICamIpcOperationCatalogItemIterator.md)

 [OperationCatalogListHelper](CAMIPC.DotnetHelper.OperationCatalogListHelper.md)

Helper methods for [ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)

 [PathsHelper](CAMIPC.DotnetHelper.PathsHelper.md)

Helper methods for [ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)

 [PlanarCurveBuilderHelper](CAMIPC.DotnetHelper.PlanarCurveBuilderHelper.md)

Helper methods for [ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)

 [PmiAssociationHelper](CAMIPC.DotnetHelper.PmiAssociationHelper.md)

Helper methods for [ICamIpcPmiAssociation](CAMIPC.GeomModel.ICamIpcPmiAssociation.md)

 [PmiAssociationListHelper](CAMIPC.DotnetHelper.PmiAssociationListHelper.md)

Helper methods for [ICamIpcPmiAssociationList](CAMIPC.GeomModel.ICamIpcPmiAssociationList.md)

 [PmiDatumHelper](CAMIPC.DotnetHelper.PmiDatumHelper.md)

Helper methods for [ICamIpcPmiDatum](CAMIPC.Pmi.ICamIpcPmiDatum.md)

 [PmiDimensionHelper](CAMIPC.DotnetHelper.PmiDimensionHelper.md)

Helper methods for [ICamIpcPmiDimension](CAMIPC.Pmi.ICamIpcPmiDimension.md)

 [PmiDrawnTextHelper](CAMIPC.DotnetHelper.PmiDrawnTextHelper.md)

Helper methods for [ICamIpcPmiDrawnText](CAMIPC.GeomModel.ICamIpcPmiDrawnText.md)

 [PmiGeometryEntityHelper](CAMIPC.DotnetHelper.PmiGeometryEntityHelper.md)

Helper methods for [ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)

 [PmiHelper](CAMIPC.DotnetHelper.PmiHelper.md)

Helper methods for [ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)

 [PmiRoughnessHelper](CAMIPC.DotnetHelper.PmiRoughnessHelper.md)

Helper methods for [ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)

 [PmiThreadHelper](CAMIPC.DotnetHelper.PmiThreadHelper.md)

Helper methods for [ICamIpcPmiThread](CAMIPC.Pmi.ICamIpcPmiThread.md)

 [PmiToleranceFrameHelper](CAMIPC.DotnetHelper.PmiToleranceFrameHelper.md)

Helper methods for [ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)

 [PnPModelItemsHelper](CAMIPC.DotnetHelper.PnPModelItemsHelper.md)

Helper methods for Pick and Place item interfaces:
[ICamIpcPnPStartItem](CAMIPC.ModelFormerTypes.ICamIpcPnPStartItem.md), [ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md),
[ICamIpcPnPPlaceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPlaceItem.md), [ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md),
[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md), [ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md).

 [PocketModelItemHelper](CAMIPC.DotnetHelper.PocketModelItemHelper.md)

Helper methods for [ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)

 [PointWeldingItemsHelper](CAMIPC.DotnetHelper.PointWeldingItemsHelper.md)

Helper methods for Point Welding item interfaces:
[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md) and [ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md).

 [PolygonalPrismModelItemHelper](CAMIPC.DotnetHelper.PolygonalPrismModelItemHelper.md)

Helper methods for [ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)

 [PrimeViewModelHelper](CAMIPC.DotnetHelper.PrimeViewModelHelper.md)

Helper functions for [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

 [PrimeViewModelListHelper](CAMIPC.DotnetHelper.PrimeViewModelListHelper.md)

Helper functions for [ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)

 [ProbingActionHelper](CAMIPC.DotnetHelper.ProbingActionHelper.md)

Helper methods for probing action interfaces.

 [ProbingCycleHelper](CAMIPC.DotnetHelper.ProbingCycleHelper.md)

Helper methods for [ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)

 [ProbingModelItemHelper](CAMIPC.DotnetHelper.ProbingModelItemHelper.md)

Helper methods for [ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md).

 [ProbingModelItemIteratorHelper](CAMIPC.DotnetHelper.ProbingModelItemIteratorHelper.md)

Helper functions for [ICamIpcProbingModelItemIterator](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItemIterator.md)

 [ProbingTemplateHelper](CAMIPC.DotnetHelper.ProbingTemplateHelper.md)

Helper methods for [ICamIpcProbingTemplate](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplate.md) and [ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md).

 [ProgressIndicatorHelper](CAMIPC.DotnetHelper.ProgressIndicatorHelper.md)

Helper functions for [ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md) — drives the
native status-bar progress indicator of a running CAM instance over IPC.

 [ProjectCurveModelItemHelper](CAMIPC.DotnetHelper.ProjectCurveModelItemHelper.md)

Helper methods for [ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)

 [ProjectHelper](CAMIPC.DotnetHelper.ProjectHelper.md)

Helper functions for [ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)

 [RectangleProbingCycleHelper](CAMIPC.DotnetHelper.RectangleProbingCycleHelper.md)

Helper methods for [ICamIpcExternalRectangleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcExternalRectangleProbingCycle.md),
[ICamIpcInternalRectangleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcInternalRectangleProbingCycle.md) and
[ICamIpcInternalRectangleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcInternalRectangleProbingProtectedCycle.md).

 [RedundantAxesOptimizerHelper](CAMIPC.DotnetHelper.RedundantAxesOptimizerHelper.md)

Helper methods for [ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)

 [ScriptEditorHelper](CAMIPC.DotnetHelper.ScriptEditorHelper.md)

Helper methods for [ICamIpcScriptEditor](CAMIPC.ApplicationMainForm.ICamIpcScriptEditor.md)

 [ShapeAnalyzerHelper](CAMIPC.DotnetHelper.ShapeAnalyzerHelper.md)

Helper functions for [ICamIpcShapeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcShapeAnalyzer.md) — the calculator that produces
shape descriptors (numeric form characteristics of a face or a body) for shape
recognition and AI classification

 [ShapeBodyInfoHelper](CAMIPC.DotnetHelper.ShapeBodyInfoHelper.md)

Helper functions for [ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md) — the level-1 shape descriptor
of a face set

 [ShapeFaceInfoHelper](CAMIPC.DotnetHelper.ShapeFaceInfoHelper.md)

Helper functions for [ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md) — the level-1 shape descriptor
of a single face

 [SimpleBoxPrimitiveModelItemHelper](CAMIPC.DotnetHelper.SimpleBoxPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)

 [SimpleCylinderPrimitiveModelItemHelper](CAMIPC.DotnetHelper.SimpleCylinderPrimitiveModelItemHelper.md)

Helper methods for [ICamIpcSimpleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleCylinderPrimitiveModelItem.md)

 [SimulationSceneHelper](CAMIPC.DotnetHelper.SimulationSceneHelper.md)

Helper methods for [ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md) and its objects and frames.

 [SimulatorHelper](CAMIPC.DotnetHelper.SimulatorHelper.md)

Helper methods for [ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)

 [SolidModelItemHelper](CAMIPC.DotnetHelper.SolidModelItemHelper.md)

Helper methods for [ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md) — typed access to all 4 editable
TSolidItem properties (Stock + SewTolerance/BottomLevel/UseBottomLevel) over IPC.
Stock mirrors the inherited TFacesItem.Stock so callers don't need to QI between
Face and Solid IPC interfaces.

 [SpatialCurveBuilderHelper](CAMIPC.DotnetHelper.SpatialCurveBuilderHelper.md)

Helper methods for [ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)

 [SurfaceHelper](CAMIPC.DotnetHelper.SurfaceHelper.md)

Helper functions for [ICamIpcSurface](CAMIPC.SurfaceTypes.ICamIpcSurface.md)

 [SurfaceProbingCycleHelper](CAMIPC.DotnetHelper.SurfaceProbingCycleHelper.md)

Helper methods for [ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)

 [TechOperationHelper](CAMIPC.DotnetHelper.TechOperationHelper.md)

Helper functions for [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

 [TechOperationIteratorHelper](CAMIPC.DotnetHelper.TechOperationIteratorHelper.md)

Helper functions for [ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)

 [TechOperationTypeIteratorHelper](CAMIPC.DotnetHelper.TechOperationTypeIteratorHelper.md)

Helper functions for [ICamIpcTechOperationTypeIterator](CAMIPC.Technologist.ICamIpcTechOperationTypeIterator.md)

 [TechOperationWithGCodeHelper](CAMIPC.DotnetHelper.TechOperationWithGCodeHelper.md)

Helper methods for [ICamIpcTechOperationWithGCode](CAMIPC.TechOperation.ICamIpcTechOperationWithGCode.md) — the operation whose job
assignment is an NC program. Mirrors ICamApiTechOperationWithGCode.

 [TechnologistHelper](CAMIPC.DotnetHelper.TechnologistHelper.md)

Helper functions for [ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)

 [ThemeHelper](CAMIPC.DotnetHelper.ThemeHelper.md)

Helper methods for [ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)

 [ThemeInfoHelper](CAMIPC.DotnetHelper.ThemeInfoHelper.md)

Helper methods for [ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)

 [ThemeListHelper](CAMIPC.DotnetHelper.ThemeListHelper.md)

Helper methods for [ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)

 [ThreadHelper](CAMIPC.DotnetHelper.ThreadHelper.md)

Helper methods for [ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md) — a thread of a thread library. Lengths are in project units,
angles in degrees

 [ThreadLibraryHelper](CAMIPC.DotnetHelper.ThreadLibraryHelper.md)

Helper methods for [ICamIpcThreadLibrary](CAMIPC.Libraries.ICamIpcThreadLibrary.md)

 [ToolAssembliesHelper](CAMIPC.DotnetHelper.ToolAssembliesHelper.md)

Helper methods for tool assemblies over IPC: component libraries, GTC import and tool installation.
Mirrors CAMAPI.DotnetHelper.ToolAssembliesHelper

 [ToolCuttingControlHelper](CAMIPC.DotnetHelper.ToolCuttingControlHelper.md)

Helper methods for [ICamIpcToolCuttingControl](CAMIPC.ToolCutting.ICamIpcToolCuttingControl.md) — the feeds and speeds calculator of CAM

 [ToolCuttingLibLocalServerHelper](CAMIPC.DotnetHelper.ToolCuttingLibLocalServerHelper.md)

Helper methods for [ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md) — the library of the feeds and speeds
calculator. Lists are indexed from 1; the calculation takes IDs of the items, not their indices

 [TurnGeometryModelItemHelper](CAMIPC.DotnetHelper.TurnGeometryModelItemHelper.md)

Helper methods for [ICamIpcTurnGeometryModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnGeometryModelItem.md)

 [TurnMachineModelItemHelper](CAMIPC.DotnetHelper.TurnMachineModelItemHelper.md)

Helper methods for [ICamIpcTurnMachineModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnMachineModelItem.md)

 [TurnWorkpieceModelItemHelper](CAMIPC.DotnetHelper.TurnWorkpieceModelItemHelper.md)

Helper methods for [ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)

 [TwoPointsModelItemHelper](CAMIPC.DotnetHelper.TwoPointsModelItemHelper.md)

Helper methods for [ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md) — the two points that span a box or a cylinder item.
Obtain it via [AsTwoPoints(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.TwoPointsModelItemHelper.md#CAMIPC_DotnetHelper_TwoPointsModelItemHelper_AsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Mirrors ICamApiTwoPointsModelItem.

 [UserAccountHelper](CAMIPC.DotnetHelper.UserAccountHelper.md)

Helper methods for [ICamIpcUserAccount](CAMIPC.Application.ICamIpcUserAccount.md)

 [UserParameterHelper](CAMIPC.DotnetHelper.UserParameterHelper.md)

Helper methods for [ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)

 [UserParametersListHelper](CAMIPC.DotnetHelper.UserParametersListHelper.md)

Helper methods for [ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)

 [VerifyCompareManagerHelper](CAMIPC.DotnetHelper.VerifyCompareManagerHelper.md)

Helper methods for [ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)

 [ViewPortHelper](CAMIPC.DotnetHelper.ViewPortHelper.md)

Helper methods for [ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)

 [VisibilityManagerHelper](CAMIPC.DotnetHelper.VisibilityManagerHelper.md)

Helper methods for [ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)

 [WebGrooveProbingCycleHelper](CAMIPC.DotnetHelper.WebGrooveProbingCycleHelper.md)

Helper methods for [ICamIpcWebProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcWebProbingCycle.md), [ICamIpcGrooveProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcGrooveProbingCycle.md),
[ICamIpcGrooveProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcGrooveProbingProtectedCycle.md) and [ICamIpcThreePointsWebProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcThreePointsWebProbingCycle.md).

 [WeldSeamModelItemHelper](CAMIPC.DotnetHelper.WeldSeamModelItemHelper.md)

Helper methods for [ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md) — weld seam item
on TWeldingOp5D / TWeldingOp6D over IPC.

 [XmlPropArrayHelper](CAMIPC.DotnetHelper.XmlPropArrayHelper.md)

Helper methods for [ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)

 [XmlPropPointerHelper](CAMIPC.DotnetHelper.XmlPropPointerHelper.md)

Helper methods for [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### Structs

 [MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)

One field descriptor of a macro command schema.

