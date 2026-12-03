# Home Assistant Integration

> https://www.home-assistant.io/

This procedure covers serial access to the DUT running Openwrt, Modbus TCP reads and writes from WSL2, and outlet control from the Windows browser and the Android and iOS apps on the same Wi-Fi. Home Assistant runs in Docker on WSL2. The DUT firmware already includes `mbtools`, which provides `mbcollect`, and `mbpoll`. The DUT-side setup enables the existing Modbus TCP service through UCI.

---

## Connection and access topology

```mermaid
flowchart TB
    Mobile["Android or iOS Home Assistant app"]

    subgraph PC["Windows 11 bench PC"]
        Browser["Windows browser"]
        PhoneForward["Windows Wi-Fi IPv4 on port 18123<br/>Phone firewall rules and TCP forward"]
        WindowsLoopback["Windows localhost:8123"]
        Terminal["Serial terminal on COMx"]

        subgraph WSL["WSL2 with NAT"]
            DockerPort["Docker published port<br/>127.0.0.1:8123"]
            HA["Home Assistant container<br/>Dashboard and Modbus client"]
            Poll["WSL2 shell running mbpoll"]
        end
    end

    subgraph PDU["My-Project DUT running OpenWrt"]
        Console["DUT serial console"]
        Mbus["mbcollect<br/>DUT LAN IPv4 on port 502"]
        Outlets["Outlet relays"]
    end

    UbusAP["Optional OpenWrt access point<br/>ubus RPC endpoint"]

    Mobile -->|"HTTP over bench Wi-Fi"| PhoneForward
    PhoneForward -->|"TCP port forward"| WindowsLoopback
    Browser -->|"HTTP"| WindowsLoopback
    WindowsLoopback -->|"WSL2 localhost forwarding"| DockerPort
    DockerPort -->|"HTTP on container port 8123"| HA
    HA -->|"Modbus TCP over the wired DUT LAN"| Mbus
    Poll -->|"Modbus TCP over the wired DUT LAN"| Mbus
    Mbus -->|"outlet_control() calls ptools"| Outlets
    Terminal -->|"UART at 115200 8N1"| Console
    HA -.->|"Optional ubus RPC for client tracking"| UbusAP
```

The phone path is available while the Windows forward and the phone's firewall rule are installed. The Windows browser reaches Home Assistant through localhost. Outlet reads and writes from Home Assistant use the Modbus TCP path shown above. [WSL2 networking](https://learn.microsoft.com/en-us/windows/wsl/networking) · [Home Assistant Modbus](https://www.home-assistant.io/integrations/modbus/)

The dashed path preserves the **OpenWrt `ubus`** option for future Wi-Fi client tracking. That feature uses Home Assistant's OpenWrt integration with a supported access point, an `ubus` RPC endpoint, and a dedicated account with the required ACL. [Home Assistant OpenWrt (ubus) setup](https://www.home-assistant.io/integrations/ubus)

The example uses a 14-outlet DUT, Windows 11 with WSL2 NAT networking, and Home Assistant Container `2026.12.0`. Use the DUT's actual outlet count and the PC and phone IP addresses from the test bench. [Home Assistant Container setup](https://www.home-assistant.io/installation/linux/#install-home-assistant-container) · [Release notes](https://www.home-assistant.io/blog/2026/12/02/release-202612/)

---

## 1. Enable Modbus TCP on the DUT

Log in to the OpenWrt shell and confirm the LAN IP and outlet count.

```sh
ip -4 addr show dev br-lan
uci -q get outlet.outlet.len
command -v mbcollect
command -v mbpoll
uci show modbusTCP
```

Keep Modbus on port `502` so the DUT's local register updates reach the same listener. Enable the managed service and allow it to load the saved outlet states.

```sh
uci set 'modbusTCP.@modbusTCP[0].enabled=1'
uci commit modbusTCP
/etc/init.d/modbusTCP enable
/etc/init.d/modbusTCP restart
sleep 3
netstat -lntp | grep ':502'
```

Confirm that `mbcollect` is listening.

## 2. Connect the PC and check Modbus from WSL2

