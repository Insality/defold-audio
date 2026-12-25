![](media/logo.png)

[![GitHub release (latest by date)](https://img.shields.io/github/v/tag/insality/defold-audio?style=for-the-badge&label=Release)](https://github.com/Insality/defold-audio/tags)
[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/insality/defold-audio/ci_workflow.yml?branch=main&style=for-the-badge)](https://github.com/Insality/defold-audio/actions)
[![codecov](https://img.shields.io/codecov/c/github/Insality/defold-audio?style=for-the-badge)](https://codecov.io/gh/Insality/defold-audio)

[![Github-sponsors](https://img.shields.io/badge/sponsor-30363D?style=for-the-badge&logo=GitHub-Sponsors&logoColor=#EA4AAA)](https://github.com/sponsors/insality) [![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/insality) [![BuyMeACoffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/insality)


# Audio

**Audio** - module is a lightweight sound manager for Defold. Register all your sounds once in a single config and play them by string id from anywhere in the game.

Instead of keeping the sound urls all over the project, you describe the sound once: where it is, how often it can be played, how many instances it can have and how much its pitch should be randomized. After that a single `audio.play("coin")` call is all you need.

Check the [**HTML5 version**](https://insality.github.io/defold-audio/) of the example app.


## Features

- **Sounds Config** - Register all game sounds in one place and play them by id.
- **Sound Variations** - Pick a random url from the list and randomize the pitch to avoid the repetitive sounds.
- **Playback Control** - Play cooldown and max instances limit protects the game from the sound spam.
- **Group Gain** - Manage the gain of the sound groups with a state, ready to be saved between the game sessions.
- **Fade** - Fade the sound gain in and out over time, stop the sound after the fade out. Useful for the music and ambient sounds.
- **Looped Sounds** - Play and stop the looped sound with the fade by the game state, like the engine hum or the hover buzz.
- **Play Delay** - Schedule a sound to play after a delay and cancel it later by handle.

## Setup

### [Dependency](https://www.defold.com/manuals/libraries/)

Open your `game.project` file and add the following line to the dependencies field under the project section:

**[Defold Audio](https://github.com/Insality/defold-audio/archive/refs/tags/6.zip)**

```
https://github.com/Insality/defold-audio/archive/refs/tags/6.zip
```

After that, select `Project ▸ Fetch Libraries` to update [library dependencies]((https://defold.com/manuals/libraries/#setting-up-library-dependencies)). This happens automatically whenever you open a project so you will only need to do this if the dependencies change without re-opening the project.

Add `audio.script` to a game object in the collection that should own the playback. It can be the loader, a bootstrap collection, or the same game object as the sound components. This script starts the sounds, fades and delayed plays, so keep it loaded while you need audio.

You can skip `audio.script` and call `audio.init`, `audio.update`, `audio.final` and `audio.on_message` from your own persistent script instead.

### Library Size

> **Note:** The library size is calculated as the size of the compiled Lua files in a release build

| Platform         | Library Size |
| ---------------- | ------------ |
| HTML5            | **4.29 KB**  |
| Desktop / Mobile | **7.43 KB** |


## Basic Usage

Place the sound components in a persistent collection and add `audio.script` to a game object there. Register the sounds from your scripts. Prefer full URLs with the socket name, so playback works from any script:

```lua
local audio = require("audio.audio")

audio.add_sounds({
	click = {
		url = "main:/sounds#click",
	},
	coin = {
		url = { "main:/sounds#coin_1", "main:/sounds#coin_2", "main:/sounds#coin_3" },
		random_pitch = 0.1,
		max_instances = 3,
	},
	music = {
		url = "main:/sounds#music",
		play_cooldown = 0,
	},
	buzz = {
		url = "main:/sounds#buzz",
		fade_in = 0.2,
		fade_out = 0.2,
	},
})

-- Play the sound by id
audio.play("click")

-- Play a random sound from the "coin" urls list with a random pitch
audio.play("coin")

-- Play the sound with the custom gain
audio.play("click", 0.5)

-- Schedule the sound to play in 0.5 seconds. Cancel with the returned handle
local handle = audio.play_delay("coin", 0.5)
audio.cancel_play_delay(handle)

-- Fade in the music in 1 second
audio.play("music", 0)
audio.fade("music", 1, 1)

-- Fade out the music in 1 second and stop it
audio.stop("music", 1)

-- Play the looped sound while the state is active. It's faded in and out with the config fade times
audio.set_playing("buzz", is_holding)

-- Manage the sound groups gain. The value is stored in the state
audio.set_gain("music", 0.5)
audio.set_gain("sfx", 0.8)
```

### Sound Config

Each sound is registered with the `audio.sound` config:

| Field           | Type                  | Description                                                                                       |
| --------------- | --------------------- | ------------------------------------------------------------------------------------------------- |
| `url`           | `string \| string[]`  | The sound component url or the list of urls. The relative urls are resolved in the collection where the sound is registered. A random url is picked on each `audio.play` call |
| `random_pitch`  | `number \| nil`       | Randomize the sound speed in range `[1 - random_pitch .. 1 + random_pitch]`                          |
| `play_cooldown` | `number \| nil`       | The minimum time in seconds between the sound plays. Default is `4/60`. Set `0` to disable           |
| `max_instances` | `number \| nil`       | The maximum number of the simultaneously playing instances. The sound is restarted on the overflow  |
| `fade_in`       | `number \| nil`       | The fade in time in seconds. Used by `audio.play` and `audio.set_playing` when the sound is not playing yet |
| `fade_out`      | `number \| nil`       | The fade out time in seconds. Used by `audio.stop` and `audio.set_playing`. The sound is stopped after the fade |

### Sound Groups

The sound group is set in the sound component itself (the `group` field of the `.sound` file). The module manages the group gains and keeps them in the state, so they can be saved between the game sessions:

```lua
-- Restore the previously saved gains
audio.set_state(loaded_state)
audio.add_sounds(sounds)

audio.set_gain("music", 0.5)
audio.get_gain("music") --> 0.5

-- Persist the state with your save system, for example with Defold Saver
saver.bind_save_state("audio", audio.get_state())
```

> **Note:** The gain is the same as in Defold, in range `[0 .. 1]`. It's multiplied with the gain of the sound component, set in the editor. How the gain is heard depends on the **Use Linear Gain** option in the [Sound project settings](https://defold.com/manuals/project-settings/#sound).

> **Note:** Place `audio.script` on a game object in the collection that should own the playback. It processes the fades, delayed plays and starts the sounds, so keep it loaded while you need audio.

> **Note:** The sounds are started in `audio.script`. The `sound.play` completion callback is delivered to the script which calls it, so the sounds played directly from the game objects and gui which are deleted before the sound ends make the engine spam the `Instance '/collection0/root' could not be found when dispatching message 'sound_done'` errors. The module posts the play to `audio.script` instead.

> **Note:** The sound urls are resolved once, in the collection of the script which called `audio.add_sounds`. So the relative urls like `/sounds#click` work the same from any place they are played from. The full urls with the socket (`main:/sounds#click`) are not affected by the place of the `audio.add_sounds` call at all.

> **Note:** If the sounds are placed inside a collection loaded by the collection proxy, register them with `audio.add_sounds` from a script inside that collection, so their relative urls are resolved in the correct socket:
> ```lua
> function init(self)
> 	audio.add_sounds(require("game.level_sounds"))
> end
>
> function final(self)
> 	audio.remove_sounds(require("game.level_sounds"))
> end
> ```


## API Reference

### Quick API Reference

```lua
local audio = require("audio.audio")

-- Setup
audio.add_sounds(sounds)
audio.remove_sounds(sounds)
audio.set_logger([logger_instance])

-- Save and load state
audio.get_state()
audio.set_state(new_state)
audio.reset_state()

-- Playback
audio.play(id, [gain], [start_time])
audio.play_index(id, index, [gain])
audio.play_delay(id, delay, [gain])
audio.cancel_play_delay([handle])
audio.stop(id, [fade_out])
audio.set_playing(id, is_playing, [fade_time])
audio.set_pan(id, pan)
audio.is_playing(id)
audio.fade(id, target_gain, [time])

-- Sound Groups
audio.set_gain(group, [gain])
audio.get_gain(group)
```

### API Reference

Read the [API Reference](api/audio_api.md) file to see the full API documentation for the module.

## Use Cases

Read the [Use Cases](USE_CASES.md) file to see several examples of how to use the this module in your Defold game development projects.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Issues and Suggestions

For any issues, questions, or suggestions, please [create an issue](https://github.com/Insality/defold-audio/issues).

## 👏 Contributors

<a href="https://github.com/Insality/defold-audio/graphs/contributors">
  <img src="https://contributors-img.web.app/image?repo=insality/defold-audio"/>
</a>


## Changelog
<details>

### **V1**
- Initial Release

### **V2**
- The sound urls are now resolved at the registration time, in the collection of the script which called `audio.init`. So the relative urls like `/sounds#click` are played from the same component, no matter which script calls `audio.play`
	- Previously the relative urls were resolved on each call: `audio.play` / `audio.stop` used the caller collection, while `audio.play_delay` and `audio.fade` used the collection of the `audio.init` call
	- The full urls with the socket (`main:/sounds#click`) are not affected
- Add `audio.add_sounds` function to register the additional sounds after the init
	- Use it to register the sounds which are placed inside a collection loaded by the collection proxy, so their relative urls are resolved in the correct socket

### **V3**
- Add `audio.script`. Place it on a game object in the collection that should own the playback. It calls `audio.init` / `audio.update` / `audio.final` and starts the sounds, so `sound_done` is never delivered to the deleted game objects and gui
- Register sounds with `audio.add_sounds` from your scripts. The `audio.init` no longer takes the sounds config
- Sound plays and fading are processed in the `audio.script`
- The group gains from `audio.set_state` are applied to the engine immediately
- Migration from V2:
	- Add `audio.script` to a persistent game object
	- Replace `audio.init(sounds)` with `audio.add_sounds(sounds)`
	- `audio.set_state` can be called at any time, the group gains are applied immediately

### **V4**
- Add `audio.remove_sounds` function to unregister the sounds, previously added with `audio.add_sounds`
	- Use it to register the sounds of a window or a level on its init and remove them on its final
- Fix the sound component gain, set in the editor, was ignored on the sound play
- **Breaking:** The gain is not converted anymore, it's the same as in Defold. Previously the passed gain was squared: `audio.play("coin", 0.5)` played with the `0.25` gain, now with `0.5`. It's applied to `audio.play`, `audio.fade` and `audio.set_gain`, including the group gains in the saved state
	- To keep the previous loudness, square the gain values: `0.5` -> `0.25`

### **V5**
- Add `fade_in` and `fade_out` to the sound config. The `audio.play` fades in the sound and the `audio.stop` fades it out and stops after the fade
- Add the `fade_out` param to `audio.stop`. The sound is stopped after the fade out, no more `timer.delay` to stop the music
	- The `audio.play`, `audio.fade` or `audio.set_playing` during the fade out cancels the stop
- Add `audio.set_playing` function to play and stop the looped sound with the fade by the game state
	- Safe to call every frame. The state change in the middle of the fade turns the fade around without the sound restart
	- The `audio.set_playing(id, false)` for the unregistered sound does nothing and doesn't log the warning, so it can be called before the sounds are added
- Add `audio.set_pan` function to set the sound pan in range `[-1 .. 1]`. The pan is kept for the next plays of the sound
- The sound gain is restored after the fade out stop, so the next `audio.play` without the gain is not silent
- The `audio.remove_sounds` stops the sounds in the fade out instantly
- Fix the gain jump for one frame, when the sound was started in the middle of the fade

### **V6**
- Add the `start_time` param to `audio.play`. The sound starts from this offset in seconds, like the music from the different parts of the track

</details>

## ❤️ Support project ❤️

Your donation helps me stay engaged in creating valuable projects for **Defold**. If you appreciate what I'm doing, please consider supporting me!

[![Github-sponsors](https://img.shields.io/badge/sponsor-30363D?style=for-the-badge&logo=GitHub-Sponsors&logoColor=#EA4AAA)](https://github.com/sponsors/insality) [![Ko-Fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/insality) [![BuyMeACoffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/insality)
