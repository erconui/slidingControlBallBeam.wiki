Welcome to the slidingControlBallBeam wiki!
# Sliding Mode Control
To get this system up and working I based it off of a PID Ball Beam simulation and replaced the PID control with sliding mode control.

I used this article as a reference https://link.springer.com/article/10.1007%2Fs11071-009-9534-8 and while it worked quite well I wanted to see how the system behaved without the parameters being tuned and while not fantastic was fairly effective. Using the parameters suggested by the paper the control system behaved well with almost invisible bouncing.

## Why is the control strategy good for this system
In simulation the control strategy is good since there is no damage to the motors of a real system. Or it would be good for a system where the motors will only be used for a short period of time.

## Strengths and Weaknesses of Sliding Mode Control
Because the control strategy is nonlinear stability of the system can be guaranteed which is not true of a linear strategy such as PID control. Also sliding mode control is fairly straightforward to implement compared to some of the other nonlinear control strategies so as long as motor damage isn't a concern it's a very quick way to make things functional.

## Comparison with Linear Control
Because of the bouncing inherent in sliding mode control it is very likely to destroy the motors of any system that makes use of it. The only scenario I would suggest making use of this control system is when the dynamics of the system itself cause a slow response, like a boat in the water, or any other system that would keep the motors from being able to jerk as quickly as sliding mode control is prone to.
