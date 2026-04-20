The function ``void Indicator::postState(IndicatorState state)`` sets the pulse count to the given IndicatorState
- ``IndicatorState`` is an enum, not a confirable object.
- sets ``channels[index].pulses = count``

Called anywere, like logging or a broadcast event. But let's not get carried away, yet!