

Edgar Sahab

Advice on OPM-MEG Phantom project:

Hi Dr. Edgar,

I'm a first-year undergrad physics student at Haverford interested in OPM-MEG. I came across a paper of yours that was comparing wearable OPM with cryogenic MEG. 

I've just started working on a many-source kinetic phantom skull for testing OPM-MEG systems, and I wanted to run my ideas by someone who is far more experienced.  I want to know if there is even a real need for what I want to build, and also just general advice.

Would it be possible to meet for 10 minutes sometime in the next few weeks? I can come over to CHOP/uPenn any time after 1:00pm on weekdays (and any time on weekends), or meet virtually if that's easier for you. 

To keep the email short, I've attached more details about the project and myself if you wish to read through them. Thanks a lot!

Ahmad Safi

---

Essentially I have two phantoms in mind:

1. Clinical Phantom (used by someone who already owns an OPM-MEG system): 

Can't seem to verify online if this already ships with existing OPM-MEG systems, but seems useful if not. If it already does, maybe it could use some features?

Let's say I rent an OPM-MEG system for my clinical study in my own lab's shielded room. There exist some systemic noise sources that are specific to my set-up. For example, background noise might have a specific characteristic spectral shape in my set-up, or maybe the specific magnetic shielding reflects magnetic fields in a specific, predictable way. It is possible that the effects of head movements within my shielding setup also produce predictable noise.  

A realistic phantom that can support things like head movement could be used in my own setup to inform a de-noising algorithm. The phantom would help produce data that contains both the ground truth signal (the fields produced by the phantom) and the signal captured by the OPM-MEG in my specific environment. That de-noising algorithm could then be used in post-processing data from trials on patients.

*Note on handling noise due to motor circuitry for controlling head movements*: I plan to use a sort of driven ball and socket joint to physically distance any motor electronics away from the actual phantom. 


2. Developmental Phantom (used by an MEG manufacturing company):

Recent breakthroughs, especially in math and CS, have made it clear that verifiable, re-iteratable problems that exist mostly digitally can see incredible progress with the use of AI agents. If a company developing an OPM-MEG system uses a realistic phantom, they can collect good data of what signal was emitted and what was captured. This can create a sort of feedback loop for AI agents working on post-processing algorithms. For example, an agent could work on an algorithm that takes gyroscopic data of head movements and tries to reverse-engineer the noise that would be created from certain head movements. This agent could easily test their active motion artifact cancelling algorithm by comparing its output against the actual fields produced by the phantom.



