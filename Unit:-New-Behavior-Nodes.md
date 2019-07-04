* `FilterNonLOSOrLOFMovesNode`: Remove moves that don't have LOS/LOF to any enemy
* `NewStandUpNode`: Stand up if needed to without needing to check (fails if not need to stand up)
* `NewStartUpNode`: Start up if needed to without needing to check (fails if not need to start up)
* `PilotHasAbilityNode`: If a pilot has an ability (provide `abilityID` in `ExtraParameters`)
* `UsePilotAbilityOnSelfNode`: Use a particular ability targeting itself (provide `abilityID` in `ExtraParameters`)

## Experimental (i.e. playing with)

* `FilterToAdjacentSlowestMoveNode`: Remove moves that aren't adjacent to the slowest move that the lance can make (provide `distance` in `ExtraParameters`, distance is in meters)
* `FilterToAdjacentToSlowestLanceMateNode`: Remove moves that aren't adjacent to the slowest unit's current position (provide `distance` in `ExtraParameters`, distance is in meters)
* `IsSlowestUnitInLanceNode`: Success if is slowest unit, failure otherwise