Connect the PC's bench Ethernet adapter to the DUT's management LAN.

Open a **WSL2 Bash** terminal. Use `docker info` to check that the Docker engine is running. Install `mbpoll` if needed, then read the outlet register block. Keep this Bash session open to reuse the DUT address in the setup and mobile tests.

```bash
docker info
command -v mbpoll || (sudo apt update && sudo apt install mbpoll)

read -r -p 'DUT LAN IPv4 address: ' pdu_ip
outlet_count=14
mbpoll -1 -c "$outlet_count" "$pdu_ip"
```

Expect one value per outlet. `0` means OFF and `1` means ON. With `mbpoll` defaults, `-r 1` selects Outlet 01. The same holding register has raw Modbus address `0`, which is the address used in Home Assistant. [Ubuntu mbpoll manual](https://manpages.ubuntu.com/manpages/jammy/man1/mbpoll.1.html)

## 3. Prepare the Home Assistant configuration

- [Home Assistant configuration](configuration.yaml)
- [Modbus outlet map](my-project-modbus.yaml)
- [Outlet dashboard](my-project-dashboard.yaml)
- [DUT address template](secrets.yaml)

For a new instance, choose one of the two setup paths in step 4. For an existing instance, review the files before merging them and set the DUT address in that instance's secrets file.

## 4. Validate and start the container

Run in the WSL2 Bash session from this directory. Both paths use the container name `my-project-home-assistant` and publish to localhost on port `8123`. If Home Assistant already runs there, use the existing instance after loading the configuration.

### Path 1: Use the Dockerfile

The [Dockerfile](Dockerfile) packages the YAML files.

```bash
docker build -t my-project-home-assistant:local . &&
  docker run -d --name my-project-home-assistant \
    --publish 127.0.0.1:8123:8123 --stop-timeout 60 \
    --env "MY_PROJECT_DUT_HOST=${pdu_ip:?Enter the DUT IPv4 address in step 2 first}" \
    --mount type=volume,src=my-project-home-assistant-data,dst=/config \
    my-project-home-assistant:local
```

Docker copies the packaged YAML into the named volume on first use. Keep the volume when recreating the container to preserve Home Assistant settings. To change the DUT address, recreate the container with the new `pdu_ip` and the same volume. Apply later YAML edits to the files in the volume. [Docker volumes](https://docs.docker.com/engine/storage/volumes/#mounting-a-volume-over-existing-data) · [Home Assistant YAML environment variables](https://www.home-assistant.io/docs/configuration/yaml/#environment-variables)

### Path 2: Set up the bind mount manually

Copy the YAML files to a local runtime directory and fill in the DUT address in the copied secrets file.

```bash
config_dir="$HOME/.local/share/my-project-home-assistant"
if [[ ${pdu_ip:-} =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]]; then
  install -d -m 700 "$config_dir" &&
    install -m 600 configuration.yaml my-project-modbus.yaml \
      my-project-dashboard.yaml secrets.yaml "$config_dir/" &&
    sed -i "s/SET_DUT_IPV4/$pdu_ip/" "$config_dir/secrets.yaml"
else
  printf '%s\n' 'Enter the DUT IPv4 address in step 2 and retry.' >&2
fi
```

Pull the Home Assistant image and validate the copied configuration.

```bash
image=ghcr.io/home-assistant/home-assistant:2026.12.0
docker pull "$image"

docker run --rm --network none \
  --user "$(id -u):$(id -g)" \
  -v "$config_dir:/config" \
  --entrypoint python "$image" \
  -m homeassistant --script check_config --config /config

ss -ltn 'sport = :8123'
```

Start the new instance after validation succeeds and port `8123` is available.

```bash
docker run -d --name my-project-home-assistant \
  --publish 127.0.0.1:8123:8123 --stop-timeout 60 \
  --env TZ=Asia/Taipei --user "$(id -u):$(id -g)" \
  -v "$config_dir:/config" \
  --entrypoint python "$image" \
  -m homeassistant --config /config
```

### Check Home Assistant after startup

```bash
docker logs --tail 50 my-project-home-assistant
curl -fsSL -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:8123/
```

Expect `HTTP 200` once the web interface is ready. The check follows the redirect to the setup page on a fresh instance.

If you edit the YAML later, apply it with `docker restart my-project-home-assistant`. If the container is stopped, start it with `docker start my-project-home-assistant`.

In the **Windows browser**, open `http://localhost:8123` and complete first-run onboarding. Select **My-Project** in the sidebar and open **Outlets**. Confirm all outlets appear and their states match the `mbpoll` read. WSL2 makes a service listening on localhost available to the Windows host. [Windows and WSL2 localhost networking](https://learn.microsoft.com/en-us/windows/wsl/networking#accessing-linux-networking-apps-from-windows-localhost)

## 5. Forward Home Assistant to the Windows Wi-Fi address

Connect the phone to the same Wi-Fi as the Windows PC. Paste the entire block into **Administrator PowerShell**. It verifies Home Assistant on Windows localhost, detects the Wi-Fi settings, and creates the forward from the Wi-Fi address on port `18123` to localhost on port `8123` if needed. A blank `netsh interface portproxy show v4tov4` listing means there are no IPv4 forwards configured. Keep this session open for steps 6 and 7. [Windows network adapter properties](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/hh968170%28v%3Dvs.85%29) · [Windows TCP port forwarding](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-interface-portproxy)

```powershell
. {
    $identity = [Security.Principal.WindowsIdentity]::GetCurrent()
    $principal = [Security.Principal.WindowsPrincipal]::new($identity)
    if (-not $principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
        throw 'Open PowerShell with Run as administrator and paste this block again.'
    }

    curl.exe -fsSL -o NUL -w 'HTTP %{http_code}\n' http://127.0.0.1:8123/
    if ($LASTEXITCODE -ne 0) {
        throw 'Complete the Home Assistant startup check in step 4 first.'
    }

    # NDIS physical media 1 and 9 identify Wi-Fi adapters.
    $wifiAdapters = @(Get-NetAdapter -Physical | Where-Object {
        $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -in 1, 9
    })
    if ($wifiAdapters.Count -ne 1) {
        throw 'Connect one Wi-Fi adapter to the phone network and rerun this block.'
    }

    $wifi = $wifiAdapters[0]
    $wifiAddresses = @(Get-NetIPAddress -InterfaceIndex $wifi.ifIndex -AddressFamily IPv4 `
        -AddressState Preferred -ErrorAction SilentlyContinue | Where-Object { -not $_.SkipAsSource })
    if ($wifiAddresses.Count -ne 1) {
        throw 'The Wi-Fi adapter needs one preferred IPv4 address for this test.'
    }

    $wifiIf = $wifi.Name
    $wifiIp = $wifiAddresses[0].IPAddress
    $wifiProfile = (Get-NetConnectionProfile -InterfaceIndex $wifi.ifIndex -ErrorAction Stop).NetworkCategory.ToString()
    if ($wifiProfile -eq 'DomainAuthenticated') { $wifiProfile = 'Domain' }
    $haUrl = "http://${wifiIp}:18123"

    if ((Get-Service iphlpsvc).Status -ne 'Running') {
        Start-Service iphlpsvc -ErrorAction Stop
    }

    $listenPattern = "^\s*$([regex]::Escape($wifiIp))\s+18123\s+"
    $forward = netsh interface portproxy show v4tov4 |
        Where-Object { $_ -match $listenPattern } | Select-Object -First 1

    if (-not $forward) {
        netsh interface portproxy add v4tov4 "listenaddress=$wifiIp" listenport=18123 connectaddress=127.0.0.1 connectport=8123
        if ($LASTEXITCODE -ne 0) { throw 'Windows could not create the port forward.' }
    } elseif ($forward -notmatch '\s+127\.0\.0\.1\s+8123\s*$') {
        throw 'Port 18123 on the Wi-Fi address already forwards to another destination.'
    }

    netsh interface portproxy show v4tov4
    curl.exe -fsSL --retry 2 --retry-connrefused -o NUL -w 'HTTP %{http_code}\n' "$haUrl/"
    if ($LASTEXITCODE -ne 0) { throw 'The Windows Wi-Fi forward did not pass the HTTP check.' }
    [pscustomobject]@{ Adapter = $wifiIf; IPv4 = $wifiIp; FirewallProfile = $wifiProfile; AppUrl = $haUrl }
}
```

Look for a forwarding row from the detected Wi-Fi IPv4 on port `18123` to `127.0.0.1` on port `8123`. Both HTTP checks should show `HTTP 200`. Use the printed `AppUrl` after adding the phone-specific firewall rule in step 6 or 7.

## 6. Test outlet control from Android

Find the Android phone's IPv4 address in its Wi-Fi settings. In the same Administrator PowerShell session, enter that address at the prompt and add the rule. [Windows Firewall rules](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule)

```powershell
$phoneIp = Read-Host 'Android Wi-Fi IPv4 address'
$rule = @{
    Name = 'My-Project-HA-Android'
    DisplayName = 'My-Project Home Assistant Android test'
    Direction = 'Inbound'
    Action = 'Allow'
    Protocol = 'TCP'
    LocalPort = 18123
    InterfaceAlias = $wifiIf
    LocalAddress = $wifiIp
    RemoteAddress = $phoneIp
    Profile = $wifiProfile
}
New-NetFirewallRule @rule
```

Open the URL printed in step 5 in Android Chrome and confirm the login page loads. Use a test load on the chosen outlet and record its initial state so you can restore it.

1. Open the Home Assistant app, choose **Enter address manually**, and enter the same URL.
2. Sign in with the Home Assistant account created in the Windows browser. If asked to set a connection security level for HTTP, choose **Most secure** and select the current Wi-Fi as the home network.
3. Open **My-Project → Outlets**. Check that all 14 switches are visible. Turn **Outlet 01** ON, check the test load, and read the register from WSL2.
4. Turn **Outlet 01** OFF, check the test load again, and repeat the register read. [Android Companion app setup](https://companion.home-assistant.io/docs/getting_started/)

```bash
mbpoll -1 -r 1 "$pdu_ip"
```

Expect `[1]: 1` after ON and `[1]: 0` after OFF. To also verify the DUT's software state, run `uci -q get outlet.outlet1.poweron` in the serial terminal.

Check the reverse direction by changing the same outlet from WSL2. Allow one polling interval, about 10 seconds, after each write and confirm the Android switch follows. Restore the outlet to the initial state when finished.

```bash
mbpoll -r 1 "$pdu_ip" 1   # ON
# Check the Android switch and test load before sending OFF.
mbpoll -r 1 "$pdu_ip" 0   # OFF
```

## 7. Test outlet control from iOS

Connect the iPhone to the PC's Wi-Fi. Open **Settings → Wi-Fi**, tap the information button next to the connected network, and note the iPhone's IPv4 address. In the Administrator PowerShell session from step 5, enter that address at the prompt and add a firewall rule for the iPhone. Use the existing port forward. [Windows Firewall rules](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule)

```powershell
$iphoneIp = Read-Host 'iPhone Wi-Fi IPv4 address'
$iosRule = @{
    Name = 'My-Project-HA-iOS'
    DisplayName = 'My-Project Home Assistant iOS test'
    Direction = 'Inbound'
    Action = 'Allow'
    Protocol = 'TCP'
    LocalPort = 18123
    InterfaceAlias = $wifiIf
    LocalAddress = $wifiIp
    RemoteAddress = $iphoneIp
    Profile = $wifiProfile
}
New-NetFirewallRule @iosRule
```

Use a test load on the chosen outlet and record its initial state so you can restore it.

1. Open the URL printed in step 5 in Safari and confirm the Home Assistant login page loads.
2. In the Home Assistant app, choose **Enter address manually**, enter the same URL, and sign in. Tap **Allow** if iOS asks for local network access. If the app asks for an HTTP connection security level, choose **Most secure** and select the current Wi-Fi as the home network. [Companion app setup](https://companion.home-assistant.io/docs/getting_started/) · [iOS local network permission](https://support.apple.com/en-us/102229)
3. Open **My-Project → Outlets**. Confirm all 14 switches are visible. Turn **Outlet 01** ON and check the test load. Read the outlet register from WSL2.
4. Turn **Outlet 01** OFF and repeat the physical check and register read.

```bash
mbpoll -1 -r 1 "$pdu_ip"
```

Expect `[1]: 1` after ON and `[1]: 0` after OFF. To verify the DUT's software state, run `uci -q get outlet.outlet1.poweron` in the serial terminal.

Check the reverse direction by changing the same outlet from WSL2. Allow about 10 seconds after each write and confirm the iOS dashboard follows. Restore the outlet to its initial state when finished.

```bash
mbpoll -r 1 "$pdu_ip" 1   # ON
# Check the iOS switch and test load before sending OFF.
mbpoll -r 1 "$pdu_ip" 0   # OFF
```

## 8. Troubleshoot and close the test

| Symptom | Check |
|---|---|
| WSL2 cannot read the DUT | Check the bench Ethernet IP and cable, then confirm the DUT is listening on TCP `502`. |
| Windows can open localhost and the Wi-Fi URL times out | Run `netsh interface portproxy show v4tov4`. If the row for the current Wi-Fi IPv4 and port `18123` is missing, rerun the full step 5 block in Administrator PowerShell. If the row exists, check `Get-Service iphlpsvc` and `Get-NetTCPConnection -LocalAddress $wifiIp -LocalPort 18123 -State Listen`. |
| Windows can open the forwarded URL and the phone times out | Confirm the firewall rule's remote IP matches the phone's current Wi-Fi IP. Check whether the access point permits traffic between Wi-Fi clients. |
| PowerShell reports an invalid address | Rerun the address prompt, type the IPv4 address when the prompt appears, and press Enter. |
| Safari opens Home Assistant and the iOS app cannot connect | On the iPhone, open **Settings → Privacy & Security → Local Network** and enable Home Assistant. Check that the app uses the same URL as Safari. |
| The phone connects and outlets are unavailable | Run the WSL2 `mbpoll` read again and check `docker logs --tail 50 my-project-home-assistant`. Verify the DUT IP in `MY_PROJECT_DUT_HOST` for the Dockerfile path or the copied `secrets.yaml` for the bind mount. |


## 9. Remove the Windows forward and phone firewall rules

Android and iOS share one forward on the PC's Wi-Fi address at TCP port `18123`. After both tests, remove the shared forward and each phone's firewall rule. The cleanup reads the listen IP from the saved forward, so it also works after the PC's Wi-Fi IP changes.

If you used a different rule name in an earlier test, run this in Administrator PowerShell and copy the exact test rule names into `$phoneRules` below.

```powershell
Get-NetFirewallRule -DisplayName '*Home Assistant*test*' -ErrorAction SilentlyContinue |
    Select-Object Name, DisplayName
```

Run the cleanup in Administrator PowerShell.

```powershell
$forwardIps = @(netsh interface portproxy show v4tov4 | ForEach-Object {
    if ($_ -match '^\s*((?:[0-9]{1,3}\.){3}[0-9]{1,3})\s+18123\s+127\.0\.0\.1\s+8123\s*$') {
        $Matches[1]
    }
})
if ($forwardIps.Count -gt 1 -and $forwardIps -contains $wifiIp) {
    $forwardIps = @($wifiIp)
}
if ($forwardIps.Count -gt 1) {
    throw 'Multiple matching forwards were found. Run cleanup in the session used to create the test forward.'
}
if ($forwardIps.Count -eq 1) {
    netsh interface portproxy delete v4tov4 listenaddress=$($forwardIps[0]) listenport=18123
}
$phoneRules = @('My-Project-HA-Android', 'My-Project-HA-iOS')
Get-NetFirewallRule -Name $phoneRules -ErrorAction SilentlyContinue |
    Remove-NetFirewallRule

netsh interface portproxy show all
Get-NetFirewallRule -Name $phoneRules -ErrorAction SilentlyContinue
```

Confirm the test forward is gone from the list and the firewall query returns no test rules. For PC access, open `http://localhost:8123`.
