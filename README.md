# Cisco Packet Tracer - Wi-Fi Network Project

## Project Overview

This project demonstrates the design and implementation of a **wireless network infrastructure** using Cisco Packet Tracer. The network includes access points, a wired backbone, DHCP server, and multiple wireless clients with WPA2 security.

---

## Network Topology

```
                        Internet
                          |
                    [Core Router]
                    192.168.1.1
                          |
                    [Core Switch]
                    192.168.1.2
                    /      |      \
                  /        |        \
            [AP-1]     [AP-2]    [AP-3]
         192.168.1.10  .1.11    .1.12
            /   |  \     /  \     / \
         [PC] [Laptop] [Mobile] [Tablet]
                     (DHCP Clients)
                          |
                   [DHCP Server]
                   192.168.1.50
```

---

## Project Components

### **Hardware Devices**

| Device | Model | IP Address | Purpose |
|--------|-------|------------|---------|
| Router | Cisco 2911 | 192.168.1.1 | Network gateway & routing |
| Switch | Catalyst 2960 | 192.168.1.2 | Wired network backbone |
| AP-1 | Linksys WAP300N | 192.168.1.10 | Primary access point |
| AP-2 | Linksys WAP300N | 192.168.1.11 | Secondary access point |
| AP-3 | Linksys WAP300N | 192.168.1.12 | Tertiary access point |
| DHCP Server | Generic Server | 192.168.1.50 | Dynamic IP assignment |
| Wireless Clients | Laptop/PC/Mobile | 192.168.1.100-200 | DHCP assigned IPs |

---

## Network Configuration

### **SSID Details**

- **Network Name (SSID)**: `OfficeWiFi`
- **Security Protocol**: WPA2-Personal
- **Encryption**: AES
- **Passphrase**: `SecurePassword123!`
- **Frequency**: 2.4 GHz (802.11b/g/n)

### **IP Addressing Scheme**

- **Network**: 192.168.1.0/24
- **Router IP**: 192.168.1.1
- **AP IP Range**: 192.168.1.10 - 192.168.1.12
- **DHCP Server IP**: 192.168.1.50
- **DHCP Pool**: 192.168.1.100 - 192.168.1.200
- **Usable Host Range**: 192.168.1.1 - 192.168.1.200

---

## Setup Instructions

### **Phase 1: Physical Connections**

1. Connect Router (Fa0/0) to Switch (Fa0/1) with Ethernet cable
2. Connect each AP to Switch with Ethernet cables
3. Connect DHCP Server to Switch with Ethernet cable
4. Wireless clients will connect via Wi-Fi (no cable needed)

### **Phase 2: Router Configuration**

See `configs/router-config.txt` for detailed CLI commands.

**Key Settings:**
- Interface: FastEthernet0/0
- IP Address: 192.168.1.1/24
- DHCP Pool: LAN_POOL (192.168.1.100 - 192.168.1.200)
- Default Gateway: 192.168.1.1

### **Phase 3: Switch Configuration**

See `configs/switch-config.txt` for detailed CLI commands.

**Key Settings:**
- Vlan 1 IP: 192.168.1.2/24
- Default Gateway: 192.168.1.1

### **Phase 4: Access Point Configuration**

See `configs/ap-config.txt` for detailed configuration steps.

**Key Settings (per AP):**
- SSID: OfficeWiFi
- Security Mode: WPA2-Personal
- Passphrase: SecurePassword123!
- DHCP: Enabled
- IP Address: 192.168.1.10/11/12

### **Phase 5: DHCP Server Configuration**

See `configs/dhcp-config.txt` for detailed setup.

**Key Settings:**
- DHCP Service: Enabled
- IP Pool Start: 192.168.1.100
- IP Pool End: 192.168.1.200
- Default Gateway: 192.168.1.1
- DNS Server: 8.8.8.8

### **Phase 6: Wireless Client Configuration**

1. Open Wireless Manager on each client
2. Select SSID: "OfficeWiFi"
3. Enter Passphrase: "SecurePassword123!"
4. Configure IP as DHCP
5. Wait for IP assignment (192.168.1.100+)

---

## Testing & Verification

### **Connectivity Tests**

From any wireless client, verify connectivity:

```
ipconfig                          # View assigned IP
ping 192.168.1.1                  # Test router
ping 192.168.1.50                 # Test DHCP server
ping 192.168.1.2                  # Test switch
ping 192.168.1.[other_client_ip]  # Test inter-client communication
```

### **Expected Results**

✅ All ping requests should succeed with reply times < 1ms
✅ DHCP clients should receive IPs in 192.168.1.100-200 range
✅ All devices should be reachable from any network location

