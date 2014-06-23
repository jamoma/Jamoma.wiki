## Schedule

### General plan

* June 23-27

### Daily allocation of time

* 0900 - 1300 Coding
* 1300 - 1500 Lunch + Discussions
* 1500 - Resume Coding
* Evening - Dinner

### Day by day overview of topics to be covered:

#### Monday

#### Tuesday

#### Wednesday

* Skype with Nathan at 1500 on ICMC/SMC paper and possible demo

#### Thursday

#### Friday

#### Saturday


### Minutes for each day

## Topics for discussions

### Video models

* A fundamental discussion on what (if anything) we'd like to see video and OpenGL modules have in common.
    - Do we want previews in the default view? And is this feasible with a mix of matrixes, textures and geometry?
    - Would it eventually be interesting to implement some of the features that the AUVI objects sported?

### Surround models

* What to do until j.in= and j.out= are available

### Controlling models

* A discussion of what cue models we want/need. Can the features of various existing models be merged?
* A discussion of mapping models. Can the features of various existing models be merged?
* UI widget for namespace browsing:
    - Discussing what features it should have
    - Discussing the visual layout of it
    - We should at least start to develop a specification for this.


### Documentation

* At some point during the workshop we need to do an in-depth discussion of how to approach documentation and tutorials. This includes work to be done to the web site in preparation for final 0.6 release.
* Guidelines for the design of help patchers
    - Audio models: Gain at 0 dB and 100% wet by default
    - All help files should provide one or more cues demonstrating the capacities of the model.
    - The cues should ideally be in relative mode, but that would need to be "one level up" if the cue is administered by a cue model residing at the same level as the model(s) to be demonstrated. Would we want to introduce a /../ path for relative addresses?
* Topics to be documented in tutorials
    - Initialisation: There are several parallel ways of initialising parameters in Jamoma (e.g. default attribute to j.parameter, default preset of model, default preset of model embedding another model, cues, and parameters set as attributes in the object box of the model instance (not sure if this one is implemented yet). We need to document the sequence of execution of these. This should also include the issue of mode priorities.

### Maintenance

### Future directions for development
