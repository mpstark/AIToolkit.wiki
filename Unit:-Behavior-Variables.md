Movement influence factors are calculated by the behavior tree node `SortMoveCandidatesByInfMapNode` and then an order to move to that node is emitted by the node `MoveTowardsHighestPriorityMoveCandidateNode`.

Influence Factors come in three varieties:

* `InfluenceMapPositionFactor`
  * basic evaluation given a hex, facing, and move type
* `InfluenceMapAllyFactor`
  * evaluates for x closest allies
    * x = behavior variable `Int_AllyInfluenceCount` value
* `InfluenceMapEnemyFactor`
  * evaluates for x closest enemies
    * x = behavior variable `Int_HostileInfluenceCount` value

Influence factors are calculated for each generated move (which are hex/move type/facing, other nodes in behavior tree generate these moves) and then the calculated value is then normalized from 0 (the lowest evaluated) to 1 (the highest evaluated). Then, each factor's value is multipled by its weight, either a normal weight or a sprint weight, and these weights make up many of the behavior variables. For example, the positional factor `PreferLocationsThatGrantGuardPositionFactor` uses the weights `Float_PreferLocationsThatGrantGuardFactorWeight` and `Float_SprintPreferLocationsThatGrantGuardFactorWeight`.

A `UnitAIOverrideDef` can provide additional factors to evaluate in `AddInfluenceFactors` and remove existing vanilla factors `RemoveInfluenceFactors`. Factors are added/removed based on their C# type name.

Since behavor variable's generally use the `BehaviorVariableName` that cannot be modified at runtime, modded factors are given the weight of 1.0 or can provide their own weights in `BehaviorVariableOverrides` with the (typeName + "Weight") or (typeName + "SprintWeight").