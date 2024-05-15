The Scorchful Config file is a bit of a beast, but this guide will help walk you through what each of the options do. Items marked with :star: are the "important" options that are fairly straightforward and are the ones you most likely will be wanting to adjust.

# Update Config 

The update config is used to enable or disable automatic config updates when significant changes are made to the default config values. 

* Current config version `currentConfigVersion`: This just saves the current version of the config, you should not touch this.
* :star: Enable config auto updates: Whether to allow the config to reset itself whenever the config is out of date. For most modpacks, I'd recommend turning this off.

# Client Config

Config options that relate to various client-sided effects. Note that while this section appears on dedicated servers, changing it there has no effect on players.

* Do burning heart overlay `doBurningHeartOverlay`: Enable/disable the burning heart overlay temperature indicator
* Do Sun Hat shading: `doSunHatShading`: Enable/disable the shading effect of wearing a Sun Hat
* :star: Enable heat stroke post processing `enableHeatStrokePostProcessing`: Enable/disable the blur and wobble effects of Heat Stroke. May improve performance on low end PCs
* Sun Hat shade opacity `sunHatShadeOpacity`: Controls how dark the sun hat shading is
* :star: Enable sandstorm particles `enableSandstormParticles`: Enable/disable dust particles during [Sandstorms](./Sandstorms)
* :star: Enable sandstorm fog `enableSandstormFog`: Enable/disable the dense fog effect during Sandstorms
* :star: Enable sandstorm sounds `enableSandstormSounds`: Enable/disable the wind sounds during Sandstorms
* Sandstorm particle render distance `sandStormParticleRenderDistance`: How far from the camera to render sandstorm dust particles
* Sandstorm particle rarity `sandStormParticleRarity`: How many sandstorm dust particles should appear, higher value = fewer particles
* Sandstorm particle Z axis velocity `sandStormParticleVelocity`: How fast the sandstorm dust particles move
* Sandstorm fog start distance `sandStormFogStart`: How far away to start rendering sandstorm fog
* Sandstorm fog end distance `sandStormFogEnd`: How far away to stop rendering sandstorm fog
