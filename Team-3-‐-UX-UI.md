# Overview

# Combat Background Framework

The framework displays a configurable static image behind combatants. Backgrounds are defined in JSON and selected by ID, allowing new artwork to be added without changing rendering code.

## Main components

| Component | Purpose |
| --- | --- |
| `CombatBackgroundConfig` | Stores a background's ID, name, and texture path. |
| `CombatBackgroundConfigs` | Finds configurations by ID. |
| `CombatBackgroundComponent` | Draws the image to fill the camera view without stretching. |
| `ForestGameArea` | Validates the selection, loads the texture, spawns the background, and handles cleanup. |

## Adding and selecting backgrounds

Place the image in `source/core/assets/images` and add an entry to `source/core/assets/configs/backgrounds.json`:

```json
{
  "backgrounds": [
    {
      "id": "forest",
      "name": "Forest",
      "texture": "images/grass_1.png"
    }
  ]
}
```

Each entry needs a unique, case-sensitive ID, a nonblank name, and an existing texture path relative to `source/core/assets`.

Select the background when creating the area:

```java
ForestGameArea gameArea =
    new ForestGameArea(terrainFactory, mapProgression, "forest");
gameArea.create();
```

Omit the ID or pass `null` to use the original terrain. The documented `BattleScreen` currently passes `null`.

## Behaviour

- The image follows an unrotated orthographic camera and scales with its viewport and zoom. Its aspect ratio is preserved, with excess content cropped.
- It renders above terrain and behind combatants using layer `0` and Z index `1f`. Terrain and collision walls remain underneath.
- Missing or invalid configurations and missing texture files leave the original terrain visible. Asset decoding failures are not generally handled by this fallback.
- `ForestGameArea` loads and unloads textures through `ResourceService`; the rendering component does not dispose of them.
- One static background is selected at area creation. Animation, parallax, and runtime switching are not implemented.

## Testing

`CombatBackgroundConfigsTest` covers matching IDs, unknown IDs, null IDs, and empty collections. Manually check image scaling, rendering order, fallback behaviour, and leaving/reopening battles.

*Based on `task/background-framework`, commit `a702bee`.*

# Current rotating backgrounds
Currently GdxGame.java holds a private member variable `List<String>` of background ids: `private static final String[] BACKGROUND_IDS`.
It also has a method to retrieve the current `backgroundId`.

```
/**
   * Returns the background id of the current battle instance
   *
   * @return String background id for the current battle
   */
  public String getBackgroundId()
```

This function is dependent on the current node that player is on in the map. That is how the background changes from level to level. This backgroundId is passed to `BattleGameArea` via `BattleScreen`, and `BattleGameArea` passes it to `ForestGameArea` where the id the evaluated and the background is rendered. 

Here is the Sequence diagram of the interactions between the classes for further clarification:

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Game Setup
    participant Game as Game
    participant Battle as BattleGameArea
    participant Forest as ForestGameArea
    participant Config as CombatBackgroundConfigs
    participant Files as LibGDX Files
    participant Resources as Resource Service

    Caller->>Caller: Evaluate tutorialBattle

    alt Tutorial battle
        Caller->>Battle: new BattleGameArea(..., "dungeon", ...)
    else Normal battle
        Caller->>Game: getBackgroundId()
        Game-->>Caller: backgroundId
        Caller->>Battle: new BattleGameArea(..., backgroundId, ...)
    end

    Battle->>Forest: super(..., backgroundId)
    Forest->>Forest: Store backgroundId

    Note over Forest: create() is called
    Forest->>Forest: readBackgroundConfig()

    alt backgroundId is null or blank
        Forest-->>Forest: Return
    else Valid backgroundId
        Forest->>Config: Load configuration file

        alt Configuration file unavailable
            Config-->>Forest: null
            Forest-->>Forest: Log warning and return
        else Configuration loaded
            Forest->>Config: get(backgroundId)
            Config-->>Forest: Selected configuration

            alt Configuration not found
                Forest-->>Forest: Log warning and return
            else Configuration found
                Forest->>Forest: Validate name and texture

                alt Invalid name or texture
                    Forest-->>Forest: Log warning and return
                else Valid configuration
                    Forest->>Files: Check texture exists

                    alt Texture missing
                        Files-->>Forest: false
                        Forest-->>Forest: Log warning and return
                    else Texture exists
                        Files-->>Forest: true
                        Forest->>Forest: Assign backgroundConfig
                    end
                end
            end
        end
    end

    Forest->>Forest: spawnBackground()

    alt backgroundConfig is null
        Forest-->>Forest: Return without spawning
    else Background configuration available
        Forest->>Resources: getAsset(texture, Texture.class)
        Resources-->>Forest: Return texture
        Forest->>Forest: Set Nearest texture filtering
        Forest->>Forest: Create Entity with CombatBackgroundComponent
        Forest->>Forest: spawnEntity(background)
    end
