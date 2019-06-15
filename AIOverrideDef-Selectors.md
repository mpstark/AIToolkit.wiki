`Selectors` dictate how `(Unit/Team)AIOverrideDefs` are matched one-to-one to units or teams. This matching is performed each activation that the AI takes. If multiple overrides match, then the one with the highest priority is chosen, if multiple have the same priority, then the first loaded wins.

Each `Selector` has a `TypeName`, from a list of provided `Selector` types and a `SelectString` that is provided to the type as a parameter. For example, an `AIOverride` with a single selector with `TypeName`: "TeamName" and `SelectString` "Player 2" will match to a unit that is on the team "Player 2" (if it is selecting a unit) or the team itself (if it is selecting a team).

## Currently Available Selectors

### Unit Selectors (Only Unit)

* Role *(i.e. Brawler)*
* Tree *(i.e. CoreAITree)*

### Team Selectors (Both Unit/Team)

* TeamName *(i.e. Player 1)*

### Combat Selectors (Both Unit/Team)

* IsInterleaved *(true/false)*

