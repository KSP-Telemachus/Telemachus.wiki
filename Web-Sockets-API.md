Data can be collected from KSP using the Telemachus web sockets API, to connect to the Telemachus web socket server use an address of the following form.

    ws://<ip-address>:<port>/datalink

This API, at its core, is a subscription based API which allows interest to be registered in a particular [API string](https://github.com/richardbunt/Telemachus/wiki/API-String). For example, to subscribe to the vessels altitude send the following JSON formatted command to the server.

    {"+": ["v.altitude"]}

Likewise, to unsubscribe from the vessels altitude use a command of the following form.

    {"-": ["v.altitude"]}

No data is sent from the server until the first subscription command is sent, at which point data is sent back at regular intervals. This interval can be adjusted using the rate protocol command with a value in milliseconds:

    {"rate": 1000}

All of the functionality provided by the Telemachus web socket service does not fit the publish/subscribe model, such as the ability to stage a craft which is an action which is (usually) performed at non-regular intervals. To instruct the server to stage a craft the following protocol command would be used.

    {"run":[f.stage]}

Since all of these commands are JSON formatted string, they can be composed in expected way. For example, the following command will subscribe to the vessels altitude and name, and additionally change the stream frequency to twice a second.

    {
      "+": ["v.altitude", "v.name"],
      {"rate": 500}
    }
