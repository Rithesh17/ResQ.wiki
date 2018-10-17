One of the key features of this application is to physically identify the location of the receiver of the signal sent by the rescuers. This must be done with the highest accuracy and precision possible.

## Difficulties
* We are relying solely on the request-response idea between the message sender and the receiver. The receiver has no way of identifying itself corresponding to the physical location it is present in.
* The sender can only receive a response message corresponding to a receiver but cannot pinpoint the source of the response message. This is because both the sender and the receiver communicate through broadcast messages.
* The only clue we can get about the location of the receiver is the RTT (round-trip time) for the message to come back to the sender.

## Round-Trip Time (RTT)
RTT is the duration it takes for a request to go from a starting point to a destination and back again to the starting point. In networking this involves 4 different delays:
### Transmission delay
It is the time taken by the sender to push all the bits into the media. Since the communication data is very small (hardly a few bits), this delay is very small (can be neglected).
### Propagation delay
It is the amount of time it takes for the head of the signal to travel from the sender to the receiver. This is the one which helps us in calculating the distance between the sender and the receiver as this is the ratio between the link length and the propagation speed over the medium.
### Processing delay and Queuing delay
Both of these delays are related to the routers in the computer network. But in our (basic) model we do not have any intermediate routers. Hence these values are irrelevant to our model.
```
RTT = 2 * (Transmission delay + Propagation delay + Processing delay + Queuing delay)
```
but here,
```
RTT = 2 * (Propagation Delay)
```
We can easily get the RTT value by calculating the time delay between the request message and the response message (more details on RTT calculation coming up...)  
  
Hence we can get a relative distance of the receiver with respect to the sender.

## Getting the location
From the RTT calculation, we can determine the distance between the sender and the receiver. But we cannot determine the direction of the receiver. Hence the receiver can lie anywhere on the boundary of the circle whose radius is determined by the RTT.
![Image 01](https://github.com/Rithesh17/ResQ/blob/master/Wiki_Images/Figure_1.jpg)
Figure 1: The blue-bordered grey circle marks the circular zone centred around the sender (blue dark dot). The red dark dot marks the reciever (whose accurate location is to be found). The grey dotted lines mark the zone of detection of the receiver by the sender.