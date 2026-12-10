# Sample Triage & Investigation Notes (Style Practised)

**Alert type:** Repeated failed logins followed by a successful login from an unusual location  
**Initial triage:** Medium → raised to High after context check

## What I Looked At
- User account and normal login patterns
- Source of the successful login
- Whether MFA was present and used
- Any subsequent privileged or sensitive actions

## Working Hypothesis
Possible credential stuffing or account takeover attempt. Success after failures increases concern.

## Actions / Recommendations Style
- Verify with the user if the login was legitimate
- Force password reset and review session tokens if compromise is suspected
- Ensure MFA is enforced
- Add or tune alerting for similar patterns
- Document timeline and outcome

## Reflection
The value is not in sounding dramatic. The value is in a calm, ordered path from signal → assessment → action → record.
