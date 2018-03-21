# Summary

NeoWs is a Twitter bot that tweets every day about how many near-Earth objects are in close proximity to Earth and whether there are any potentially hazardous objects that are headed our way.

# Overview

### What are NEOs?
NEOs are near-Earth objects. A NEO is any small Solar System body whose orbit can bring it into proximity with Earth.

### What are PHOs?
PHOs are potentially harmful objects. If a NEO's orbit crosses that of the Earth's and the object is larger than 140 meters across, it is considered a PHO.

### How does the bot get its data?
It sends a request once a day to the [NASA API](https://api.nasa.gov/)'s feed on NEOs. It retrieves a list of Asteroids based on their closest approach date to Earth.

# Example

![tweet](https://github.com/00dri/NeoWs-Twitter-bot/blob/master/neows.png)
