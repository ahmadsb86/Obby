

Edgar Sahab

Haverford Student on MEG Phantom Project

Hi Dr. Edgar,

I'm a first-year undergrad physics student at Haverford interested in OPM-MEG. I came across a paper of yours that reviewed the state of MEG. 

I've just started working on a many-source moving phantom skull for testing MEG systems, and I wanted to run my ideas by someone who is far more experienced.  I want to know if there is even a real need for what I want to build, and also just general advice.

Would it be possible to meet for 10 minutes sometime in the next few weeks? I can come over to CHOP/uPenn any time after 1:00pm on weekdays (and any time on weekends), or meet virtually if that's easier for you. 

To keep the email short, I've attached more details about the project and myself if you wish to read through them. Thanks a lot!

Ahmad Safi

---







Essentially I have two phantoms in mind summarized below:
# Clinical Phantom (used by someone who already owns an MEG system):

Can't seem to verify online if this already ships with existing MEG systems, but seems useful if not. If it already does,
maybe it could use some additional features?
Let's say I rent an OPM-MEG system for my clinical study in my own lab's shielded room. There will be some noise that is
specific to my environment that needs to be calibrated against. Further, it seems plausible that artifacts from head
movements within my specific shielding setup produce a predictable kind of noise.
A realistic phantom that can support things like head movement (and potentially other features, like heartbeat) could be
placed in my own setup to inform a de-noising algorithm. The phantom would help produce two kinds of data: the ground
truth signal (the fields produced by the phantom) and the signal captured by the OPM-MEG in my specific environment. A
de-noising algorithm can be calibrated against this.
I plan to design the phantom so that any motor electronics are physically distant from the actual phantom (using e.g. a sort
of driven ball and socket joint for head movements).



## 2. Developmental Phantom (used by an MEG manufacturing company):

Recent breakthroughs, especially in math and CS, have made it clear that verifiable, re-iteratable problems that exist mostly
digitally can see incredible progress with the use of AI agents.
If a company developing an MEG system uses a realistic phantom, they can collect good data of what signal was emitted
and what was captured. This can create a sort of feedback loop for AI agents working on post-processing algorithms. For
example, an agent could work on an algorithm that takes gyroscopic data of head movements and tries to reverse-engineer
the noise that would be created from certain head movements. This agent could easily test their active motion artifact
cancelling algorithm by comparing its output against the actual fields produced by the phantom.


# Clinical EEG

1. Testing noise features specific to environment, e.g. how much is powerline hum affecting my signal
2. Testing how much head movements noise sources in my environement disrupt the specific kind of signal I'm going after
3. Weighing which EEG machine to use for the specific kind of signal I'm going after if I have multiple 


Motorized EEG phantom


