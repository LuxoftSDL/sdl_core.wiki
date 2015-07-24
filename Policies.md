## Policy Table Lifecycle in SDL Core
To get a better understanding of the lifecycle and management of the policy table in SDL, please read section 3.1.10 Policy Detailed Design of the Software Detailed Design document found on the [SDL Core README](https://github.com/smartdevicelink/sdl_core/tree/develop#documentation).

### Preloaded Policy Table
Upon first start up of SDL Core, when the src/appMain/storage/policy.sqlite does not exist, SDL uses the [preloaded policy table](https://github.com/smartdevicelink/sdl_core/blob/develop/src/appMain/sdl_preloaded_pt.json) to create and populate a default policy table with information.

### Debugging
To quickly update the policy table stored by SDL for debugging purposes there are two options.
  * Remove the policy.sqlite database, edit sdl_preloaded_pt.json, and re-run ./smartdevicelink
  * Directly edit the policy.sqlite database using sqlite3

## Trigger a Policy Update

### Checkout Correct Branches

- [SDL](https://github.com/smartdevicelink/sdl_core/tree/hotfix/issue%23166) [todo: remove this section when the hotfix is merged into release]
```
git clone https://github.com/smartdevicelink/sdl_core.git
git checkout -b hotfix/issue#166 origin/hotfix/issue#166
```
- [Web HMI](https://github.com/smartdevicelink/sdl_hmi/tree/hotfix/policy_table_update)
```
git clone https://github.com/smartdevicelink/sdl_hmi.git
git checkout -b hotfix/policy_table_update origin/hotfix/policy_table_update
```
- [SDL Server](https://github.com/smartdevicelink/sdl_server)
```
git clone https://github.com/smartdevicelink/sdl_server.git
git checkout -b rc_static_policy origin/rc_static_policy
```
- Refer to the [SDL Server Repository](https://github.com/smartdevicelink/sdl_server) for setup instructions.

### Edit Custom Endpoint URL

- Determine the IP of the machine running SDL Server

- In your build folder, cd to src/appMain and open sdl_preloaded_pt.json in a text editor.

- Set the 0x07 endpoint to similar to the code block below. Use IP address of machine running SDL Server
```
"0x07": {
     "default": ["http://Your.IP.Address.Here:3000/policies.json"]
}
```
If you have already started SDL Core before changing the endpoint, please be sure to delete policy.sqlite from src/appMain/storage so the database will update the endpoint the next time core is started.

##### View the sample policy table that will be passed from the server to SDL

- The custom policy table is located at [server/data/staticPolicy.js](https://github.com/smartdevicelink/sdl_server/blob/rc_static_policy/server/data/staticPolicy.js).

##### Install an app to support the Policy Table Update
// TODO: Add instructions or link to downloading an application to Android or iOS that supports Policy Table Updates (ie any app whose proxy supports OnSystemRequest and SystemRequest)

### Trigger the update from SDL

- Start SDL Core
- Start HMI
This HMI needs to be started manually. After starting SDL:
```
%cd [root of cloned sdl_hmi repo]
% chromium-browser index.html
```
- Select setting on the hmi (gears icon)
- Select 'Request GetUrls'
- Leave default endpoint of '7' and click "Send GetUrls request"
- Connect a mobile proxy app to IP of machine running SDL Core
- Click the "System Request" button on browser HMI
- Select "PROPRIETARY" from dropdown menu
- Click the "Send OnSystemRequest" button
- Server will send a policy table and SDL Core will update the SQL database

### Policy Table Encryption

ToDo: Add description for policy table encryption/decryption process during an update.
