In order to have scsynth connect to the jack system outputs when it starts, you have to add this environment variable:

```
SC_JACK_DEFAULT_OUTPUTS=system:playback_1,system:playback_2
```