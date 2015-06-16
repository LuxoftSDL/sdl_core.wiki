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

### Testing a Local Policy Table Update
The following section describes how to trigger SDL from an HMI to perform a policy table update by passing in a new policy table. When the update is triggered, SDL copies the functional group, app policies, and consumer friendly messages into the policy.sqlite.

#### Cloning the correct branch of SDL [todo: remove this section when the hotfix is merged into release]
```
git clone https://github.com/smartdevicelink/sdl_core.git
git checkout -b hotfix/local_pt_update origin/hotfix/local_pt_update
```
If you already have the project cloned, fetch from origin and check out the local_pt_update branch. After checking out the branch, build and run as usual.

#### Forcing a policy table update
SDL's HMI API defines an RPC called OnReceivedPolicyUpdate which is called by the HMI to inform SDL of a new policy table that should be used. In the hotfix/local_pt_update, a button has been added to the HTML5 API called Policy Update. Pressing this button will tell SDL to use the file located at `src/components/HMI/IVSU/POLICY_UPDATE_TEST` to update the policy table database located at `src/appMain/storage/policy.sqlite`.

### Triggering and testing a remote policy table update
The following section will walk you through how to trigger a policy table update on SDL core, and have an SDL Connected app retrieve a policy table from the [SDL Server](https://github.com/smartdevicelink/sdl_server) running on your local machine.

#### Getting SDL Server up and running

##### Determine the IP Address of your SDL Server

##### View the sample policy table that will be passed from the server to SDL (in a browser)

#### Policy Table Encryption (todo: do we have info on this?)

#### Install an app to support the Policy Table Update

#### Trigger the update from SDL