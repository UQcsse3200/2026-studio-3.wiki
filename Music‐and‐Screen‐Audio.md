# Music and Screen Audio

Background music for every screen, the victory and defeat sounds, menu button clicks, the
volume settings and the pause menu music. All of it lives in `AudioService`, next to the sound
effects.

For loading audio, `playSound`, and how `MusicId` and `SoundId` map to files, see
[AudioService (Sound and Music)](../wiki/AudioService-(Sound-and-Music)).

Related: [Pause Menu](../wiki/Pause-Menu), [Setting Menu](../wiki/Setting-Menu),
[Service Locator](../wiki/Service-Locator), [Map to Encounter Lifecycle](../wiki/Map-to-Encounter-Lifecycle)

## Overview

```
GdxGame.setScreen(screen)
    -> the old screen is disposed
    -> AudioService.onScreenChanged(screen, runState)
         pick the playlist for that screen, crossfade to a random track from it
    -> the new screen is built
    -> AudioService.onScreenShown(screen)
         add the button clicks if it's a menu screen
```

Every screen change goes through `GdxGame.setScreen`, which makes two calls into
`AudioService`. `onScreenChanged` runs before the new screen is built and handles the music.
`onScreenShown` runs once the new screen exists, because the button clicks go on its stage.
Those two calls are the only hooks into the screens. None of them have music code of their
own, so giving a new screen music only takes a line in `onScreenChanged`.

Story text goes through `GdxGame.showNarration`, which runs `onScreenChanged` for the screen
that comes after the story. So the story already plays that screen's music: map music for the
opening story, boss music before the final boss, and menu music for the victory and defeat
stories.