```

Otherwise, this flow-chart also describes the process:

```mermaid
flowchart TD
    A["Game setup"] --> B{"tutorialBattle?"}

    B -- Yes --> C["Use background ID: dungeon"]
    B -- No --> D["Call game.getBackgroundId()"]

    C --> E["Pass ID to BattleGameArea"]
    D --> E

    E --> F["Pass ID to ForestGameArea"]
    F --> G["Store backgroundId"]
    G --> H["create()"]
    H --> I["readBackgroundConfig()"]

    I --> J{"ID null or blank?"}
    J -- Yes --> K["Return without configuration"]
    J -- No --> L["Load CombatBackgroundConfigs"]

    L --> M{"File loaded?"}
    M -- No --> N["Log warning and return"]
    M -- Yes --> O["Look up configuration by ID"]

    O --> P{"Configuration found?"}
    P -- No --> N
    P -- Yes --> Q["Validate name and texture"]

    Q --> R{"Configuration valid?"}
    R -- No --> N
    R -- Yes --> S{"Texture file exists?"}

    S -- No --> N
    S -- Yes --> T["Assign backgroundConfig"]

    K --> U["spawnBackground()"]
    T --> U

    U --> V{"backgroundConfig is null?"}
    V -- Yes --> W["Skip background"]
    V -- No --> X["Load texture from Resource Service"]
    X --> Y["Create background entity"]
    Y --> Z["Spawn entity"]
```

## To change the rotating backgrounds
1. Add the desired background .png file into the `images/` folder
2. Initialise it in backgrounds.json. Give it an id, name, and texture in the json file.
3. Add the id to the `BACKGROUND_IDS` list in `GdxGame`. Note that the order of the list is the order the backgrounds show up in the game.
4. Add the path of the .png to the `private static final String[] forestTextures` list in `ForestGameArea.java` so the texture can be loaded.

# Battle encounter background references
* Cave: [https://au.pinterest.com/pin/708542953886865257/](https://au.pinterest.com/pin/708542953886865257/)
* God Mountain: [https://au.pinterest.com/pin/588282770101334105/](https://au.pinterest.com/pin/588282770101334105/)
* Sky Tower: [https://au.pinterest.com/pin/1477812375271747/](https://au.pinterest.com/pin/1477812375271747/)
* God Statues: [https://au.pinterest.com/pin/1052857219119466977/](https://au.pinterest.com/pin/1052857219119466977/)
* Church: [https://au.pinterest.com/pin/991847517906288932/](https://au.pinterest.com/pin/991847517906288932/)
* Mystical Tree, Stones Ruins, Cemetery: [https://craftpix.net/freebies/free-pixel-art-fantasy-2d-battlegrounds/](https://craftpix.net/freebies/free-pixel-art-fantasy-2d-battlegrounds/)

# Player stats icons references 
* Money/Gold icon: [https://lovelyov.click/product_details/13883108.html](https://lovelyov.click/product_details/13883108.html)
* Piety/Level icon: [https://www.flaticon.com/free-icon/trophy_1683698](https://www.flaticon.com/free-icon/trophy_1683698)
* Energy icon: [https://uxwing.com/lightning-icon/](https://uxwing.com/lightning-icon/)

# Player image reference 
* Player image from: @mariadeniseanda

# Cloud platform image references
* Player cloud platform: [https://www.vecteezy.com/png/79510015-pixel-art-cloud-simple-sky-weather-icon-design-art](https://www.vecteezy.com/png/79510015-pixel-art-cloud-simple-sky-weather-icon-design-art)
* Enemy cloud platforn: [https://www.vecteezy.com/png/76338619-large-red-chinese-cloud-cluster-icon-pixel-art-graphic-element](https://www.vecteezy.com/png/76338619-large-red-chinese-cloud-cluster-icon-pixel-art-graphic-element)

# Enemy Stats Icon References 
* Armour icon: [https://dinopixel.com/iron-armor-pixel-art-25532](https://dinopixel.com/iron-armor-pixel-art-25532)