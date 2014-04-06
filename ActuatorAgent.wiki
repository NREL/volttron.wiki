Actuator Agent
--------------

This agent is used to access the control points of a controller. Agents may request scheduled times, called Tasks, to interact with one or more RTUs.

This is handled via pub/sub. The available points for a Catalyst 472 are detailed [ here](ControllerDataPoints "wikilink").

See the [ExampleControllerAgent](ExampleControllerAgent "wikilink") for an example of using the ActuatorAgent.

### Actuator Agent Communication

[ Scheduling and canceling a Task.](ActuatorScheduleRequest "wikilink")

[ Interacting with an RTU via the ActuatorAgent.](ActuatorValueRequest "wikilink")

[ AcutatorAgent responses to a schedule or cancel request.](ActuatorScheduleResponse "wikilink")

[ Schedule state announcements.](ActuatorScheduleState "wikilink")

[ What happens when a running Task is preempted.](ActuatorSchedulePreemption "wikilink")

[ Setup heartbeat signal for a device.](ActuatorHeartbeat "wikilink")

[ ActuatorAgent configuration.](ActuatorConfig "wikilink")

[ Notes on programming agents to work with the ActuatorAgent](ActuatorAgentProgrammingNotes "wikilink")
