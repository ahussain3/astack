# Carve reality at the seams

Software should accurately model the domain it represents. Create abstractions
whose states and behavior match their real-world counterparts. Make illegal states
unrepresentable.

For example, avoid an oven shape with independent `mode`, `temperature`, and
`broil_level` fields that permits bake and broil settings to conflict. Prefer a
variant such as `Bake(temperature) | Broil(High | Low)`, where each mode carries
only the data valid for that state.
