this is a chat dump to inform the community about what is going on, bear with us until we create a proper roadmap and docs
_________________

```
@jarbas
im making a "local mind", this is built on top of HolmesV, contains no audio stack at all, 
it simply loads skills and exposed a hivemind connection

my aim is that the bus from mycroft wont exist, only a regular hivemind bus, 
so the skills are also clients and all of them are isolated from each other, the evil_skill can not spy on the location_skill

skills will still be regular mycroft skills, they wont even notice

my question for you guys is, how do i name this? "local mind" is too simple, need a fun name!

this would be a nucleus to build any hive master node on top off

some notes before @chance chimes in:
- this local mind is HTTP only
- this local mind uses no crypto
- this local mind rejects all connections not coming from 0.0.0.0
- runs in non standard port
- default access key is public, anything can connect (if in same host computer)
- the objective is to provide bus isolation, nothing else (each skill is sandboxed)
- external clients do not connect to this mind, the same device can run a new master for external cons if needed

coming next, HiveSkillManager and company:

launch hive skill util -> standalone process, loads a skill, connects to hive (no monkey patching possible, each skill can have its own .venv)

everything in mycroft.client folder will use same mechanism, eg, speech client does not need to receive bus messages from skills

"security as a requirement, not a feature"
```