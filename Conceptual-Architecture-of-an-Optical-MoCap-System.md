# How does MoCap work, what even **is** MoCap?

## Over-Simple explanation
MoCap, Motion Capture, is the technique for sampling a performer's movements and bringing them into the Domain of 3D Graphics, where the Performer may 'Puppeteer' a Computer Generated Character.  This could be like _Golumn_ in LOTR, or the _Na'vi_ in AVATAR, or the performance may be used to give realistic human motion to Game Characters.

In the Gimli Wiki I describe the 'downstream' application of MoCap in some [detail](https://github.com/bit-meddler/Gimli/wiki/How-to-do-MoCap).  However I assume we're interested in the Hardware and the 'upstream' here.

Optical MoCap requires the Performer (or anything, be it a wooden spoon or Betty the Dog) to have retro-reflective markers attached to them.  The design and placement of the markers is dependent on the software, as hardware engineers we're not bothered.  The reason for the markers is to make a very bright spot that contrasts strongly against what may be a cluttered background.  Some systems have used LEDs (Active Optical MoCap), but this tech is beyond the scope of a simple system.

A typical MoCap camera will have a 'strobe ring' attached around it's lens, and this is synchronized to the electronic shutter of the imaging sensor.  The idea being to "Freeze" the motion at the point the video frame is captured.

The video frame is processed to extract the essential information - the X,Y coordinates (in sensor space) of the centre of the bright "Blobs" seen by the Camera.  This has the effect of reducing a 1MP image to just 600 bytes that describe the position of the markers as seen from the camera.

We Need a number of cameras (Lowest number I've used has been 7) with overlapping fields of view.  when 2 or more cameras see a "dot" at the same time, it is possible to calculate the 3D Position of the dot.  It is essential that the cameras all take an image at the same point in time (or As Close as Possible).

# How this translates to a MoCap system
Lets say we have 10 pis configured in the "rpiCam" role, one as the "rpiSync", a PC, and a network switch.

## Configuring the Host PC & Network
It is strongly recommended to install an additional NIC dedicated to the MoCap network.  The MoCap network should ideally be fully separated from any other networks and reserved for it's single purpose.  This is good both for system performance (Sync Messages are not contended), and good for security (though it's improbable).  The Host PC should have a static IP address set, `192.168.42.20` and be netmasked `255.255.255.0` (192.168.42.0/24).  The Target IP is hard-coded in the rpiCam [software](https://github.com/bit-meddler/rpiCap/blob/master/src/camConsts.h#L28).

The Network design should be a "Hub and Spoke" arrangement.  For simple systems where the rpiSync, Host PC, and all cameras can be attached to a single switch (upto 24 cameras for example, with Host and Sync in the Switch's up-link ports), no additional design considerations are needed.  When the camera count is sufficent that more than one switch is used a high performance _Aggregation_ or _Core_ switch should be used, which the Host and Sync are attached to.  Then _Edge_ switches have the cameras attached and up-link to the Core switch.  If you are well funded, it is recommended to use a 10GBs NIC in the Host and a Core switch with 10GBs Uplinks.

## Configuring the rpiSync
The only purpose in the life of the Sync Unit is to act as a PtP 'Grandmaster' Clock.  It will distribute timing data to all cameras in the system.  Through it's C&C system, it will be possible to set the Tiemcode HH:MM:SS value that is timestamped into all data the Cameras emit.  The rpiSync has a fixed IP of `192.168.42.100`.

In a future embodiment, the rpiSync will act as a DHCP server, allowing automatic IP naming of the Cameras.

## Configuring the rpiCams
The rpiCam will have a fixed IP Address of 192.168.42.[101~254].  This will need to be configured manually.  Sorry.  You could place a DHCP Server (Router) on the MoCap network and then make static IP Assignments to the Cameras.  I might make this easier in the future.