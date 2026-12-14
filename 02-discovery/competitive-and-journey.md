# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Persona 2: The fleet dispatcher at a mid-size 3PL (UXR-02)

Role: A coordinator who assigns and reroutes drivers as conditions change.
- **Goal, what is this user ultimately trying to achieve?:** Goal: They want every driver to act on the current route as soon as it changes.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Friction: They reassign a route, the driver doesn't see it for 10 to 15 minutes and drives the wrong way, so the team runs on a WhatsApp group (BUG-2044 logs the delay as 8 to 15 minutes).
- **External tools, the outside platforms or tools the user is forced to use:** For the fleet dispatcher persona, the only external tool the research names is WhatsApp, used as a group chat to get route changes to drivers because updates in RouteLogic arrive too late (UXR-02). However Phone calls and messages is also used
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Assumed steps are: Reassign the route in RouteLogic. 
Post the change in the WhatsApp group. 
Wait for the driver to confirm they've seen it. 
Call or message again if there's no reply. 
Check that the app has caught up, which can take 8 to 15 minutes. (delay from BUG-2044)
- **Core frustration, the exact moment the process feels most “broken”:** The moment it breaks: the dispatcher has already reassigned the route, but the driver is still following the old one and heading the wrong way. 

The dispatcher did their part, yet the system didn't deliver it, and by the time the change appears (8 to 15 minutes later per BUG-2044), the miles and time are already lost.
- **The evidence, a specific quote or behavior from the research that proves this:** "UXR-02 · Fleet dispatcher, mid-size 3PL
"I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system.""
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://claude.ai/artifact/D5qfYptyHxqNDjqnuUJMW6#play-15dd8cd198dd
