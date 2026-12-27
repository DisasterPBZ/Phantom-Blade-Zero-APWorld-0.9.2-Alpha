# Phantom Blade Zero for Archipelago

APWorld 0.10.0 and PBZArchipelago 0.17.0 (alpha)

Play Phantom Blade Zero in an Archipelago multiworld. Weapons, phantom edges, accessories, medicines, keys, shards, reforge
talismans and upgrade materials can be anywhere: in your own game or in somebody else's. If you like, you share your deaths, too.

## Files

| File | What it's for |
| --- | --- |
| `phantom_blade_zero.apworld` | The randomizer file for the Archipelago Launcher |
| `PBZArchipelago.zip` | The mod for the game (needs UE4SS) |
| `Phantom Blade Zero.yaml` | The settings for your slot |

The three belong together, so always take all of them from the same version.

## Setting it up

You need Archipelago 0.6.0 or newer, UE4SS in the game, and a save at the first Bell of a new game.

1. Close the game and back up your saves (the folder `ProjectPBZ/Saved/SaveGames`).
2. Unzip `PBZArchipelago.zip` and copy the folder `PBZArchipelago` into the game's `ue4ss/Mods` folder. Delete an older one first.
   If you're updating in the middle of a run, copy the new one over the old one instead: its `bridge` folder remembers what you've
   already received.
3. In the Archipelago Launcher, click **Install APWorld** and pick `phantom_blade_zero.apworld`. Then restart the Launcher.
4. Put your name into `Phantom Blade Zero.yaml`, copy it into Archipelago's `Players` folder together with everybody else's files,
   and click **Generate**.
5. Upload the zip from the `output` folder at https://archipelago.gg/uploads and create a room.

## Playing

1. Start **Phantom Blade Zero Client** from the Launcher and connect to the room.
2. Start the game and load a fresh copy of your save at the first Bell. The client says when it has found the mod.

Good to know:

- The mod does nothing until the client is connected, and it leaves saves alone that don't belong to the run.
- Weapons, accessories, medicines, keys, reforge talismans and parts open the game's own pickup window. Upgrade materials, dust and
  Traversal Talismans have no such window in the game, so they show a line of text.
- Whatever comes in waits until a fight (15 minutes at most) or a cutscene (5 minutes at most) is over.
- Rest at a Bell before you quit. If you load an older save, weapons and keys come back by themselves, but upgrade materials and dust
  that came in after that save don't.
- Leave co-op off, and don't use New Cycle or the 66 Days difficulty.
- Don't empty the mod's `bridge` folder during a run.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `goal` | `true_ending` | `true_ending`, `normal_ending` or `either_ending`: the last boss of that ending finishes your game |
| `death_link` | `false` | When you die, everybody with death link dies, and the other way round |
| `include_equipment` | `true` | Weapons, phantom edges, accessories and medicines, the ones that open paths included |
| `include_quest_items` | `true` | Keys, cranks and the quest pieces that work like keys |
| `include_treasures` | `true` | The spots of the treasures (the treasures themselves stay with you) |
| `include_amber_blackstone` | `true` | Sha-Chi Amber and Blackstone shards |
| `include_reforge` | `true` | Reforge talismans |
| `include_bosses` | `true` | Every beaten boss sends something |
| `include_materials` | `true` | The 753 upgrade material spots. They never hold anything essential |
| `include_readings` | `false` | Books, letters and notes. They never hold anything essential |
| `include_achievements` | `false` | Achievements. They never hold anything essential |

Quest items that you hand to somebody, the treasures and the six weapons that some Bells need stay in their normal places.
Upgrade materials and dust arrive in the order and the amounts of the normal game, whoever finds them.

## Commands in the client

| Command | What it does |
| --- | --- |
| `/status` | Shows whether the game, the mod and the server are connected |
| `/deathlink` | Switches death link on or off |
| `/testdeath` | Lets a pretend death come in, only for you |
| `/found part of a name` | Lists open spots with that name. `/found 1` then counts the first one, for a spot that didn't count by itself |
| `/usesave` | Tells the mod that the loaded save is the right one |
| `/giveagain confirm` | Hands out everything once more, after going back to a much older save |
| `/goal confirm` | Reports the end of the game by hand |
| `/bridge auto` | Looks for the mod's folder again |

If something goes wrong, `mod log.txt` in the mod's `bridge` folder shows what the mod did.

## Credits and licence

Based on the work of Disssassster and everybody credited in the releases. MIT licence, see `LICENSE`.
