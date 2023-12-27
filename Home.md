Welcome to the trunk-recorder-node-red-stats wiki!


1) Download and Import [trunk-recorder-node-red-dashboard.json](https://github.com/s3m1s0n1c/trunk-recorder-node-red-stats/blob/main/trunk-recorder-node-red-dashboard.json) into node-red

### # MQTT Setup

2) Goto ![image](https://github.com/s3m1s0n1c/trunk-recorder-node-red-stats/assets/21308820/9f391b14-3313-4dcc-abe0-76c88d17dbbe) Block and enter the MQTT Server Details by clicking on the pencil next to "Local MQTT Server"

3) On the **Connection Tab** change the **Server Field** to point to the IP/Hostname of your MQTT Server and the **Port Field** to the correct port your MQTT Server is listening on.
![image](https://github.com/s3m1s0n1c/trunk-recorder-node-red-stats/assets/21308820/1ca4de88-8d57-4909-ada5-bbc93a30faee)

4) On the **Security Tab** change the **Username** and **Password** Fields to reflect the authentication login for your MQTT Server
**Note:** If you don't use Authentication for your MQTT Server then this should be blank

5) Once all setting are correct hit the ![image](https://github.com/s3m1s0n1c/trunk-recorder-node-red-stats/assets/21308820/a7ad0b87-28e8-4584-8ee5-f5763084ac1a) button in the top right hand corner

6) Back in the **MQTT Node** change the **Topic Field** to the topic that you set in the MQTT Status Plugin.
****By Default**** it's "topic": "robotastic/feeds", in the plugin so you would enter **robotastic/#** into the topic field in node-red and click ![image](https://github.com/s3m1s0n1c/trunk-recorder-node-red-stats/assets/21308820/3841249a-fa86-4f03-9f34-ff0c3f2bb8df) in the top right hand corner

### # Topic Setup

7) Goto the ![image](https://github.com/s3m1s0n1c/trunk-recorder-node-red-stats/assets/21308820/3cb7346e-e6b4-4806-8bde-5f364b5595c1) Block and double click on it.

8) Change anything in here to what you put in the MQTT status Plugin
****By Default**** it's "topic": "robotastic/feeds", in the plugin so you would enter **feeds/system or feeds/recorders etc** into the topic field 

**Everthing should now work!!**

### # Persistent Data Storage Setup

For persistent data, it's recommended to save context storage to disk by editing the node-red settings.js:

   ``` contextStorage: {
        default: {
            module:"localfilesystem",
            config: {
                flushInterval: 60
           }
        },
        memoryOnly: {
            module: 'memory'
        },
    },

```