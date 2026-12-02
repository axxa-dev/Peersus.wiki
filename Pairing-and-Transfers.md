# Pairing and transfers

## Pairing

Pairing is how two devices decide to trust each other, and it is always deliberate:

1. Start pairing on one device and accept the invitation on the other (a QR code or an invitation).
2. Both devices show the **same three numbers**, deliberately in a different order on each device.
3. Each person picks, independently, the number the other device shows. If the two choices differ, pairing is refused.

What counts is the number you read, never its position. Sending a file never pairs a device implicitly.

The pairing ceremony and encryption make the connection private; they do not make the other device trustworthy.
Pair only devices you control or whose owner you know.

## Sending

1. Open **Send**, choose the files and the paired device.
2. The receiver sees the offer and accepts or declines it.
3. Watch progress in **Transfers**.

Start with a small, non-sensitive file and check it on the other side before sending anything important.

## Connections

Peersus connects directly when it can. When it cannot, it may use relays, but only the ones you turned on, in the
order you chose. Relay access tokens are kept in the system's secure storage.

Details: [architecture](https://github.com/axxa-dev/Peersus/blob/main/docs/architecture.md) and [devices nearby](https://github.com/axxa-dev/Peersus/blob/main/docs/nearby-send.md) (an opt-in experiment).
