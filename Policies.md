### Policy Table Lifecycle in SDL Core
To get a better understanding of the lifecycle and management of the policy table in SDL, please read section 3.1.10 Policy Detailed Design of the Software Detailed Design document found on the [SDL Core README](https://github.com/smartdevicelink/sdl_core/tree/develop#documentation).

### Preloaded Policy Table
Upon first start up of SDL Core, when the src/appMain/storage/policy.sqlite does not exist, SDL uses the [preloaded policy table](https://github.com/smartdevicelink/sdl_core/blob/develop/src/appMain/sdl_preloaded_pt.json) to create and populate a default policy table with information.

### Debugging
To quickly update the policy table stored by SDL for debugging purposes there are two options.
  * Remove the policy.sqlite database, edit sdl_preloaded_pt.json, and re-run ./smartdevicelink
  * Directly edit the policy.sqlite database using sqlite3

### Adding a Custom Policy Table URL

SDL uses the 0x07 endpoint defined in the [preloaded policy table](https://github.com/smartdevicelink/sdl_core/blob/develop/src/appMain/sdl_preloaded_pt.json#L16). This endpoint should be changed so that policy table triggers are directed to your own implementation of the SDL Server.