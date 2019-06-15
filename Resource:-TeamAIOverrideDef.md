## `TeamAIOverrideDef` Extra Fields

|Name|Type|Description|
|----|----|-----------|
|BehaviorScopesDirectory|`string`|A path to a directory (relative to the `BATTLETECH/Mods/` directory) that contains one or many `BehaviorVariableScope` files (i.e like `global.json`)|
|TurnOrderFactorWeights|`Dictionary<string, float>`|The weights of implemenations of `ITurnOrderFactor` that should count towards turn order. See turn order wiki page|
|DesignateTargets|`bool`|If this team should designate targets that their units should focus on, this uses vanilla behavior variables `Float_OpportunityFireExceedsDesignatedTargetByPercentage` and `Float_OpportunityFireExceedsDesignatedTargetFirepowerTakeawayByPercentage` to determine the margin|

## Example

```json
{
    "Name": "TestTeamOverride",
    "Priority": 0,
    "Selectors": [
        {
            "TypeName": "TeamName",
            "SelectString": "Player 1"
        }
    ],

    "TurnOrderFactorWeights": {
        "WalkSpeed": -1,
        "IsUnstable": 2,
        "IsVulnerable": 4,
        "DistanceAlongPatrolRoute": 1, 
    },

    "BehaviorScopesDirectory": "MyModDirectory/Player2BehaviorVariables",
    "DesignateTargets": true
}
```