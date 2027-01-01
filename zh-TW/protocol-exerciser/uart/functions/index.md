# Functions

After you enable the bus, the buttons below become available.

## Connect

Establish a connection with an external UART device.

## Reload

Reload the connection status and display.

## Decode & Timing

Set the UART decode parameters for the Logic Analyzer.

## Send packet

To open the wizard, see [Wizard](https://acute-technology-inc.github.io/support-docs/zh-TW/protocol-exerciser/#wizard).

### Quick Send

1. Choose which bus to send the packet from.
1. Choose the input data format for readability. The supported formats are:
   1. Hexadecimal
   1. Decimal
   1. Binary
   1. Binary (space separated): use a space to separate each binary value.
   1. ASCII In Binary format, values are grouped by the bit size, and any remaining bits are padded with zeros. For example, if the bit size is 4 and the data is 10101, the data sent is 0001 0101.
1. Enter the data to send, in the selected input format.
1. Send the packet.

### Packet Constructor

Switch to the Bus tab and click the `Add` button at the bottom right to create a packet. After editing the packets, click `Execute` to send them.

#### Edit Packet

1. Adjust the packet order.

1. Open the detail editing dialog.

   1. Add a UART packet.

   1. Edit the packet in detail.

      1. Data Format: as described in [Quick Send](#quick-send).
      1. Data: the data to send. The same notes as in [Quick Send](#quick-send) apply.
      1. Parity Error: you can deliberately send a parity error.

   1. Delete the packet.

   1. Adjust the order of packets.

   1. Change the display format. Two formats are supported:

      1. Packet Mode: displays the data along with the START and STOP bits.
      1. Data Mode: displays only the data.
