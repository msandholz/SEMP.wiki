# NODE-RED SMA Sunnyportal Homemanager 
> https://flows.nodered.org/flow/90b104ba6b1aee4e090fd34d651f0e69


# SempPi
For SempPi install the following on raspebrry pi:
* PIP installer with `sudo apt-get install python-pip` or `sudo apt-get install python3-pip` for python 3
* Install Flask wiht `pip install flask` or  `pip3 install flask` for python 3

### get mac id
```
import uuid
macaddr = uuid.getnode()

#macaddr = ':'.join(("%012X" % macaddr)[i : i + 2] for i in range(0, 12, 2))
print (macaddr)
```

### date time
```
import datetime
x = datetime.datetime.now()
print(x.strftime("%a %b %d %H:%M:%S %Y"))
```

### parse M-SERCH request
```
msg =("M-SEARCH * HTTP/1.1\r\n" +
      "HOST: 239.255.255.250:1900\r\n"+
      "MAN: ssdp:discover\r\n" +
      "MX: 10\r\n" +
      "ST: uuid:ssdp:all\r\n\r\n") 
lines = msg.splitlines()

if lines[0][:8] == "M-SEARCH":
    i = 1
    for line in lines:
        i = i + 1
        if line[:12] == "ST: ssdp:all":
            print (str(i) + " -> generic ST: ->" + line)
        if line[:8] == "ST: urn:":
            print (str(i) + " -> device type ST: ->" + line)
        if line[:9] == "ST: uuid:":
            print (str(i) + ". uuid ST: -> " + line)
```

### object iteration
```
class IterRegistry(type):
    def __iter__(cls):
        return iter(cls._registry)

class a(metaclass=IterRegistry):
    __metaclass__ = IterRegistry
    _registry = []

    num_of_objects = 0

    def __init__(self, name):
        self._registry.append(self)
        a.num_of_objects += 1
        self.name = name
        print (self.name)

    def get_name():
        return self.name    


A1 = a("obj-1")
A2 = a("obj-2")

print("Num of Obj: " + str(a.num_of_objects))

for aa in a:
    print("iter: " + aa.name)
```


```
import os
import socket
import sys
import time
import threading

class Client(threading.Thread):
    # 30 seconds for search_interval
    SEARCH_INTERVAL = 5
    BCAST_IP = '239.255.255.250'
    BCAST_PORT = 1900

    def __init__(self):
        threading.Thread.__init__(self)
        self.interrupted = False
        
    def run(self):
        self.keep_search()
    
    def stop(self):
        self.interrupted = True
        print("upnp client stop")

    def keep_search(self):
        '''
        run search function every SEARCH_INTERVAL
        '''
        try:
            while True:
                self.search()
                for x in range(self.SEARCH_INTERVAL):
                    time.sleep(1)
                    if self.interrupted:
                        return
        except Exception as e:
            print('Error in upnp client keep search %s', e)

    def search(self):
        '''
        broadcast SSDP DISCOVER message to LAN network
        filter our protocal and add to network
        '''
        try:
            SSDP_DISCOVER = ('M-SEARCH * HTTP/1.1\r\n' +
                            'HOST: 239.255.255.250:1900\r\n' +
                            'MAN: "ssdp:discover"\r\n' +
                            'MX: 1\r\n' +
                            'ST: ssdp:all\r\n' +
                            '\r\n')
            
            sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            sock.sendto(SSDP_DISCOVER.encode('ASCII'), (self.BCAST_IP, self.BCAST_PORT))
            sock.settimeout(3)
            while True:
                data, addr = sock.recvfrom(1024)
                # DO SOMETHING HERE
        except:
            sock.close()

```


```
import os
import socket
import re
import sys
import time
import threading
import miniupnpc

class Server(threading.Thread):

    BCAST_IP = '239.255.255.250'
    UPNP_PORT = 1900
    IP = '0.0.0.0'
    M_SEARCH_REQ_MATCH = "M-SEARCH"
    
    def __init__(self):
        threading.Thread.__init__(self)
        self.interrupted = False
    
    def run(self):
        self.listen()
    
    def stop(self):
        self.interrupted = True
        print("upnp server stop")
    
    def listen(self):
        '''
        Listen on broadcast addr with standard 1900 port
        It will reponse a standard ssdp message with blockchain ip and port info if receive a M_SEARCH message
        '''
        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEPORT, 1)
            sock.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, socket.inet_aton(self.BCAST_IP) + socket.inet_aton(self.IP))
            sock.bind((self.IP, self.UPNP_PORT))
            sock.settimeout(1)
            print("upnp server is listening...")
            while True:
                try:
                    data, addr = sock.recvfrom(1024)
                except socket.error:
                    if self.interrupted:
                        sock.close()
                        return
                else:
                    # DO SOMETHING HERE
                    self.respond(addr)
        except Exception as e:
            print('Error in npnp server listening: %s', e)

    def respond(self, addr):
        try:
            local_ip = # FIND THE IP
            UPNP_RESPOND = """HTTP/1.1 200 OK
            CACHE-CONTROL: max-age=1800
            ST: urn:{}
            EXT:
            LOCATION: {}
            """.format(
              # ADD YOUR DATA TO BE SHARED
            ).replace("\n", "\r\n")
            outSock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            outSock.sendto(UPNP_RESPOND.encode('ASCII'), addr)
            print('response data: %s', UPNP_RESPOND)
            outSock.close()
        except Exception as e:
            print('Error in upnp response message to client %s', e)
```