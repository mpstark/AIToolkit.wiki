The behavior tree controls all actions that the unit AI takes.

## A Brief Primer

*If the following information looks too dense, make sure to look at examples!*

Behavior Trees are a structured way of deciding what action that the AI takes. In BattleTech, each call of `myBehaviorTree.Update()` returns a `BehaviorTreeResults` object that contains info on success/failure (`BehaviorNodeState`) and an `OrderInfo`, which is then transformed into a `InvocationMessage` and that is used to actually perform the desired action.

A `BehaviorTree` is made of many `BehaviorNodes` branching off of its `RootNode`. There are four main types of `BehaviorNode`:

* `SelectorNode`: Runs through its children in order, looking for one that returns `BehaviorNodeState.Success`, if one does not return success, then this node returns failure
  * Think of this node as "selecting" the first of its children to find success
  * Most behavior trees will use a `SelectorNode` as the type of its `RootNode`
* `SequenceNode`: Runs through its children in order until one returns `BehaviorNodeState.Failure`, if one does not return failure, then this node returns success
  * Think of this node as going through its children in "sequence" and aborting if one of them returns failure
* `DecoratorBehaviorNode`: Has a single child that it manipulated the results from, example: `InverterNode` which turns success into failure and vice-versa
* `LeafBehaviorNode`: This node has no children. It runs code specific to the kind of node that it is, returns a `BehaviorTreeResults` which contains a `BehaviorNodeState` and perhaps an `OrderInfo` to execute. Example: `BraceNode` always returns success with an `OrderInfo` with `OrderType.Brace`.
  * Most leaf nodes will not return an `OrderInfo`, but will instead have side effects that affect other nodes (for example, `GenerateMoveCandidatesNode` adds all valid movement locations to its `tree.movementCandidateLocations`, that is consumed by other nodes

## Example

It's much easier to follow JSON representations of behavior trees with a text editor that supports folding, like [VS Code](https://code.visualstudio.com/). Folding down the `Children` field of nodes can be a good way to get a high level look and then expanding as needed.

The following tree has four "branches" off of its root `SelectorNode`, they've been named so that you can get at what they do *(note, HBS uses a tool to generate their behavior trees, and very few nodes are well named)*.

* "if_shutdown_restart"
* "if_prone_stand_up"
* "run_away"
* "brace"

When the unit is activated, its behavior tree's `Update()` is called and the resulting `OrderInfo` is parsed. If the unit can act again, then `Update()` is called until the unit cannot take an action or until the tree returns failure or a null `OrderInfo` -- keep in mind that a properly built tree should always exhaust the unit's actions. 

```json
{
  "Name": "example_AI_root",
  "TypeName": "SelectorNode",
  "Children": [
    {
      "Name": "if_shutdown_restart",
      "TypeName": "SequenceNode",
      "Children": [
        {
          "Name": "is_shutdown",
          "TypeName": "IsShutDownNode"
        },
        {
          "Name": "restart",
          "TypeName": "MechStartUpNode"
        }
      ]
    },
    {
      "Name": "if_prone_stand_up",
      "TypeName": "SequenceNode",
      "Children": [
        {
          "Name": "if_prone_can_move",
          "TypeName": "IsMovementAvailableForUnitNode"
        },
        {
          "Name": "is_prone",
          "TypeName": "IsProneNode"
        },
        {
          "Name": "stand",
          "TypeName": "StandNode"
        }
      ]
    },
    {
      "Name": "run_away",
      "TypeName": "SequenceNode",
      "Children": [
        {
          "Name": "detects_enemies",
          "TypeName": "LanceDetectsEnemiesNode"
        },
        {
          "Name": "find_enemies",
          "TypeName": "FindDetectedEnemiesNode"
        },
        {
          "Name": "run_away_can_move",
          "TypeName": "IsMovementAvailableForUnitNode"
        },
        {
          "Name": "block_until_pathfinding",
          "TypeName": "BlockUntilPathfindingReadyNode"
        },
        {
          "Name": "clear_moves",
          "TypeName": "ClearMoveCandidatesNode"
        },
        {
          "Name": "generate_moves",
          "TypeName": "GenerateMoveCandidatesNode"
        },
        {
          "Name": "sort_moves_by_distance",
          "TypeName": "SortMoveCandidatesByDecreasingDistanceToHostilesNode"
        },
        {
          "Name": "filter_moves_by_lowest_LOS",
          "TypeName": "FilterMoveCandidatesByLowestLOSToHostilesNode"
        },
        {
          "Name": "take_top_move",
          "TypeName": "MoveTowardsHighestPriorityMoveCandidateNode",
          "ExtraParameters": {
            "useSprintJuice": false
          }
        }
      ]
    },
    {
      "Name": "brace",
      "TypeName": "BraceNode"
    }
  ]
}
```

In effect, this tree does:

* if the unit is shut down, start up
* if the unit is prone, stand up
* take the furthest move away from enemies that has the least amount of LOS options
* brace if we didn't sprint

## Overriding Behavior Trees

The behavior tree of individual units can be replaced by providing a `TreeRootName` in the `UnitAIOverrideDef`  along with a corresponding `BehaviorNodeDef` that contains a JSON representation of the tree. An example tree is below. A way to dump existing trees to JSON is provided as well (described later).
