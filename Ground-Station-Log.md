## Background
The Durand Building has two Yagi antennas on its roof (2m and 70cm) with a corresponding ground station on the 2nd floor which has not been in active use for many years. The Communications team began working on the ground station at the beginning of the quarter, with the goal of bringing it back up to full functionality and streamlining/modernizing the equipment for our SDR purposes. When complete, this will be the primary ground station for our satellite once in orbit.

## Winter Quarter Progress
* Organized and inventoried the Durand ham shack, not including the radio rack (see [this spreadsheet](https://docs.google.com/spreadsheets/d/13B2Sdloqy3u65zRZB4HmahGgY0oc7qf7b9CbYeqi2gw/edit?usp=sharing) for the initial inventory list)
* Tested the LNA and determined that it was damaged; replaced with spare LNA (same part #) and now appears to work
* The manual box to control the rotators broke, but we figured out how to control the rotators through computer software instead (tested with HDR Satellite Tracker, and theoretically also works with GPredict)
* Discovered that the reason for the antenna rotators getting stuck is that the back of the 2m Yagi hits the guard rail barrier at higher elevations - the last 2m Yagi element was significantly bent from hitting it
* Successfully "contacted" a satellite: auto-tracked XW-2F across the whole sky (without guard rail incident) with the Kenwood radio in "Satellite mode"; we did not speak to another person, but could hear our own voice coming back on the downlink
* Attempted to bend the obstructing element of the 2m Yagi farther out of the way to avoid the barrier on other passes, but the old metal snapped off; while not ideal, this does fix the issue of hitting the guard rail
* Ordered a new desktop computer for the Durand ham shack to install SDR and decoding software for our satellite


## To Do Next
* Order duplicate LNAs (same as the current model) as backups to have on hand
  * These LNAs are very easy to break by overpowering them (i.e. accidentally transmitting through them instead of just receiving) and it was very convenient to have a back up on hand for each replacement this time around
* Add a safety mechanism to protect the LNA from transmissions
    * The current relay is designed to remove the LNA from the electrical path while transmitting, but any humidity or other condition could cause enough of a delay in switching it out that allow strong transmissions to pass through the LNA and break it. The LNA power box has an extra port on the back, which can be connected to the radio. When the push-to-talk button is engaged (or analogous trigger for SDR), this cable will alert the LNA with extra time to 
* Add a bandpass filter between the LNA and radio, so that the sensitive front end radio equipment doesn't get damaged by any strong out-of-band signals
* Replace the 70cm Yagi with the newly ordered version; determine if the polarization box on the old Yagi is functional, and if we even need multiple different polarization options
* Replace the broken 2m Yagi element (since this is the primary directing element, it won't work without it)
    * While this is not critical for the mission since our satellite only using 70cm (and S-band), 2m is one of the primary two bands for amateur satellites and would be very convenient to have available for troubleshooting the ground station equipment
    * For new element material: either order online, visit Alan Steel in Redwood City, or borrow spare 3/16" aluminum rod from the Stanford Amateur Radio Club (contact Sarah or Sawson)
    * Replacement should not be difficult with the right tools (look up how to use slider hammers)
* If 2m Yagi is restored, then find a new method to avoid hitting the guard rail
    * Current plan is to mount the pivot point of the 2m Yagi further back along the boom, so that the end does not extend as far back. The concern here is that the elevation motors are not very strong and designed to lift the antenna when it is mounted at its balance point; the motors may not be strong enough to lift it otherwise if it is too forward-heavy. If this is a problem, try shifting the 70cm Yagi backwards in the opposite direction to re-balance the weight.