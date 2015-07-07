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
If you already have the project cloned, fetch from origin and check out the local_pt_update branch. This branch is separated from the web HMI and requires this [HMI Repository](https://github.com/smartdevicelink/sdl_hmi/tree/feature/Luxofts_Implementation_With_Policy_Update) to be cloned.

#### Cloning the correct [branch of the Web HMI](https://github.com/smartdevicelink/sdl_hmi/tree/feature/Luxofts_Implementation_With_Policy_Update) [todo: Determine if SDL and HMI repositories will stay separate]

```
git clone https://github.com/smartdevicelink/sdl_hmi.git
git checkout -b feature/Luxofts_Implementation_With_Policy_Update origin/feature/Luxofts_Implementation_With_Policy_Update
```
This HMI needs to be started manually. After starting SDL:
```
%cd [root of cloned sdl_hmi repo]
% chromium-browser index.html
```
#### Forcing a policy table update
SDL's HMI API defines an RPC called OnReceivedPolicyUpdate which is called by the HMI to inform SDL of a new policy table that should be used. In the web HMI, a button has been added to the HTML5 API called Policy Update. Pressing this button will tell SDL to use the file located in the HMI directory at `IVSU/POLICY_UPDATE_TEST` to update the policy table database located in the SDL build folder at `src/appMain/storage/policy.sqlite`.

##### Getting SDL Server up and running
- Clone the correct branch of SDL Server
```
git clone https://github.com/smartdevicelink/sdl_server.git
git checkout -b rc_static_policy origin/rc_static_policy
```

- Refer to the [SDL Server Repository](https://github.com/smartdevicelink/sdl_server) for setup instructions.

##### Determine the IP Address of your SDL Server

- The 0x07 endpoint URL in the [preloaded policy table](https://github.com/smartdevicelink/sdl_core/blob/release/4.0.0/src/appMain/sdl_preloaded_pt.json#L17) is used by core to request a policy table update from SDL Server.  

- When using this branch of SDL Server, the 0x07 endpoint  URL needs to include the IP Address of the machine running SDL Server, the server port (3000), and the route "/policies.json". Set the 0x07 endpoint in the same way as the example below.
```
"0x07": {
     "default": ["http://Your.IP.Address.Here:3000/policies.json"]
}
```

Performing an HTTP Get request to this url will return a sample policy table as a JSON object in the response body.

##### View the sample policy table that will be passed from the server to SDL

- The custom policy table is located at [server/data/staticPolicy.js](https://github.com/smartdevicelink/sdl_server/blob/rc_static_policy/server/data/staticPolicy.js).

##### Install an app to support the Policy Table Update
// TODO: Add instructions or link to downloading an application to Android or iOS that supports Policy Table Updates (ie any app whose proxy supports OnSystemRequest and SystemRequest)

##### Trigger the update from SDL

- Start SDL Core
- Connect a mobile proxy app to IP of machine running SDL Core
- Click the "System Request" button on browser HMI
- Select "PROPRIETARY" from dropdown menu
- Click the "Send OnSystemRequest" button

### Policy Table Encryption

The Ford specific version for a "SystemRequest" requires the transmitted policy table data to be encrypted. Under this specification, it is the HMI's responsibility to decrypt the incoming policy table after the "SystemRequest" is received by core. After decrypting the incoming data, the HMI sends an OnReceivedPolicyTable notification to Core with the path of the decrypted policy file as a parameter. Core sends this file to the policy manager where the policy database is then updated.

Due to JavaScript limitations, it is not possible for the browser to write the decrypted policy table to a file. When using the Web HMI with SDL Core, the HMI has been hardcoded to send the file path "sdl_hmi/IVSU/POLICY_UPDATE_TEST" as the parameter for OnReceivedPolicyTable. 
 