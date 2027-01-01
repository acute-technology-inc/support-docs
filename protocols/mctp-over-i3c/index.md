# MCTP over I3C (Management Component Transport Protocol over I3C)

MCTP (Management Component Transport Protocol) over I3C lets system management controllers (such as BMC, EC, NIC, GPU) communicate over the MIPI I3C bus. Versus MCTP over I2C, it offers higher speed, lower power, and more flexible device management.

MCTP is transport-independent and can run over PCIe, I2C, I3C, UART, Ethernet, and similar layers. For channel-prefix differences, see [Settings](https://acute-technology-inc.github.io/support-docs/protocols/settings/index.md).

## Decode Settings

MCTP over I3C Decode Settings

- **Channel:** Assign SCL / SDA to logic analyzer channels.
- **Destination Address Configuration:** Set device addresses and corresponding protocols (opens the address table; Default restores the specification default address ladder).
- **Advanced Decode Setting:** Show detailed meaning of raw data. Field enabled (Enable) per protocol when checked. Default: Control / PLDM / NCSI / Ethernet / SPDM **cleared**.
  - Control / PLDM / NCSI / Ethernet / NVME / SPDM / Vendor PCI / Vendor IANA
- **SPDM Startup Setting:** SPDM startup parameters. Default: Signature (S) **256**, HashCnt (H) **2**, Ext-AsymCnt (A) **1**, Ext-HashCnt (E) **1**.

## Result

MCTP over I3C decode result

**Error column:** Lists what is wrong with the packet, separated by commas. The same errors are red in the waveform area.

| Text           | Meaning                                                                                                     |
| -------------- | ----------------------------------------------------------------------------------------------------------- |
| `NACK`         | The address or a byte was not accepted                                                                      |
| `T-bit parity` | Wrong parity in the T bit of a written byte                                                                 |
| `PEC`          | The packet error code differs from the calculated one                                                       |
| `No PEC`       | The packet ends before its PEC                                                                              |
| `HeaderVer`    | The header version is not 1                                                                                 |
| `PktSeq`       | The packet sequence number is not the next one of its message                                               |
| `No SOM`       | A later packet belongs to no open message: the message with the same EIDs, TO and Msg Tag has already ended |
| `MIC`          | The message integrity check of an NVMe-MI message is wrong                                                  |
| `IBI MDB`      | The mandatory data byte of the in-band interrupt is not AEh                                                 |

- If the capture stops before the packet ends, the PEC column shows `(no STOP)`. This is not an error.
- The MIC is not checked when a packet of the message is missing, or was damaged and not sent again.
- Every address in the address table is decoded as an MCTP device. If another kind of device uses one of them, its transfers show errors: remove that address from the table.
- When a device has no packet to send and does not accept a read address, the MsgType column shows `NACK`. This is not an error.

## See also

- [MCTP over I3C — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/mctp-over-i3c/index.md)
