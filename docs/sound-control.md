# Silence & Scanning

A Sound Dampener silences every sound within 8 blocks (mobs, machines, footsteps) without losing power. You can also hide every sound of this mod in the client config (muteSounds). The Resonance Scanner shows collectors, sound heard per second and stored power around you.

## Sound Dampener

<img class="hero" src="img/sonic_engineering__sound_dampener.png" width="64" height="64" align="left" alt="">Silences every sound around it without losing power.

**Range:** 8 blocks




**Recipe**

<table class="craft"><tr><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td></td><td></td></tr><tr><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td><img src="img/sonic_engineering__machine_casing.png" width="32" height="32" title="Machine Casing" alt=""></td><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td class="arrow">→</td><td class="res"><img src="img/sonic_engineering__sound_dampener.png" width="48" height="48" alt=""></td></tr><tr><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td><img src="img/minecraft__white_wool.png" width="32" height="32" title="Any Wool" alt=""></td><td></td><td></td></tr></table>
<p class="legend"><span class="chip" title="Any Wool"><img src="img/minecraft__white_wool.png" width="20" height="20" alt="">Any Wool</span> <span class="chip" title="Machine Casing"><img src="img/sonic_engineering__machine_casing.png" width="20" height="20" alt="">Machine Casing</span></p>



## Client config

In `config/sonic_engineering-client.toml` (or Mods → Sonic Engineering → Config):

| Option | Default | What it does |
|---|---|---|
| `muteSounds` | false | Hide every sound made by Sonic Engineering. Sources keep making Resonance. |
| `muteEmittersOnly` | false | Hide only the sound sources (chimes, drums, gongs, sirens, crystals). |
