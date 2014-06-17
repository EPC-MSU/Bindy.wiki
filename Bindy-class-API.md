Constructor and destructor of the Bindy class:

**Bindy(std::string filename, bool is_server);**

Creates an instantiation of the class.  The filename parameter is a file containing a list of usernames and keys, the boolean parameter specifies whether the class should behave like a server (for example, accept incoming connections).

**~Bindy();**

Destroys the class object and releases its resources.

Public methods of the Bindy class:

**result_t connect (in_addr ipv4);**

Connects to the node at the "ipv4" address.

**result_t set_handler (void (* datasink)(std::string nodename, std::string data));**

Sets the callback function which will receive unstructured data from the peers. Its parameters are node name, which sent the data, and the data itself.

**result_t send_data (std::string nodename, std::string data);**

Sends data to the node "nodename".

