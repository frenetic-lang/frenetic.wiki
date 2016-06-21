Creating Frenetic-based apps with Python is definitely the easiest route.  Here's a template:

```
import frenetic
from frenetic.syntax import * 

class MyApp(frenetic.App):
  client_id = "my_app" 

  def switch_up(self,switch_id,ports):
    print "switch_up(switch_id=%s)" % switch_id

  def switch_down(self,switch_id):
    print "switch_down(switch_id=%s)" % switch_id

  def port_up(self,switch_id, port_id):
    print "port_up(switch_id=%s, port_id=%d)" % (switch_id, port_id)

  def port_down(self,switch_id, port_id):
    print "port_down(switch_id=%s, port_id=%d)" % (switch_id, port_id)

  def packet_in(self, switch_id, port_id, payload):
    print "packet_in(switch_id=%s, port_id=%d)" % (switch_id, port_id)

app = MyApp()
app.start_event_loop()
```

Each of the handlers above is the default implementation, so you can leave them out and your app will use the print statement as above.  

In one Terminal window start up a sample Mininet network:

```
frenetic@ubuntu-14.04:~/src/frenetic/examples$ sudo mn --topo=single,2 --controller=remote
*** Creating network
*** Adding controller
Unable to contact the remote controller at 127.0.0.1:6633
*** Adding hosts:
h1 h2
*** Adding switches:
s1
*** Adding links:
(h1, s1) (h2, s1)
*** Configuring hosts
h1 h2
*** Starting controller
c0
*** Starting 1 switches
s1 ...
*** Starting CLI:
mininet>
```

In another terminal window, start up Frenetic:

```
frenetic@ubuntu-1404: ̃src/frenetic$ frenetic http-controller --verbosity debug
 [INFO] Calling create!
 [INFO] Current uid: 1000
 [INFO] Successfully launched OpenFlow controller with pid 3062
 [INFO] Connecting to first OpenFlow server socket
 [INFO] Failed to open socket to OpenFlow server: (Unix.Unix_error...
 [INFO] Retrying in 1 second
 [INFO] Successfully connected to first OpenFlow server socket
 [INFO] Connecting to second OpenFlow server socket
 [INFO] Successfully connected to second OpenFlow server socket
```

And in the third window, start up your application:

```
vagrant@frenetic:~/src/frenetic/examples$ python template_python.py
Starting the tornado event loop (does not return).
```

In the Mininet window, type `pingall`.  The pings won't succeed, but you'll see the packets go to the controller in the application window:

```
packet_in(switch_id=1, port_id=1)
packet_in(switch_id=1, port_id=1)
packet_in(switch_id=1, port_id=2)
packet_in(switch_id=1, port_id=2)
packet_in(switch_id=1, port_id=2)
```
