# Transparent L2 WiFi Bridge for ESP8266

This document describes the implementation of the transparent Layer 2 (L2) bridge for the ESP8266 repeater. Unlike a standard NAT-based repeater, this bridge allows AP-side clients to reside in the same subnet as the upstream network by performing **MAC Address Translation (MAT)**.

## 1. Architecture Overview

The bridge operates by intercepting packets between the `STA` (upstream) and `AP` (downstream) interfaces. Because 820.11 (WiFi) headers only support three MAC addresses in standard Station mode, the bridge must "hide" multiple clients behind its own STA MAC.

### Design Principles
- **MAT (MAC Address Translation):** The bridge rewrites the Ethernet source MAC of all upstream packets to its own STA MAC. For downstream packets, it uses a Forwarding Database (FDB) to restore the original client's destination MAC.
- **Asymmetric Hooks:** Different logic is applied to the AP and STA interfaces to handle the translation and redirection of traffic.
- **Deep Copy Forwarding:** All bridged packets are deep-copied into new `pbuf` structures. This prevents memory corruption caused by the asynchronous nature of the WiFi driver and pointer shifts within the local lwIP stack.
- **Subnet Isolation:** To prevent routing conflicts, the internal AP interface is assigned a dummy subnet (e.g., `172.31.255.1/24`), while clients receive 192.168.x.x addresses from the upstream gateway.

---

## 2. The Forwarding Database (FDB)

The FDB is a lookup table that maps a client's **IPv4 Address** to its **Hardware MAC Address**.

- **`fdb_insert(ip, mac)`**: Adds or updates an entry. Entries have a default TTL of 600 seconds.
- **`fdb_lookup(ip)`**: Returns the client MAC associated with an IP.
- **Learning Sources:**
  - Source IP and Source MAC of any packet arriving from the AP side.
  - Target Protocol Address (TPA) and Sender Hardware Address (SHA) from ARP packets.
  - Assigned `yiaddr` (Your IP) from intercepted DHCP ACK packets.

---

## 3. Traffic Flow Logic

### Upstream Path (AP Interface Hook)
**Function:** `bridge_input_ap`
1. **Learn:** Extract the client's Source IP and MAC and update the FDB.
2. **Deep Copy:** Copy the packet into a new contiguous buffer.
3. **Rewrite MAT:** Overwrite the Ethernet Source MAC with the STA MAC.
4. **ARP/IP Logic:** 
   - **ARP:** Intercepts requests for the STA IP and performs Proxy ARP; otherwise, forwards after rewriting SHA.
   - **IP:** Forwards IP traffic after rewriting Source MAC. If it's a DHCP request, trigger `snoop_dhcp_request`.
5. **Transmit:** Pass the modified packet to the STA interface's `linkoutput`.

### Downstream Path (STA Interface Hook)
**Function:** `bridge_input_sta`
1. **Filter:** If the packet is for the ESP's own management IP, deliver it to the local stack.
2. **Lookup/Action:**
   - **ARP:** If the requested IP is in the FDB, perform Proxy ARP to provide the client's real MAC.
   - **IP:** If the destination IP is in the FDB, rewrite the Ethernet Destination MAC with the client's real MAC.
3. **Identity Rewrite:** Overwrite Ethernet Source MAC with the AP MAC.
4. **Flood:** Broadcast/Multicast packets are flooded to the AP side.
5. **Transmit:** Pass the packet to the AP interface's `linkoutput`.

---

## 4. DHCP Transparency

Standard DHCP fails across a simple bridge because the `chaddr` (Hardware Address) and the Ethernet MAC disagree.

- **`snoop_dhcp_request`**: 
  - Rewrites the `chaddr` field in the DHCP header to the STA MAC.
  - **Option 61 (Client Identifier):** Injects the client's real MAC here. Modern DHCP servers use this to distinguish clients even if the `chaddr` is identical.
  - **Broadcast Flag:** Sets the broadcast bit (0x8000) to ensure the server broadcasts the reply.
- **`xid_map`**: Records the Transaction ID (XID) to map the incoming DHCP reply back to the correct client's MAC.

--- 

## 5. ARP & Cache Maintenance

- **Identity Consistency:** The bridge ensures that the ARP body (SHA/THA) always matches the Ethernet headers. This prevents "MAC mismatch" errors in modern OS security stacks.
- **Proxy ARP:** 
  - **Upstream (`bridge_input_ap`)**: If an ARP request is received from a client for the STA interface's own IP, the bridge intercept it and replies on behalf of the STA interface.
  - **Downstream (`bridge_input_sta`)**: If an ARP request is received from the upstream network for an IP present in the FDB, the bridge intercepts it and responds with the client's actual MAC address.
  - **Function**: `send_proxy_arp_reply` handles the creation and transmission of these crafted ARP replies.
- **Gratuitous ARP (GARP):** 
  - **Function:** `send_garp` and `arp_timer_func`
  - A background timer sends a Gratuitous ARP for every active FDB client to the upstream gateway every 30 seconds.
  - This keeps the upstream router's ARP cache alive for all bridged clients, preventing connectivity timeouts.
---

## 6. Diagnostic Commands

- **`show repeater`**: Lists all active clients in the FDB, their IPs, MACs, and remaining time until expiration.

