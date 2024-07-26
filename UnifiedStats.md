# What's this?
It's a brief description and guide to the new unified statistics Intel is developing for some of our drivers.

## Purpose
This page attempts to describe why this is here, and document the statistics themselves. Please note that **not every driver will have every statistic**.

## Background
### Purpose & Background
This effort is intended to provide a framework by which statistics gathered by Ethtool or similar tools, utilize a common naming scheme for Intel Ethernet Linux drivers.

When one utilizes Ethtool to read information from an Ethernet device, such as statistics, the driver returns a buffer with the strings for the various statistics.  There is no standard naming convention for these statistics.  Within Intel Ethernet devices there can be a lot of variations between the devices.

By way of example, an analysis of igb, ixgbe, i40e, iavf and ice drivers found only three common statistics:

* rx_bytes
* tx_bytes
* tx_errors
 
Some examples of differing strings representing the same data:
On ixgbe:

 * rx_pkts_nic
 * tx_pkts_nic

i40e has:

 * port.rx_packets
 * port.tx_packets

<br>

### Justification

While these strings are easily discernible by humans, it is a lot harder for an analytical engine that is examining this data.   There are a growing number of telemetry collection frameworks such as collectd, Telegraf and node_exporter being used by customers to gather and analyze data.  Intel has a whole team working on these frameworks to expose IA telemetry for customer use.  Having inconsistent strings is becoming increasingly frustrating for our customers. 

In addition to customers, our own validation teams use these statistics in their testing activities.  Without consistent statistic strings, the validation engineers need to spend time updating their scripts for each device specific statistic string used in their testing.

For these reasons and more, a common naming scheme has been created.

### Naming Schema
The naming schema was created to be human readable and easily parsed by an analytic engine (such as a script or other entity).  All statistic strings will be comprised of three components, **Where**, **Instance** and **Units**.  Each of these components is separated by an underscore "_"; if a component is comprised of more than one word, then those words are separated by a dash "-". 

An example statistic that shows this is xdp-rx-dropped_q-23_packets.   In this case the where is xdp-rx-dropped, the instance is q-23 and the unit is packets.

Not every statistic string will have the **instance** components, for example tx_errors, the where for this would be the device tx, the unit is errors, and the instance does not exist because there is only one; however there SHALL always be a **where** and **units** component.

Let's break down some example statistic strings:

Statistic String | 'Where' | 'Instance' | 'Units'
-|-|-|-
rx_bytes |	driver receive	| | bytes | 
veb-tx_pkts	| veb transmit	| | packets
tx_q-32_errors	| driver transmit	| queue 32|	errors
port-rx-ipv4-csum-offload_count	| device receive | | IPV4 checksum offload events/counter

-----

## Notes:
  * Ethtool statistics can only have 31 characters.  This is why we document the length.
  * We assume 3 digits for queue numbers, 2 digits for a traffic class.
  * `#'s` represent replaced numbers
      * The numbers shall be decimal.
      * The numbers shall not have leading zeros.
      * Example:  `###` is a 1, 2 or 3 digit decimal number without a leading zero.
      * <strong>String Length</strong> below assumes the longest expected number.
  * Items in <span style="color: rgb(192,192,192);">light grey</span> are not expected in Ethtool as they are already provided to the OS and can be extracted via sysfs or other means e.g.  <code>/sys/class/net/&lt;device&gt;/statistics</code> These are also called "netstats".


## Build flags:

<ul>
  <li>Drivers that support unified statistics use the same define.  </li>
  <li>This #define shall be <strong>UNIFIED_STATS</strong></li>
  <li>ice example: <code>make CFLAGS_EXTRA=-DUNIFIED_STATS install</code></li>
</ul>

<br>
<br>

# Statistics names and descriptions

**NOTE: This table is a superset of all statistics implemented by all Intel drivers and does not dictate what statistics a specific driver will support. A specific driver may not implement all the statistics listed in this table.**

