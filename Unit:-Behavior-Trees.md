The behavior tree controls all actions that the unit AI takes. The behavior tree of individual units can be replaced by providing a `TreeRootName` in the `UnitAIOverrideDef`  along with a corresponding `BehaviorNodeDef` that contains a JSON representation of the tree. An example tree is below. A way to dump existing trees to JSON is provided as well (described later).

TODO

## Example

```json
{
  "Name": "example_root",
  "TypeName": "SelectorNode",
  "Children": [
    {
      "Name": "if_shutdown__restart",
      "TypeName": "SequenceNode",
      "Children": [
        {
          "Name": "isShutdown0000",
          "TypeName": "IsShutDownNode"
        },
        {
          "Name": "mechStartUp0000",
          "TypeName": "MechStartUpNode"
        }
      ]
    },
    {
      "Name": "if_prone__stand_up",
      "TypeName": "SequenceNode",
      "Children": [
        {
          "Name": "movementAvailable0000",
          "TypeName": "IsMovementAvailableForUnitNode"
        },
        {
          "Name": "isProne0000",
          "TypeName": "IsProneNode"
        },
        {
          "Name": "stand0000",
          "TypeName": "StandNode"
        }
      ]
    },
  ]
}
```