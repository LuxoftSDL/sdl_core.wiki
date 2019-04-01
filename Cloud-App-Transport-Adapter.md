## Cloud App Transport Adapter proposal introduction:
This proposal will detail a possible solution for allowing SDL-enabled cloud applications to be used in a vehicle. This proposal will cover the process of obtaining cloud application server endpoints, enabling which cloud apps should appear in the HMI app list, opening connections between Core and a cloud based app server, and how a cloud application can authenticate connected head units.

## Issues:
1. Test application “hello_sdl_java” created by Livio team can not be run on Ubuntu environment - Resolved - Fixed by Livio team
(https://github.com/smartdevicelink/sdl_android/tree/release/4.8.0-rc1)
2. Test application “hello_sdl_java” created by Livio team can has no manifest for JAR artifact - Resolved - Fixed by Livio team
(https://github.com/smartdevicelink/sdl_android/tree/release/4.8.0-rc1)
3. Test application “hello_sdl_java” created by Livio team provides very few reports about communication with SDL - Resolved - Log functionality added by Luxoft team
4. Test application “hello_sdl_java” created by Livio team does not have capability to set test data without rebuild of application:
 - data for application registration
 - data for RPCs used in test scenarios
Each new test scenario requires additional time to rebuild test application “hello_sdl_java”
5. Test application “hello_sdl_java” created by Livio team has no options for WebSocket security configuration - Open - Blocks test cases related to WebSocket security

## Manual test cases 
15.001	Test embedded (javaSE) app registration	Livio	Passed

15.002	OnSystemRequest Icon Download	Livio	Failed

15.003	Get CloudAppVehicleID	Livio	Passed

15.004	Test WSS in embedded apps - Test JKS	Livio	Blocked

15.005	Test WSS in embedded apps - Test PEM	Livio	Blocked

15.006	Test using CustomTransport to connect via TCP	Livio	Blocked

15.007	GetAuthToken	Livio	Passed

8	Unsuccessful Cloud application activation	Luxoft	Passed

9	Retry sequence for Cloud application activation	Luxoft	In progress

10	Notification OnVehicleData to receive cloudAppVehicleID	Luxoft	In progress

11	Application Exit with CLOSE_CLOUD_CONNECTION reason	Luxoft	In progress

12	UnsubscribeVehicleData RPC sequence with cloudAppVehicleID parameter	Luxoft	Not run

## Automated test cases
 - 11/11 test scripts Passed
 - No additional analyzing of test scripts and its coverage have been performed

## Current actions:
 - Extension of test application “hello_sdl_java” for perform manual tests #10, 11, 12 
 - Extension of Web HMI application for perform manual test #11 
 - Test scenario creation for tests # 8 – 12
