# Community External Services

Here are the Community External Applications. These are accessible on the HBNet MQTT server (mqtt.hbnet.xyz). Your data gateway should be configured to use these services by default. Check your data gateway's **External Services** page to see what you can access from your network.

## WX - Weather Service

Get current conditions for a city. SMS should look like ` #WX [CITY]`.

Example: `#WX chicago`

Only supports city names at this time.

## EMAIL - E-Mail gateway

| Command | Action |
|---|---|
| REGISTER | Register DMR ID with gateway. |
| ADD | Add shortcut to email address.
| GET | Retrieve emails.|