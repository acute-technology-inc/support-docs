# MCTP over SMBus/I2C (Management Component Transport Protocol over SMBus/I2C)

MCTP (Management Component Transport Protocol) over SMBus/I²C is a DMTF management transport binding that lets management controllers (such as BMC, EC, NIC) communicate over SMBus or I²C for monitoring, remote management, power, and thermal control. It is commonly used in servers, embedded systems, and hardware monitoring.

SMBus and I²C share the same electrical bus and the same MCTP binding, so a single decode covers both. Select this decode whether the bus is described as SMBus or as I²C.

MCTP is transport-independent and can run over PCIe, I²C, SMBus, I3C, UART, Ethernet, and similar interfaces. For channel-prefix differences, see [Settings](https://acute-technology-inc.github.io/support-docs/protocols/settings/index.md).

## Decode Settings

MCTP over SMBus/I2C Decode Settings

- **Channel:** Assign SCL / SDA to logic analyzer channels.
- **Destination Address Configuration:** Set device addresses and corresponding protocols (opens the address table; Default restores the specification default address ladder).
- **Advanced Decode Setting:** Show detailed meaning of raw data. Field enabled (Enable) per protocol when checked. Default: Control / PLDM / NCSI / Ethernet / SPDM **cleared**.
  - Control / PLDM / NCSI / Ethernet / NVME / SPDM / Vendor PCI / Vendor IANA
- **SPDM Startup Setting:** SPDM startup parameters. Default: Signature (S) **256**, HashCnt (H) **2**, Ext-AsymCnt (A) **1**, Ext-HashCnt (E) **1**.

## Result

MCTP over SMBus/I2C decode result

**Error column:** Lists what is wrong with the packet, separated by commas. The same errors are red in the waveform area.

| Text        | Meaning                                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| `NACK`      | The address or a byte was not accepted                                                                      |
| `PEC`       | The packet error code differs from the calculated one                                                       |
| `No PEC`    | The packet ends before its PEC                                                                              |
| `ByteCount` | The Byte Count field differs from the number of bytes sent                                                  |
| `CMD code`  | The command code is not 0Fh                                                                                 |
| `SlaveAddr` | Bit 0 of the source address byte is not 1                                                                   |
| `HeaderVer` | The header version is not 1                                                                                 |
| `PktSeq`    | The packet sequence number is not the next one of its message                                               |
| `No SOM`    | A later packet belongs to no open message: the message with the same EIDs, TO and Msg Tag has already ended |
| `MIC`       | The message integrity check of an NVMe-MI message is wrong                                                  |

- If the capture stops before the packet ends, the PEC column shows `(no STOP)`. This is not an error.
- The MIC is not checked when a packet of the message is missing, or was damaged and not sent again.
- Every address in the address table is decoded as an MCTP device. If another kind of device uses one of them, its transfers show errors: remove that address from the table.

## See also

- [MCTP over SMBus / I2C — Protocol Analyzer settings](https://acute-technology-inc.github.io/support-docs/protocol-analyzer/mctp-over-smbus/index.md)
