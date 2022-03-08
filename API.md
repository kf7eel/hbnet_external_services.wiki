The payload of the MQTT messages is JSON. This page describes the various aspects of the implementation of MQTT into HBNet, in the hopes that it is useful for those who want to write an external application/gateway.

As of now, all messages are sent with a QOS of 0.

### Topic Structure

All networks and applications publish to the topic `ANOUNCE` to announce their presence.

Network gateways are subscribed to `MSG/[GATEWAY CALLSIGN]/[DMR ID]` for incoming messages destined for a radio user.
For example, a message to 1234567 on network ABCDE would be published to `MSG/ABCDE/1234567`.

External applications should be subscribed to `APP/[APP NAME]`. For example, application TEST should be subscribed to 1APP/TEST` to receive messages from radio users.

#### Summmary:

Service announcements: `ANNOUNCE`

Application messages: `APP/[APP NAME]`

Message to user: `MSG/[GATEWAY CALLSIGN]/[DMR ID]`