**# Welcome to the gptp wiki!**

**## Must Have**
The client must have these three features:

* Be able to send and receive chat messages through the websocket interface
* See who else is there (use GET /users API call)
* Filtered history view (use GET /history API call) i.e. user should be able to see messages from only one specific user
* The application should be responsive so that it scales to 1024 x 768 and larger.
* use one of the following JS frameworks: Angular, React or Vue.
* No need for authentication or persistence and the server itself does not even support them.
* Once you connect to the websocket server (e.g. ws://127.0.0.1:8888) it responds with the hello message.
* Before you can send any messages, register a nick name by sending `/nick nickname` command to the websocket server.
* The websocket server relays all chat messages and allows user to change his nickname.
* Messages from other users are in JSON format: `{"from": nickname,"message": message}`. Example: {"from":"katti","message":"hello world"}

### **Additional Details**
Server will send some updates like when new user joins or leaves.
You cannot take a nick starting with the underscore.
You can take existing nick if that user is not currently online.
