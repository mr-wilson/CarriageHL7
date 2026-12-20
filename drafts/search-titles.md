# Search-style titles — unpublished

Do not publish until asked.

## Send an HL7 ADT over MLLP

CarriageHL7 opens an HL7 v2 file and sends the current message over MLLP.
Set the address and port, leave Await reply on, and click Send.
A local Listen on 127.0.0.1 is enough for a first check.
The demo uses a synthetic ADT A01, not a real patient.
Windows is on the Microsoft Store. The Linux download is on GitHub. Mac is planned for the Apple App Store.

## Read an HL7 ACK

After Send, CarriageHL7 shows the acknowledgement under the message.
AA means application accept. The control id in MSA-2 should match MSH-10.
Listen can answer with AA, or follow MSH-15 and MSH-16 when Reply is empty.
The demo sends locally and shows the AA that comes back.
Use synthetic messages when you try this.

## Compare two HL7 messages

Diff compares two HL7 messages field by field.
Each side can be the Send message, the Listen message, a file, or a paste.
Rows that match are left out, so the remaining rows are the differences.
This is useful when a transform or a replay does not match the original.
CarriageHL7 keeps Send and Listen where they were while Diff is open.
