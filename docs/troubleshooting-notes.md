# Troubleshooting Notes

The first automation rule looked correct but did not tag the incident. The working hypothesis was timing: the incident existed before the matching Sentinel analytics alert had been correlated into it.

The fix was to use an **incident updated** trigger with an **alert added** state-change condition. The final retest succeeded.

## Lesson
SOAR engineering depends on event timing and state, not just the action you want to perform.