<table class="wrapped relative-table">
  <tbody>
    <tr>
      <th>Statistic String</th>
      <th colspan="1">String Length (see above)</th>
      <th>Source</th>
      <th>Description</th>
      <th>Comment</th>
    </tr>
    <tr>
      <th>port-mac-local_faults</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of local faults in L1, usually caused by the other side not providing a carrier of some kind (like not sending laser light) </td>
      <td>many of these could indicate an unstable link or cable problem, typically causes link down</td>
    </tr>
    <tr>
      <th>port-mac-remote_faults</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of remote faults in L1, usually caused by the other side reporting that this side is generating some problem (like not sending laser light)</td>
      <td>usually causes link down</td>
    </tr>
    <tr>
      <th>port-rx_bytes</th>
      <td colspan="1">13</td>
      <td>physical port</td>
      <td>total number of bytes received by the port</td>
      <td>packets are counted when they arrive and pass basic edge filters like for MAC match, broadcast, or multicast match, does not imply the packet was delivered to a queue</td>
    </tr>
    <tr>
      <th>port-rx_size-64_pkts</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of packets received that are 64 bytes in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx_size-127_pkts</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets received that are between 65 and 127 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx_size-255_pkts</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets received that are between 128 and 255 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx_size-511_pkts</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets received that are between 256 and 511 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx_size-1023_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of packets received that are between 512 and 1023 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx_size-1522_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of packets received that are between 1024 and 1522 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx_size-jumbo_pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of packets received that are larger than 1522 bytes in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-arfs-tcpv4-pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of IPv4 TCP packets received that match an adaptive receive flow steering rule</td>
      <td>Good to test if ARFS is working, once enabled.</td>
    </tr>
    <tr>
      <th>port-rx-arfs-tcpv6-pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of IPv6 TCP packets received that match an adaptive receive flow steering rule</td>
      <td>Good to test if ARFS is working, once enabled.</td>
    </tr>
    <tr>
      <th>port-rx-arfs-udpv4-pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of IPv4 UDP packets received that match an adaptive receive flow steering rule</td>
      <td>Good to test if ARFS is working, once enabled.</td>
    </tr>
    <tr>
      <th>port-rx-arfs-udpv6-pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of IPv6 UDP packets received that match an adaptive receive flow steering rule</td>
      <td>Good to test if ARFS is working, once enabled.</td>
    </tr>
    <tr>
      <th>port-rx-broadcast_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of broadcast packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-crc_errors</th>
      <td colspan="1">18</td>
      <td>physical port</td>
      <td>number of packets the port has received with an invalid CRC</td>
      <td>CRC error packets are typically dropped on ingress.</td>
    </tr>
    <tr>
      <th>port-rx-csum_errors</th>
      <td colspan="1">19</td>
      <td>physical port</td>
      <td>number of packets the port has received with an invalid checksum</td>
      <td>CSUM error packets are counted, but handed up to stack without offload for recheck/drop by the stack.</td>
    </tr>
    <tr>
      <th>port-rx-dropped_pkts</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of receive packets the port has dropped</td>
      <td>useful for debugging when PCIe is too slow (many causes), and implies the amount of FIFO space dedicated for this type of packet was exhausted. Remedies include moving card to another slot, or sometimes modifying power management settings of the CPU.</td>
    </tr>
    <tr>
      <th>port-rx-fdir_flushed</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of times the flow director table was erased</td>
      <td>occurs normally when ATR is in use, when the flow table fills all entries.</td>
    </tr>
    <tr>
      <th>port-rx-fdir-atr</th>
      <td colspan="1">16</td>
      <td>physical port</td>
      <td>number of times a flow director application targeted (ATR) routing rule matched for incoming packets</td>
      <td>Good to know when ATR is working</td>
    </tr>
    <tr>
      <th>port-rx-fdir-atr_status</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>boolean, 1 indicating that application targeted routing is enabled, 0 indicating that it is not</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-fdir-atr-tunnel</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of times a flow director application targeted routing rule matched for incoming packets that were encapsulated in a tunnel</td>
      <td>Good to know when tunnel packet ATR is working.</td>
    </tr>
    <tr>
      <th>port-rx-fdir-sideband</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of times a user defined rule has matched a receive packet</td>
      <td>Good for checking if manually added rules are triggering</td>
    </tr>
    <tr>
      <th>port-rx-fdir-sideband-status</th>
      <td colspan="1">28</td>
      <td>physical port</td>
      <td>boolean value, 1 indicating that a sideband (user defined) flow director rule has been created</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-fragmented_pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of fragmented packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-illegal_bytes</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of invalid bytes receieved at L1 </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-ipv4-csum_errors</th>
      <td colspan="1">24</td>
      <td>physical port</td>
      <td>number of IPv4 packets received that the checksum offload found an error on</td>
      <td>Means the hardware failed the checksum check on a packet, debug stat</td>
    </tr>
    <tr>
      <th>port-rx-ipv4-csum-offload_count</th>
      <td colspan="1">31</td>
      <td>physical port</td>
      <td>number of IPv4 packets received that the checksum offload was used on</td>
      <td>Hardware checked the csum and marked it offloaded in the descriptor, debug stat</td>
    </tr>
    <tr>
      <th>port-rx-jabber_pkts</th>
      <td colspan="1">19</td>
      <td>physical port</td>
      <td>number of jabber packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-length_errors</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets the port has received with an invalid length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-low-power-idle_count</th>
      <td colspan="1">28</td>
      <td>physical port</td>
      <td>number of tims the port has transitioned in and out of low power mode</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-low-power-idle_status</th>
      <td colspan="1">29</td>
      <td>physical port</td>
      <td>boolean value, 1 indication that lower power idle is enabled, 0 indicating that it is not</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-multicast_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of multicast packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-oversized_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of oversized packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-sctp-csum_errors</th>
      <td colspan="1">24</td>
      <td>physical port</td>
      <td>number of stream control transmission protocol (SCTP) packets received that the checksum offload found an error on</td>
      <td>SCTP checksum offload check failed, debug stat</td>
    </tr>
    <tr>
      <th>port-rx-sctp-csum-offload_count</th>
      <td colspan="1">31</td>
      <td>physical port</td>
      <td>number of receive packets the stream control transmission protocol offload was used on</td>
      <td>SCTP checksum offload passed, debug stat</td>
    </tr>
    <tr>
      <th>port-rx-tcp-csum_errors</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of TCP packets received that the checksum offload found an error on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-rx-tcp-csum-offload_count</th>
      <td colspan="1">30</td>
      <td>physical port</td>
      <td>number of TCP packets received that checksum offload was used on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-rx-udp-csum_errors</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of UDP packets received that the checksum offload found an error on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-rx-udp-csum-offload_count</th>
      <td colspan="1">30</td>
      <td>physical port</td>
      <td>number of UDP packets received that checksum offload was used on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-rx-undersized_pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of undersized packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-unicast_pkts</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of unicast packets the port has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-vlan-offload_count</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>number of packets received that the vlan offload was used on</td>
      <td>counts the number of times a vlan was offloaded by hardware, debug stat</td>
    </tr>
    <tr>
      <th>port-rx-xoff_events</th>
      <td colspan="1">19</td>
      <td>physical port</td>
      <td>number of xoff packets the port has received</td>
      <td>L2 flow control transmit pause requested</td>
    </tr>
    <tr>
      <th>port-rx-xoff_prio-##_events</th>
      <td colspan="1">27</td>
      <td>physical port</td>
      <td>number of xoff packets the port has received for priority ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-xon_events</th>
      <td colspan="1">18</td>
      <td>physical port</td>
      <td>number of xon packets the port has received</td>
      <td>L2 flow control transmit pause cancelled</td>
    </tr>
    <tr>
      <th>port-rx-xon_prio-##_events</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>number of xon packets the port has received for priority ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-rx-xon2xoff_prio-##_events</th>
      <td colspan="1">31</td>
      <td>physical port</td>
      <td>number of times a transition between xon to xoff has occurred for priority ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_bytes</th>
      <td colspan="1">13</td>
      <td>physical port</td>
      <td>number of bytes the port has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_errors</th>
      <td colspan="1">14</td>
      <td>physical port</td>
      <td>number of errors the port has encountered on transmit</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-64_pkts</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of packets transmitted that are 64 bytes in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-127_pkts</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets transmitted that are between 65 and 127 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-255_pkts</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets transmitted that are between 128 and 255 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-511_pkts</th>
      <td colspan="1">21</td>
      <td>physical port</td>
      <td>number of packets transmitted that are between 256 and 511 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-1023_pkts</th>
      <td colspan="1">
        <p>22</p>
        <p>
          <br/>
        </p>
      </td>
      <td>physical port</td>
      <td>number of packets transmitted that are between 512 and 1023 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-1522_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of packets transmitted that are between 1024 and 1522 bytes (inclusive) in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx_size-jumbo_pkts</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of packets transmitted that are larger than 1522 bytes in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-dropped_link-down_pkts</th>
      <td colspan="1">30</td>
      <td>physical port</td>
      <td>number of packets the port has dropped due to the link being down</td>
      <td>packets attempted to transmit while link was down (flushed in order to not block driver)</td>
    </tr>
    <tr>
      <th>port-tx-dropped_pkts</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of packets the port has dropped </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-ipv4-csum-offload_count</th>
      <td colspan="1">23</td>
      <td>physical port</td>
      <td>number of IPv4 packets transmitted that the checksum offload was used on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-layer-3-csum_errors</th>
      <td colspan="1">27</td>
      <td>physical port</td>
      <td>number of packets transmitted that had an invalid layer 3 checksum</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-layer-4-csum_errors</th>
      <td colspan="1">27</td>
      <td>physical port</td>
      <td>number of packets transmitted that had an invalid layer 4 checksum</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-low-power-idle_count</th>
      <td colspan="1">28</td>
      <td>physical port</td>
      <td>number of times the port has transitioned to a low power state</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-low-power-idle_status</th>
      <td colspan="1">29</td>
      <td>physical port</td>
      <td>boolean value, 1 indicating lower power idle is active, 0 indicating inactive</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-multicast_pkts</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of multicast packets the port has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-sctp-csum-offload_count</th>
      <td colspan="1">31</td>
      <td>physical port</td>
      <td>number of transmit packets the stream control transmission protocol (SCTP) offload was used on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-tcp-csum-offload_count</th>
      <td colspan="1">30</td>
      <td>physical port</td>
      <td>number of TCP packets the transmit checksum offload was used on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-tcp-segments_count</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>number of times Transmit Segmentation offload was used for TCP traffic</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-timeout_events</th>
      <td colspan="1">22</td>
      <td>physical port</td>
      <td>number of times a timeout has occurred on transmit</td>
      <td>this counter indicates the number of transmit timeouts the driver has seen, usually indicating a larger problem</td>
    </tr>
    <tr>
      <th>port-tx-timestamp_cleared</th>
      <td colspan="1">25</td>
      <td>physical port</td>
      <td>Number of times timestamp configuration has been cleared due to an undetermined error condition</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-timestamp_skipped</th>
      <td colspan="1">25</td>
      <td>physical port</td>
      <td>Driver didn't have an available resource for transmit time-stamping</td>
      <td>packet was sent, but without a timestamp due to hardware being busy with other timestamps that are outstanding</td>
    </tr>
    <tr>
      <th>port-tx-timestamp_timeouts</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>Number of times timestamp configuration has been cleared due to an undetermined error condition</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-udp-csum-offload_count</th>
      <td colspan="1">30</td>
      <td>physical port</td>
      <td>number of UDP transmit packets checksum offload was used on</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-udp-segments_count</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>number of times Transmit Segmentation offload was used for UDP traffic</td>
      <td>debug stat</td>
    </tr>
    <tr>
      <th>port-tx-unicast_pkts</th>
      <td colspan="1">20</td>
      <td>physical port</td>
      <td>number of unicast packets the port has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-vlan-offload_count</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>number of packets transmitted that the vlan offload was used on</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-xoff_events</th>
      <td colspan="1">19</td>
      <td>physical port</td>
      <td>number of xoff packets the port has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-xoff_prio-##_events</th>
      <td colspan="1">26</td>
      <td>physical port</td>
      <td>number of xoff packets the port has transmitted for priority ##</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-xon_events</th>
      <td colspan="1">18</td>
      <td>physical port</td>
      <td>number of xon packets the port has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-tx-xon_prio-##_events</th>
      <td colspan="1">25</td>
      <td>physical port</td>
      <td>number of xon packets the port has transmitted for priority ##</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>port-vf-admin-q_requests</th>
      <td colspan="1">24</td>
      <td>physical port</td>
      <td>number of queue requests the vf has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx_q-###_bytes</th>
      <td colspan="1">14</td>
      <td>driver</td>
      <td>number of bytes received on queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx_q-###_pkts</th>
      <td colspan="1">13</td>
      <td>driver</td>
      <td>number of packets received on queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-broadcast_pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>number of broadcast packets the driver has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-dropped_pkts</th>
      <td colspan="1">15</td>
      <td>driver</td>
      <td>number of incoming packets the driver has dropped</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-l2-forward_q-###_bytes</th>
      <td colspan="1">25</td>
      <td>driver</td>
      <td>number of bytes received by the L2 forward filter for queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-l2-forward_q-###_pkts</th>
      <td colspan="1">24</td>
      <td>driver</td>
      <td>number of packets received by the L2 forward filter for queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-multicast_pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>number of multicast packets the driver has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-page-alloc-fail_events</th>
      <td colspan="1">25</td>
      <td>driver</td>
      <td>number of times the driver was unable to allocate receive buffers</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-unicast_pkts</th>
      <td colspan="1">15</td>
      <td>driver</td>
      <td>number of packets the driver has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>rx-unknown-protocol_pkts</th>
      <td colspan="1">24</td>
      <td>driver</td>
      <td>number of unknown protocol packets received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx_q-###_bytes</th>
      <td colspan="1">14</td>
      <td>driver</td>
      <td>number of bytes transmitted on queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx_q-###_pkts</th>
      <td colspan="1">13</td>
      <td>driver</td>
      <td>number of packets transmitted on queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx_size-64_pkts</th>
      <td colspan="1">15</td>
      <td>driver</td>
      <td>
        <span>number of packets transmitted that are 64 bytes in length</span>
      </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span>tx_size-127_pkts</span>
      </th>
      <td colspan="1">16</td>
      <td colspan="1">
        <span>driver</span>
      </td>
      <td colspan="1">
        <span>number of packets transmitted that are between 65 and 127 bytes (inclusive) in length</span>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span>tx_size-255_pkts</span>
      </th>
      <td colspan="1">16</td>
      <td colspan="1">
        <span>driver</span>
      </td>
      <td colspan="1">
        <span>number of packets transmitted that are between 128 and 255 bytes (inclusive) in length</span>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span>tx_size-511_pkts</span>
      </th>
      <td colspan="1">16</td>
      <td colspan="1">
        <span>driver</span>
      </td>
      <td colspan="1">
        <span>number of packets transmitted that are between 256 and 511 bytes (inclusive) in length</span>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span>tx_size-1023_pkts</span>
      </th>
      <td colspan="1">17</td>
      <td colspan="1">
        <span>driver</span>
      </td>
      <td colspan="1">
        <span>number of packets transmitted that are between 512 and 1023 bytes (inclusive) in length</span>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span>tx_size-1522_pkts</span>
      </th>
      <td colspan="1">17</td>
      <td colspan="1">
        <span>driver</span>
      </td>
      <td colspan="1">
        <span>number of packets transmitted that are between 1023 and 1522 bytes (inclusive) in length</span>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx_size-jumbo_pkts</th>
      <td colspan="1">18</td>
      <td>driver</td>
      <td>number of jumbo packets transmitted that are larger that 1522 bytes in length</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx-broadcast_pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>number of broadcast packets the tx has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>
        <p>tx-busy_events</p>
        <p>
          <br/>
        </p>
      </th>
      <td colspan="1">14</td>
      <td>driver</td>
      <td>number of times the transmitter was busy</td>
      <td>indication that the driver returned NETDEV_TX_BUSY to the stack on a transmit, usually indicating a driver problem</td>
    </tr>
    <tr>
      <th>tx-collision_pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>
        <br/>
      </td>
      <td>not used</td>
    </tr>
    <tr>
      <th>tx-force-writeback_events</th>
      <td colspan="1">
        <p>25</p>
      </td>
      <td>driver</td>
      <td>number of times the driver had to force a descriptor write-back</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx-l2-forward_q-###_bytes</th>
      <td colspan="1">25</td>
      <td>driver</td>
      <td>number of bytes transmitted by the L2 forward filter for queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx-l2-forward_q-###_pkts</th>
      <td colspan="1">24</td>
      <td>driver</td>
      <td>number of packets transmitted  by the L2 forward filter for queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx-linearized_pkts</th>
      <td colspan="1">18</td>
      <td>driver</td>
      <td>number of packets the transmit routine made into a single buffer send</td>
      <td>counts transmit coalesce events, extreme slow down in performance will result</td>
    </tr>
    <tr>
      <th>tx-multicast_pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>number of multicast packets transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>tx-unicast_pkts</th>
      <td colspan="1">15</td>
      <td>driver</td>
      <td>number of unicast packets transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx_bytes</th>
      <td colspan="1">12</td>
      <td>driver</td>
      <td>number of bytes the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx_traffic-class-##_bytes</th>
      <td colspan="1">29</td>
      <td>driver</td>
      <td>number of traffic class ## bytes the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx_traffic-class-##_pkts</th>
      <td colspan="1">28</td>
      <td>driver</td>
      <td>number of traffic class n packets the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx-broadcast_pkts</th>
      <td colspan="1">21</td>
      <td>driver</td>
      <td>number of broadcast packets the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx-discarded_pkts</th>
      <td colspan="1">21</td>
      <td>driver</td>
      <td>number of discarded packets the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx-multicast_pkts</th>
      <td colspan="1">21</td>
      <td>driver</td>
      <td>number of multicast packets the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx-unicast_pkts</th>
      <td colspan="1">19</td>
      <td>driver</td>
      <td>number of unicast packets the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-rx-unknown-protocol_pkts</th>
      <td colspan="1">28</td>
      <td>driver</td>
      <td>number of unknown protocol packets the veb has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx_bytes</th>
      <td colspan="1">12</td>
      <td>driver</td>
      <td>number of bytes transmitted by the virtual ethernet bridge</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx_traffic-class-##_bytes</th>
      <td colspan="1">28</td>
      <td>driver</td>
      <td>number of traffic class n bytes the veb has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx_traffic-class-##_pkts</th>
      <td colspan="1">29</td>
      <td>driver</td>
      <td>number of traffic class n packets the veb has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx-broadcast_pkts</th>
      <td colspan="1">21</td>
      <td>driver</td>
      <td>number of broadcast packets the veb has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx-discarded_pkts</th>
      <td colspan="1">21</td>
      <td>driver</td>
      <td>number of discarded packets the veb has discarded</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx-multicast_pkts</th>
      <td colspan="1">21</td>
      <td>driver</td>
      <td>number of multicast packets the veb has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>veb-tx-unicast_pkts</th>
      <td colspan="1">19</td>
      <td>driver</td>
      <td>number of unicast packets the veb has transmitted</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx_q-###_bytes</th>
      <td colspan="1">18</td>
      <td>driver</td>
      <td>number of queue n bytes the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx_q-###_pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>number of queue ### packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx-tx_q-###_pkts</th>
      <td colspan="1">15</td>
      <td>driver</td>
      <td>number of XDP packets redirected from receive to transmit for queue ###</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx-dropped_q-###_pkts</th>
      <td colspan="1">25</td>
      <td>driver</td>
      <td>number of dropped queue n packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx-passed_q-###_pkts</th>
      <td colspan="1">24</td>
      <td>driver</td>
      <td>number of passed queue n packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx-redirected_q-###_pkts</th>
      <td colspan="1">28</td>
      <td>driver</td>
      <td>number of redirected queue ### packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx-redir-fail_q-###_pkts</th>
      <td colspan="1">28</td>
      <td>driver</td>
      <td>number of redirect failed queue ### packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-rx-unknown_q-###_pkts</th>
      <td colspan="1">
        <p>25</p>
      </td>
      <td>driver</td>
      <td>number of unknown queue n packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-tx_q-###_bytes</th>
      <td colspan="1">18</td>
      <td>driver</td>
      <td>number of queue n bytes the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th>xdp-tx_q-###-pkts</th>
      <td colspan="1">17</td>
      <td>driver</td>
      <td>number of queue n packets the XDP has received</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span>xdp-tx-fail_q-###_pkts</span>
      </th>
      <td colspan="1">22</td>
      <td colspan="1">driver</td>
      <td colspan="1">number of queue n packets that XDP failed to transmit</td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">rx_vf-###_bytes</span>
      </th>
      <td colspan="1">15</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of bytes received by vf ###</td>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
      </td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">rx_vf-###_pkts</span>
      </th>
      <td colspan="1">14</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of packets received by vf ##</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">rx-multicast_vf-###_pkts</span>
      </th>
      <td colspan="1">24</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of multicast packets received by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">rx-broadcast_vf-###_pkts</span>
      </th>
      <td colspan="1">24</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of broadcast packets received by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">rx-discarded_vf-###_pkts</span>
      </th>
      <td colspan="1">24</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of receive packets discarded by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">rx_vf-###_errors</span>
      </th>
      <td colspan="1">
        <p>16</p>
      </td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of receive errors counted by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">tx_vf-###_bytes</span>
      </th>
      <td colspan="1">15</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of bytes transmitted by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">tx_vf-###_pkts</span>
      </th>
      <td colspan="1">14</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of packets transmitted by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">tx-multicast_vf-###_pkts</span>
      </th>
      <td colspan="1">
        <p>24</p>
      </td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of multicast packets transmitted by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">tx-broadcast_vf-###_pkts</span>
      </th>
      <td colspan="1">24</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of broadcast packets transmitted by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">tx-discarded_vf-###_pkts</span>
      </th>
      <td colspan="1">24</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of transmit packets discarded by vf ###</td>
    </tr>
    <tr>
      <th>
        <span style="color: rgb(192,192,192);">tx_vf-###_errors</span>
      </th>
      <td colspan="1">16</td>
      <td>
        <span>rtnl_link_stats64</span>
      </td>
      <td>number of transmit errors counted by vf ###</td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_packets</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">rtnl_link_stats64</td>
      <td colspan="1">Comment in if_link.h: total packets received</td>
      <td colspan="1">Not expected to be in Ethtool.
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_packets</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: total packets transmitted</span>
      </td>
      <td colspan="1">
            <span>Not expected to be in Ethtool.</span>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>
            <span class="s3">rx_bytes</span>
          </strong>
        </span>
      </th>
      <td colspan="1">N/A</td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: total bytes received</td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_bytes</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: total bytes transmitted</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: bad packets received</td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
          <span>Comment in if_link.h: bad packets received</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_dropped</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: no space in linux buffers</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_dropped</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: no space in linux buffers</span>
        </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>multicast</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: multicast packets received</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>collisions</strong>
        </span>
      </th>
      <td colspan="1">N/A</td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_length_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
          <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_over_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: receiver ring buff overflow</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_crc_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: recved pkt with crc error</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_frame_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: recv'd frame alignment error</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>
            <span class="s3">rx_fifo_errors</span>
          </strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: recv'r fifo overrun</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_missed_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: receiver missed packet</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_aborted_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_carrier_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_fifo_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_heartbeat_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>tx_window_errors</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_compressed</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: (none)</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
    <tr>
      <th colspan="1">
        <span style="color: rgb(192,192,192);">
          <strong>rx_nohandler</strong>
        </span>
      </th>
      <td colspan="1">
        <span>N/A</span>
      </td>
      <td colspan="1">
        <span>rtnl_link_stats64</span>
      </td>
      <td colspan="1">
        <span>Comment in if_link.h: dropped, no handler found</span>
      </td>
      <td colspan="1">
        <p>
            <span>Not expected to be in Ethtool.</span>
        </p>
      </td>
    </tr>
  </tbody>
</table>
