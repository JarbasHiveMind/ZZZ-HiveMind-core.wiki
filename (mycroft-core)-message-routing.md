# Mycroft-core Message Routing

see the original PR https://github.com/MycroftAI/mycroft-core/pull/2461

this page is WIP and copy pasted from there

This info applies to mycroft-core, hivemind depends on it and originated the PR, but this functionality is not part of the hivemind itself

_______________________________________

# Targeting Theory


The speech handling now checks the message context if it's the intended target for the message and will only speak in the following conditions:

- Explicitly targeted i.e. the `destination` is `"audio"`
- `destination` is set to `None`
- `destination` is missing completely

The idea is that for example when the android app is used to access Mycroft the device at home shouldn't start to speak.

The context `destination` parameter in the original message can be set to list with any number of intended targets:

```python
bus.emit(Message('recognizer_loop:utterance', data, 
				 context={'destination': ['audio', 'kde'],
						  'source': "remote_service"))
```

A missing `destination` or if the `destination` is set to `None` is interpreted as a multicast and should trigger all output capable processes (be it the mycroft-audio process, a web-interface, the KDE plasmoid or maybe the android app)

## Messages

- `message.forward` method, keeps previous context.
	- message continues going to same `destination`
- `message.reply` method swaps `"source"` with `"destination"`
	- message goes back to `source`

### Inside mycroft-core

- stt / cli will use `"audio"` or `"debug_cli"` as `source`
- intent service will `.reply` to utterance message
- all skill/intent service messages are .forward (from previous intent service `.reply`)
- cli is for debug, will print all utterances
- audio will check if `"audio"` or `"debug_cli"` is the `destination`

