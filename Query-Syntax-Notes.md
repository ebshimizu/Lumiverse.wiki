# Notes on Lumiverse query syntax:
* [done] strings with no special characters are treated as IDs
* [done] multiple selectors can be combined with a comma
* [done] `#number` is treated as a channel number: `#14` (channel 14)
* [done] `#[number-number]` is a range: `#10-20` (channels 10-20)
* `@parameter=value` selects all devices where the parameter is equal to value
    * This selector is slightly problematic as parameter values can vary greatly and new parameters can be added over time. At the moment, only float LumiverseTypes are allowed. As new types are created, this syntax will be updated.
    * To compare floats, `value` must end with `f`. Ex: `@intensity=0.5f`.
    * `@parameter=` syntax also handles >=, <=, <, > for numeric types.
* [done] `$metadata=value` selects all devices where the metadata parameter is equal to value
* [done] `$metadata` is similar to jquery and accepts *= (contains), $= (ends with), ^= (starts with), != (is not)
* [half-done] `@` and `$` filters can be placed after channel ranges or ids with [] to further filter: `#10-20[$color=R80]`
    * [done] Chaining them with `|` instead of `,` will result in an or operation. Ex. `#10-20[$color=R80|$position=front]` (10-20 where R80 or front).
    * Filters can be declared as additive instead by putting + right in front of the first [. This makes the entire selector additive. Ex. `#10-20[+$color=R21]` (10-20 and color is R21)
    * Using an ID as a filter is possible, but not advisable due to not well-defined behavior or any logical meaning to using an ID as a filter
* ![selector] is everything that's not the selector: `!id1` (all devices that aren't id1)
* [done] Groups of selectors can be chained together: `#10-20[$color=R80][$position=front]` (10-20 where color is R80 and front)
    * However it should be noted that this is functionally the same as `#10-20[$color=R80, $position=front]`
* [done] Each selector after the first group works as a filter.