---

## Configuration Files

All configuration files are provided in the `/configs` directory:

- `router-config.txt` - Core router CLI commands
- `switch-config.txt` - Switch CLI commands
- `ap-config.txt` - Access point setup steps
- `dhcp-config.txt` - DHCP server configuration
- `client-config.txt` - Wireless client setup guide

---

## Security Features

| Feature | Configuration |
|---------|---------------|
| **Encryption** | AES (128-bit) |
| **Authentication** | WPA2-Personal (PSK) |
| **Passphrase** | SecurePassword123! (min 8 chars, alphanumeric + special) |
| **DHCP Pool** | Limited range (100 clients max) |
| **Default Access** | All wireless clients get same access level |

---

## Advanced Features (Optional Enhancements)

### **1. Multi-SSID Setup**
Create separate SSIDs for:
- `OfficeWiFi` (Employee access)
- `GuestWiFi` (Limited guest access)

### **2. Band Steering**
Configure dual-band APs (2.4GHz + 5GHz):
- 2.4GHz: Better range, lower speed
- 5GHz: Shorter range, higher speed

### **3. Roaming Support**
- Configure same SSID/PSK on all APs
- Enable 802.11k, 802.11v for seamless roaming

### **4. QoS (Quality of Service)**
- Prioritize voice/video traffic
- Implement bandwidth limits per SSID

### **5. Guest Network Isolation**
- Separate VLAN for guest devices
- Block inter-VLAN communication

### **6. Monitoring & Logging**
- Configure Syslog server
- Enable AP logging

---

## Troubleshooting Guide

### **Problem: Clients cannot connect to Wi-Fi**

**Solutions:**
1. Verify SSID is broadcasting (not hidden)
2. Check WPA2 passphrase (case-sensitive)
3. Ensure AP is powered on and configured
4. Reset wireless manager on client device

### **Problem: No IP address assigned**

**Solutions:**
1. Verify DHCP server is running
2. Check DHCP pool settings (start/end IPs)
3. Verify router DHCP configuration
4. Restart DHCP service
5. Check client DHCP setting is enabled

### **Problem: Poor Wi-Fi signal strength**

**Solutions:**
1. Reposition APs to central locations
2. Increase AP transmit power
3. Change wireless channel (1, 6, or 11 for 2.4GHz)
4. Reduce interference (microwave, cordless phones, etc.)
5. Add more APs for better coverage

### **Problem: Slow network speed**

**Solutions:**
1. Check for interference on current channel
2. Switch to less congested channel
3. Reduce number of connected clients
4. Increase AP transmit power
5. Verify no QoS limiting bandwidth

### **Problem: Cannot ping between clients**

**Solutions:**
1. Verify both clients have valid IPs (ipconfig)
2. Check if firewall ACLs are blocking traffic
3. Verify clients are on same subnet
4. Check AP-to-Switch connectivity
5. Verify router routing configuration

---

## Performance Metrics

### **Expected Performance**

| Metric | Value |
|--------|-------|
| Data Rate (2.4GHz 802.11n) | Up to 150 Mbps |
| Range (Indoor) | 30-50 meters |
| Maximum Clients per AP | 20-30 |
| Latency | < 10ms (local) |
| Throughput | 80-120 Mbps (realistic) |

---

## Project Learning Outcomes

After completing this project, you will understand:

✅ Wireless network topology design
✅ Access point configuration and deployment
✅ DHCP server setup and IP pool management
✅ WPA2 security implementation
✅ Network testing and troubleshooting
✅ IP addressing and subnetting
✅ Wired-to-wireless network integration
✅ Basic network monitoring

---

## References & Resources

- [Cisco Packet Tracer Documentation](https://www.cisco.com/c/en/us/support/security/packet-tracer/)
- [IEEE 802.11 Wi-Fi Standards](https://en.wikipedia.org/wiki/IEEE_802.11)
- [WPA2 Security Guide](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access)
- [DHCP Protocol Overview](https://tools.ietf.org/html/rfc2131)

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-05-30 | Initial project setup with basic Wi-Fi network |
| 1.1 | TBD | Multi-SSID and advanced features |
| 2.0 | TBD | Enterprise-grade security implementation |

---

## Author

**Project Lead**: ingamming2945-coder

---

## License

This project is open source and available under the MIT License.

---

## Contact & Support

For questions or issues related to this project:
- 📧 Email: [Your Email]
- 💬 GitHub Issues: [Create an issue in this repository]
- 📖 Documentation: See `/docs` directory

---

**Last Updated**: 2026-05-30
