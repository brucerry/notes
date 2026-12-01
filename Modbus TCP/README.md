## Testing for Modbus TCP in Openwrt

### 1. Prerequisite

Openwrt: Install mbtools and mbpoll

WSL2 Ubuntu: Install mbpoll (See https://manpages.ubuntu.com/manpages/jammy/man1/mbpoll.1.html)

```sh
wget -O- http://www.piduino.org/piduino-key.asc | sudo apt-key add -
sudo add-apt-repository 'deb http://apt.piduino.org stretch piduino'
sudo apt update
sudo apt install mbpoll
```

Win11: Install python3 and pymodbus module

```powershell
pip3 install pymodbus
```

### 2. Setup Openwrt (server) & WSL2 Ubuntu (client)

Openwrt:

```sh
# Operate in server mode with IP address 0.0.0.0
mbcollect -m server --ip 0.0.0.0

# Execute the command in background and check if port 502 is listening
mbcollect -m server --ip 0.0.0.0 &
netstat -tunlp | grep 502

* Replace "0.0.0.0" by its local IP address is okay, such as 192.168.10.80
mbcollect -m server --ip 192.168.10.80
```

WSL2 Ubuntu:

```sh
# Verify the connection with the modbus server IP address 192.168.10.80
mbpoll 192.168.10.80

# Get 10 values starting from reference 1
mbpoll 192.168.10.80 -r 1 -c 10

# Write 3 values "10" "20" "30" starting from reference 5
mbpoll 192.168.10.80 -r 5 10 20 30

# Get 10 values starting from reference 1 to see difference
mbpoll 192.168.10.80 -r 1 -c 10
```

### 3. Setup Win11 (server) & Openwrt (client)

> WSL2 modbus server IP address is NATed, so modbus clients cannot reach it by default. \
This can be resolved by forwarding port but it is recommended to use Win11 native python to setup modbus server instead. \
That should be simplier.

Win11:

```powershell
# Run mbserver.py
python mbserver.py

# Check if port 502 is listening
netstat -ano | findstr :502
```

Openwrt:

```sh
# Verify the connection with the modbus server IP address 192.168.10.10
mbpoll 192.168.10.10

# Get 10 values starting from reference 1
mbpoll 192.168.10.10 -r 1 -c 10

# Write 3 values "10" "20" "30" starting from reference 5
mbpoll 192.168.10.10 -r 5 10 20 30

# Get 10 values starting from reference 1 to see difference
mbpoll 192.168.10.10 -r 1 -c 10
```

---

## QA Test Walkthrough

### Start the service

If the firmware installed Modbus TCP but disabled it by default, enable the managed service and check the listener:

```sh
uci set 'modbusTCP.@modbusTCP[0].enabled=1'
uci commit modbusTCP
/etc/init.d/modbusTCP enable
/etc/init.d/modbusTCP restart
netstat -lntp | grep ':502'
uci -q get outlet.outlet.len
```

### Run the test

Simply run the below commands to interact:

```sh
PDU_IP=192.168.10.80

mbpoll -1 -r 1 "$PDU_IP"     # Read outlet 1 once
mbpoll -r 1 "$PDU_IP" 1      # Turn outlet 1 ON
mbpoll -r 1 "$PDU_IP" 0      # Turn outlet 1 OFF
mbpoll -r 3 "$PDU_IP" 1      # Turn outlet 3 ON
mbpoll -1 -r 3 "$PDU_IP"     # Read outlet 3 once
mbpoll -r 5 "$PDU_IP" 0 0 0  # Turn outlet 5 6 7 OFF
mbpoll -1 -c 14 "$PDU_IP"    # Read all 14 outlets
```

---

## Appendix

Register map:

| Register | Function | mbpoll -t 4 -r reference | Zero-based Modbus address | 4xxxx notation |
|---|---|---:|---:|---:|
| Outlet 1 | Read state / switch ON or OFF | 1 | 0 | 40001 |
| Outlet 2 | Read state / switch ON or OFF | 2 | 1 | 40002 |
| Outlet 3 | Read state / switch ON or OFF | 3 | 2 | 40003 |
| Outlet 4 | Read state / switch ON or OFF | 4 | 3 | 40004 |
| Outlet 5 | Read state / switch ON or OFF | 5 | 4 | 40005 |
| Outlet 6 | Read state / switch ON or OFF | 6 | 5 | 40006 |
| Outlet 7 | Read state / switch ON or OFF | 7 | 6 | 40007 |
| Outlet 8 | Read state / switch ON or OFF | 8 | 7 | 40008 |
| Outlet 9 | Read state / switch ON or OFF | 9 | 8 | 40009 |
| Outlet 10 | Read state / switch ON or OFF | 10 | 9 | 40010 |
| Outlet 11 | Read state / switch ON or OFF | 11 | 10 | 40011 |
| Outlet 12 | Read state / switch ON or OFF | 12 | 11 | 40012 |
| Outlet 13 | Read state / switch ON or OFF | 13 | 12 | 40013 |
| Outlet 14 | Read state / switch ON or OFF | 14 | 13 | 40014 |

[mbpoll 1.5.2](https://github.com/epsilonrt/mbpoll/tree/v1.5.2) supported options:

| Option | Purpose | Default when omitted |
|---|---|---|
| -m tcp|rtu | Transport | TCP for an IPv4 address |
| -a ID | Modbus unit ID | 1 |
| -p PORT | TCP port | 502 |
| -t TYPE[:FORMAT] | 0 coils, 1 discrete inputs, 3 input registers, 4 holding registers | 4, 16-bit decimal |
| -r REF | Start reference | 1, which selects outlet 1 |
| -c COUNT | Number of values to read | 1. For writes, the values after the host determine the count |
| -0 | Use zero-based Modbus addresses | One-based references |
| -1 | Read once | Keep polling until stopped |
| -l MS | Polling interval | 1000 ms |
| -o SEC | Response timeout | 1.0 s |
| -W | Force a single-register write to use function 0x10 | A single holding-register write uses 0x06 |
| -B | Big-endian word order for 32-bit values | Little-endian word order |
| -q, -v | Quiet output, verbose tracing | Normal output |
| -h, -V, -w | Show help, version, or warranty and license text | Run the command |
| -b, -d, -s, -P | RTU baud rate, data bits, stop bits, parity | 19200, 8, 1, even |
| -R, -F, -u | RTU RS-485 RTS direction control or device-ID report | Off |

