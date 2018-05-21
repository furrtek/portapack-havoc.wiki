Have you ever dreamed of decoding data transmissions from planes directly in your hand without using Flightradar24 ? No ? Me neither. But it's fun and there's a lot less latency !

The ADS-B receiver listens on the standard 1090MHz frequency for valid Mode S frames and lists heard aircrafts in a decaying list view. Recently heard aircrafts are moved up so that those which go out of range are automatically pushed down.

Retrieved infos are the ICAO identifier (hex number), callsign, position, airline name, and the timestamp of the last received frame for the particular ICAO address.

Everything is logged in the `adsb.txt` file.

# Troubleshooting

You should easily receive ADS-B frames outdoors with a simple telescopic antenna and the default LNA:40 VGA:40 AMP:0 settings. I've already had valid position data from airplanes more than 30km away in clear weather.

If no entries show up, make sure that an aircraft having an ADS-B transponder is near (most do). If you can see a commercial airliner above you but don't see anything in the receiver, you might want to check your HackRF's RF stage.

If enabling the RF amp (AMP:1) reduces the amount of frames received, your HackRF's LNA is probably fried.