The pause menu is the exception, because opening it doesn't change the screen. It has its own
hook in `PauseMenuFactory`, covered under [Pause menu music](#pause-menu-music).

## What plays where

| Screen | What you hear |
| --- | --- |
| Main menu | Menu playlist, 3 tracks |
| Map | Map playlist, 3 tracks |
| Elite portal and temple screens, after an elite win | Map playlist, and the same song carries on into the map |
| Battle | Battle playlist, 3 tracks |
| Tutorial battle | Battle playlist |
| Battle in an elite room | Elite track |
| Battle against the final boss | Boss track |
| Encounter that is a shop | Shop track |
| Encounter that is an event | The map music keeps going |
| Library, Card Library, Item Library, Bestiary | Library playlist, 3 tracks, shared by all four |
| Victory | Music fades out, victory fanfare |
| Defeat | Music fades out, defeat sound |
| Story text | The music of the screen that comes after it |
| Pause menu, on any screen that has one | The song fades out and pauses, and the pause track fades in |
| Settings, Save/Load, Campfire | No change, whatever was playing keeps playing |

Moving between the library screens keeps the same song going, since they share a playlist.
Going into the settings and back doesn't restart the menu music either.

## Playlists

Each kind of screen has a `Playlist`, a private enum inside `AudioService` that lists its
tracks:

```java
private enum Playlist {
  MENU(MusicId.MENU_HEARTHLIGHT, MusicId.MENU_STORYBOOK, MusicId.MENU_HEROES_GATE),
  MAP(MusicId.MAP_WANDERER, MusicId.MAP_FOG, MusicId.MAP_CROSSROADS),
  BATTLE(MusicId.BATTLE_CLASH, MusicId.BATTLE_IRONCLAD, MusicId.BATTLE_SKIRMISH),
  LIBRARY(MusicId.LIBRARY_ARCHIVE, MusicId.LIBRARY_SPECIMENS, MusicId.LIBRARY_STUDY),
  ELITE(MusicId.ELITE_BATTLE),
  BOSS(MusicId.BOSS_BATTLE),
  SHOP(MusicId.SHOP);
  ...
}
```

`next()` picks a random track from the list, but never the one that playlist picked last time.
Coming back to the map after a fight always gives a different song from the one before.

`startPlaylist` does nothing if that playlist is already the one playing. Otherwise it picks the
next track and crossfades to it, see [Crossfades](#crossfades). Tracks play on loop.

The tutorial battle isn't part of a run, so it always gets the normal battle playlist, even if
a room from an earlier run is still recorded.

All the music is OGG. MP3 encoders pad the start and end of a file, which leaves a short gap
every time a track loops. OGG loops cleanly.

## Crossfades

Changing songs doesn't cut straight over. The old song fades out over one second
(`CROSSFADE_SECONDS`) while the new one fades in from silence.

Each fade is a small `Fade` object that holds the song, which way it's fading, and what to do
when it finishes: stop the old song, or pause it for the pause menu. A libGDX `Timer` task moves
every fade along about 60 times a second, and cancels itself once nothing is fading.

A fade-in heads for the current music volume rather than a fixed one, so moving the volume
during a fade still ends at the right level. `stopMusic()` also stops songs that are still
fading out. The tests move the fades along by hand with `updateFades`, so they don't depend on
timing.

## Elite, boss and shop music

`BattleScreen` and `EncounterScreen` are used for more than one kind of room, so the screen
type alone isn't enough. `AudioService` looks up the room the player walked into through
`RunState`, using the active node's `RoomType`:

- `BATTLE_SCREEN` plays the boss track in a `FINAL` room, the elite track in an `ELITE` room,
  and the battle playlist anywhere else.
- `ENCOUNTER` switches to the shop track in a `SHOP` room. Events leave the map music playing.

`GdxGame` owns the `RunState` and passes it in with every screen change. See
[Map to Encounter Lifecycle](../wiki/Map-to-Encounter-Lifecycle) for why it outlives the screens.

## Victory and defeat

Arriving on the victory or defeat screen fades out the music and plays a short sound: a fanfare
for a win, and a slow falling flute line for a loss. Both go through `playSound`, so the sound
effects volume applies to them.

After an elite win the game goes to the elite portal instead of the map. The music is off at
that point because of the victory sound, so the portal and the temple screens start the map
playlist again, and the same song carries on when the player gets back to the map.

## Button clicks

Every button on the menu screens clicks: main menu, settings, save/load, library, card library,
item library and bestiary. None of those screens were changed to do it.

Buttons in scene2d fire a `ChangeEvent` when pressed, and change events bubble up to the stage's
root. Once a menu screen has been built, `onScreenShown` adds one `ChangeListener` to its root,
which plays the click whenever the actor that changed is a `Button`. Sliders and select boxes
fire change events too but aren't buttons, so dragging a slider doesn't click. Checkboxes are
buttons, so they do.

This used to happen in `onScreenChanged`. That now runs before the new screen is built, so the
listener was going onto the old screen's stage and the clicks went silent. `onScreenShown` was
added for that, and a test drives `GdxGame.setScreen` to check the clicks end up on the new
screen.

Gameplay screens are left out on purpose, since battles and the shop have their own sounds.

## Escape on menu screens

Menu screens get one more listener once they're built. `GdxGame.setScreen` calls
`BackOnEscape.attach` right after `onScreenShown`, and on the settings, save/load, library, card
library, item library and bestiary screens it makes Escape press the screen's Back button. It
looks for a visible button labelled "Back", so none of those screens had to change. Anything on
the screen that uses Escape itself, like an open dropdown, gets the key first.

It isn't audio, but it's set up in the same place as the clicks, and pressing Back with Escape
clicks the same as pressing it with the mouse.

## Where the audio is loaded

Music isn't kept in the screens' `ResourceService`. `AudioService` has its own store
(`musicStore`, a `ResourceService` it owns), and each track is loaded into it the first time it
plays. The library screens dispose their `ResourceService` when they close, so a song kept
there was cut off when going from the library into the item library.

`AudioService.load()` loads the sound effects into the current screen's `ResourceService`, and
the main menu, map and main game screens call it. Some screens register a fresh
`ResourceService` with nothing in it, like save/load and the library screens. Playing a sound
there that isn't loaded would crash the game, so the victory and defeat sounds and the clicks
go through `ensureLoaded` first. If the current `ResourceService` doesn't have the file, it's
loaded there before it plays.

## Volume settings

The settings panel has Master, Music and Sound Effects sliders and a Mute box. Changing one
saves the settings and passes two volumes to whatever is registered as the
`AudioSettingsApplier` in the `ServiceLocator`. Both already have the master volume and mute
worked in, by `getEffectiveMusicVolume()` and `getEffectiveSoundEffectsVolume()` in
`UserSettings`.

`AudioService` registers its `applyVolumes` method as the applier:

- Music plays at the music volume × `FULL_MUSIC_VOLUME` (0.5). 0.5 is the level the music was
  balanced at against the sound effects. The song that's playing changes straight away.
- `playSound` multiplies the volume it's given by the sound effects volume.

`ServiceLocator.registerAudioSettingsApplier` applies the saved settings as soon as it's called,
so the first song of a session already starts at the saved volume.

A screen can call `ServiceLocator.clear()` when it closes (the item library does), which drops
the applier. `onScreenChanged` checks on every screen change and registers it again if it's
missing.

## Pause menu music

Opening the pause menu (Escape or the pause button) fades out the song that's playing, pauses
it, and fades in a calm pause track. Resume, or pressing Escape again, fades the pause track out,
and the song fades back in from where it stopped.

`PauseMenuFactory` builds the pause menu for every screen that has one (map, battle, encounters
and the main game screen), so the hook goes there, next to the Save & Load listener:

```java
uiEntity.getEvents().addListener(PauseMenuDisplay.PAUSE_EVENT, AudioService::onGamePaused);
uiEntity.getEvents().addListener(PauseMenuDisplay.RESUME_EVENT, AudioService::onGameResumed);
```

`onGamePaused` keeps hold of the paused song (`heldTrack`) and fades in the pause track.
`onGameResumed` fades the pause track out and the held song back in, up to the current music
volume in case it was changed in the settings while paused. Resuming before the song has
finished fading out doesn't pause it. Pausing twice in a row doesn't stack, and resuming when
nothing was paused does nothing.

Leaving the screen from the pause menu, like Exit to Main Menu, doesn't fire the resume event.
`onScreenChanged` handles that instead: if the pause menu was open, it fades out the pause track
and stops the held song before the new screen's music starts.

## Diagrams

### Classes

```mermaid
classDiagram
    class GdxGame {
        -RunState runState
        +setScreen(ScreenType)
    }
    class AudioService {
        -Music playing$
        -Playlist nowPlaying$
        -Music heldTrack$
        -boolean gamePaused$
        -float musicVolume$
        -float soundEffectsVolume$
        -ResourceService musicStore$
        -List~Fade~ fades$
        +load()$
        +playSound(SoundId, float)$
        +playMusic(MusicId)$
        +stopMusic()$
        +setMusicVolume(float)$
        +onScreenChanged(ScreenType, RunState)$
        +onScreenShown(ScreenType)$
        +onGamePaused()$
        +onGameResumed()$
        -startPlaylist(Playlist)$
        -fadeInTrack(MusicId)$
        -fadeOutMusic()$
        -fade(Music, boolean, Runnable)$
        ~updateFades(float)$
        -followVolumeSettings()$
        -applyVolumes(float, float)$
        -leavePauseMenu()$
        -ensureLoaded(String) boolean$
        -addButtonClicks()$
    }
    class Fade {
        -Music music
        -boolean fadingIn
        -Runnable whenDone
        -float from
        -float elapsed
        -update(float) boolean
    }
    class Playlist {
        <<enumeration>>
        MENU
        MAP
        BATTLE
        LIBRARY
        ELITE
        BOSS
        SHOP
        -MusicId[] tracks
        -MusicId last
        -next() MusicId
    }
    class MusicId {
        <<enumeration>>
    }
    class SoundId {
        <<enumeration>>
    }
    class RunState {
        +getMapGraph() MapGraph
        +getActiveNodeId() Integer
    }
    class AudioSettingsApplier {
        <<interface>>
        +applyVolumes(float, float)
    }
    class ServiceLocator {
        +registerAudioSettingsApplier(AudioSettingsApplier)$
        +getAudioSettingsApplier() AudioSettingsApplier$
        +getResourceService() ResourceService$
    }
    class UserSettings {
        +set(Settings, boolean)$
        +applyAudioSettings(Settings)$
    }
    class SettingsPanel
    class PauseMenuFactory {
        +attach(Entity, GdxGame) SaveLoadPanel$
    }
    class ResourceService

    GdxGame "1" *-- "1" RunState
    GdxGame ..> AudioService : onScreenChanged and onScreenShown on every screen change
    AudioService ..> RunState : reads the current room
    AudioService *-- Playlist
    AudioService *-- "0..*" Fade
    Playlist --> "1..*" MusicId
    AudioService ..> SoundId
    AudioService ..> ResourceService : music in its own store, sounds in the screen's
    AudioService ..> AudioSettingsApplier : registers applyVolumes as
    ServiceLocator o-- AudioSettingsApplier
    SettingsPanel ..> UserSettings : saves on every change
    UserSettings ..> ServiceLocator : looks up the applier
    PauseMenuFactory ..> AudioService : pause and resume events
```

`AudioService` is all static, so nothing holds an instance of it. `GdxGame` and
`PauseMenuFactory` call into it directly, and the settings reach it through the applier it
registers.

### Changing screens

```mermaid
sequenceDiagram
    participant Old as Current screen
    participant Game as GdxGame
    participant Audio as AudioService
    participant SL as ServiceLocator
    participant List as Playlist
    participant Store as Music store

    Old->>Game: setScreen(MAP)
    Game-xOld: dispose()
    Game->>Audio: onScreenChanged(MAP, runState)

    opt no settings applier registered
        Audio->>SL: registerAudioSettingsApplier(applyVolumes)
        SL->>Audio: applyVolumes(saved music, saved effects)
    end
    opt the pause menu was open
        Audio->>Audio: fade out the pause track, stop the held song
    end

    alt the map playlist is already playing
        Note over Audio: nothing changes
    else anything else
        Audio->>List: next()
        List-->>Audio: a random map track, not the last one
        Audio->>Store: load it the first time it plays
        Store-->>Audio: Music
        Audio->>Audio: fade the old song out and the new one in over 1 s
    end

    Game->>Game: build the new MapScreen
    Game->>Audio: onScreenShown(MAP)
    Note over Audio: menu screens get their button clicks here
```

### Pausing

```mermaid
sequenceDiagram
    actor Player
    participant Menu as Pause menu
    participant Game as GdxGame
    participant Audio as AudioService
    participant Song as Current song
    participant Pause as Pause track

    Player->>Menu: Escape or the pause button
    Menu->>Audio: onGamePaused()
    Audio->>Song: fade out, then pause()
    Audio->>Pause: play on loop and fade in
    Note over Song: keeps its place

    alt Resume
        Player->>Menu: Resume
        Menu->>Audio: onGameResumed()
        Audio->>Pause: fade out, then stop()
        Audio->>Song: play() and fade in to the music volume
        Note over Song: carries on from the same spot
    else Exit to Main Menu
        Player->>Menu: Exit to Main Menu
        Menu->>Game: setScreen(MAIN_MENU)
        Game->>Audio: onScreenChanged(MAIN_MENU)
        Audio->>Pause: fade out, then stop()
        Audio->>Song: stop()
        Audio->>Audio: start the menu playlist
    end
```

### Changing the volume

```mermaid
sequenceDiagram
    actor Player
    participant Panel as SettingsPanel
    participant US as UserSettings
    participant SL as ServiceLocator
    participant Audio as AudioService
    participant Song as Current song

    Player->>Panel: moves a slider or ticks Mute
    Panel->>US: save the new settings
    US->>US: save to settings.json
    US->>SL: getAudioSettingsApplier()
    SL-->>US: AudioService.applyVolumes
    US->>Audio: applyVolumes(master × music, master × effects)
    Note right of US: both are 0 while Mute is ticked
    Audio->>Song: setVolume(music × 0.5)
    Audio->>Audio: keep the effects volume for playSound
```

## Adding a track

1. Put the OGG file in `source/core/assets/music/`.
2. Add its path to the end of `musicPaths` in `AudioService`.
3. Add an id to the end of `MusicId`. The ids match the paths by position, so both lists have
   to stay in the same order.
4. Add the id to a `Playlist`, or add a new playlist and use it in `onScreenChanged`.

`everyMusicAndSoundPointsAtARealFile` in `AudioServiceTest` fails if an id and a path don't
line up, or if the file is missing.


- **Instruments** are built from basic waveforms rather than recorded samples:
  - plucked strings and harp: stacked harmonics, with the higher ones dying away faster, like a
    real string
  - bells, music box and electric piano: FM synthesis, one sine wave wobbling the phase of
    another
  - pads and strings: several slightly detuned saw waves through a low-pass filter
  - brass: saw waves whose filter opens up on each note's attack
  - flute: a soft triangle wave with vibrato and a little breath noise
  - chiptune leads: square and pulse waves
  - drums: a kick from a sine wave that drops quickly in pitch, and snares, hats and shakers
    from filtered noise
- **Composing:** each track is written note by note, with its own tempo, key and chord
  progression. Each instrument part is rendered on its own.
- **Mixing:** each part is set to a target level, then reverb is added by convolving the mix
  with a fading noise burst, which acts like a room.
- **Loudness:** every track is normalised to the same loudness, so changing screens doesn't
  jump in volume. The pause track sits a little quieter.
- **Looping:** the reverb tail at the end of each track is folded back onto its start, so the
  end joins the start cleanly.
- **Export:** tracks are encoded as OGG (Vorbis) with ffmpeg. Each file was checked for its
  exact length and a clean join at the loop point before it went into the game.
- **Choosing:** three options were made for each of the main menu, map, battle and library
  screens and auditioned as MP3 previews. All three were kept as that screen's shuffled
  playlist. The victory sound and the click were each picked from three options, and the defeat
  sound was made the same way.

## Audio files

| File | Plays on | Length | Feel |
| --- | --- | --- | --- |
| `music/menuHearthlight.ogg` | Main menu | 46 s | Warm and a bit wistful, plucked strings and a soft flute |
| `music/menuStorybook.ogg` | Main menu | 49 s | Music-box waltz over harp |
| `music/menuHeroesGate.ogg` | Main menu | 40 s | Brass march with timpani |
| `music/mapWanderer.ogg` | Map | 38 s | Easygoing travelling music, picked guitar |
| `music/mapFog.ogg` | Map | 51 s | Slow pads and bells, calm and a bit mysterious |
| `music/mapCrossroads.ogg` | Map | 44 s | Folk jig with lute and hand drum |
| `music/battleClash.ogg` | Battle | 41 s | Driving and rock-ish, square-wave lead |
| `music/battleIronclad.ogg` | Battle | 45 s | Heavier, taiko drums, strings and brass |
| `music/battleSkirmish.ogg` | Battle | 37 s | Fast chiptune |
| `music/eliteBattle.ogg` | Elite battles | 38 s | Faster and more aggressive than a normal battle |
| `music/bossBattle.ogg` | Final boss | 44 s | Choir, taiko drums and a big brass tune |
| `music/shop.ogg` | Shop | 37 s | Bouncy marimba, accordion and oom-pah bass |
| `music/libraryArchive.ogg` | Library screens | 51 s | Calm, slow harp and celesta |
| `music/librarySpecimens.ogg` | Library screens | 55 s | Dark pads and sparse bells |
| `music/libraryStudy.ogg` | Library screens | 46 s | Lo-fi electric piano and soft flute |
| `music/pauseMenu.ogg` | Pause menu | 58 s | Music box over soft strings and a slow harp |
| `sounds/victory.ogg` | Winning a battle | 4 s | Short fanfare |
| `sounds/defeat.ogg` | Losing a battle | 7 s | Slow falling flute line |
| `sounds/buttonClick.ogg` | Menu buttons | 0.1 s | Short wooden click |

## Testing

`AudioServiceTest` has 49 tests and doesn't need a graphics context or a sound device.
`ResourceService` is mocked so the tests can see which tracks were started, the stage root is a
real `Group` that button events can be fired at, and the settings file points at a temp folder
so the tests never touch the real one. The fades are moved along by hand instead of on a timer.

What it covers:

- the right playlist for each screen, and the elite, boss and shop tracks from the room type
- the tutorial battle, the item library, and the elite portal and temple screens
- no restart when moving between screens that share music (settings, events, the library
  screens, the portal and temple screens on the way back to the map)
- shuffling never repeating the last track
- crossfading, and stopping songs that are still fading out
- music staying in its own store when a screen throws its resources away
- victory and defeat stopping the music
- clicks on menu screens only, only from buttons, on the save screen, and on the screen
  `GdxGame.setScreen` just built rather than the old one
- the saved volume at start, the sliders, mute, and the settings staying connected after a
  screen clears the `ServiceLocator`
- pausing, resuming, resuming mid-fade, pausing twice, resuming without pausing, quitting from
  the pause menu, and changing the volume while paused
- the settings panel's live sliders and mute, including after the audio restarts (added with the
  live volume settings)
- every `MusicId` and `SoundId` pointing at a real file

`BackOnEscapeTest` has 6 more tests for Escape on the menu screens: it presses Back, other keys
don't, hidden buttons are skipped, an open dropdown keeps its Escape, other screens are left
alone, and it's added to the screen `GdxGame.setScreen` just built.

To run just these:

```
cd source
./gradlew :core:test --tests "*AudioServiceTest" --tests "*BackOnEscapeTest"
```

What the tests can't check is how it sounds. By hand:

- go from the main menu into the settings and back, and the song should keep going
- click buttons on every menu screen, including the item library
- start a run, enter a fight, a shop and an event, and check each one's music and that the
  change fades rather than cuts
- win and lose a fight, and win an elite fight to check the portal has map music
- press Escape on the map and in a fight, then resume, and the song should pick up where it
  stopped
- press Escape on the settings, save/load and library screens, and it should go back
- move each slider and tick Mute, then restart the game to check the saved volume is used

## Known limitations

- Events use the map music rather than their own.