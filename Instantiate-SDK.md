To initialize Mist SDK you need Organization Secret and Organization Id. To get these details you have to enroll the Device with the Invitation Secret.

Invitation Secret: you can create one from Mist portal at the following path: Organization -> Mobile SDK

`mstOrgCredentialsManager.enrollDeviceWithToken(invitation_secret);`

You will get the required detail in enrollment callback

`MSTOrgCredentialsCallback.onReceivedSecret(String orgName, String orgID, String orgSecret, String error,String envType)`

Use above required info for starting the SDK like following

`MSTCentralManager mstCentralManager = new MSTCentralManager (application, orgID,orgSecret, mstCentralManagerIndoorOnlyListener);`

Call start API of MSTCentralManager to start the SDK

`mstCentralManager.start();`

To stop receiving callbacks from Mist SDK use:

`mstCentralManager.stop();`

