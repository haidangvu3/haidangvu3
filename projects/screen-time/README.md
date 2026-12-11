[← All projects](../../README.md)

# Screen Time

**Native iOS prototype** · SwiftUI · FamilyControls · DeviceActivity · ManagedSettings

This native iOS prototype gives someone a way to set app-specific limits and pause enforcement for a fixed window. It started as a React Native prototype and was rebuilt in SwiftUI to work directly with Apple’s Screen Time frameworks.

![Sample Screen Time view beside the three enforcement states: daily limit, temporary pause and shield restored.](overview.svg)

*Illustrated interface and enforcement states.*

## Picking and monitoring apps

The user authorizes Screen Time access and selects the apps with Apple’s Family Activity Picker. The selection is represented by system-provided tokens. Rules are shared with the monitoring extension so the system can apply a shield when usage reaches the selected limit.

## Timed pause

A timed pause clears the active shield and schedules enforcement to return when the window ends. iOS continues recording usage during that window. The app’s interface distinguishes the time limit from the temporary pause.

## Scope of the MVP

Daily usage limits are the enforceable rule in this build. Open-count budgets are a planning aid. The prototype includes usage reporting, individual rules, and a custom shield screen.

[← All projects](../../README.md)
