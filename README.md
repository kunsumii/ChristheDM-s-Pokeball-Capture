[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Q5Q6UAODC)

**Discord:** Join the discord here to give feedback/check out the other modules: https://discord.gg/57vxnVb5GK

# Pokéball Capture

A lightweight capture animation helper:
- When a user uses an item whose **name** matches one of the configured Pokéball item names (default list: `Pokeball`)
- And they have **exactly one** target selected
- The item image flies from the user's token to the target, shakes 3 times, then asks if the capture succeeded.

Optionally, on a confirmed successful capture it can **clone** the Pokémon actor into the capturing player's trainer folders (`X: Active` or `X: Box`). This behavior is configurable and can be disabled.

## Install
Drop the `pokeball-capture` folder into `Data/modules/` (or install from a manifest you host yourself).

## Usage
1. Goto the config settings and set the "Names" for all your Pokeballs. 
2. While a Pokeball is in your inventory, target an actor and activate the item to trigger this module (The item may need an Activity if using dnd5e)
3. After the 3rd shake, the configured audience will be asked: **Capture successful?** (Yes/No)
4. If capture is successful and **Auto-Store Captures** is enabled, the origin player is prompted: **Box or Active?**

## Settings
- **Pokéball Item Names**
- **Capture Dialog Shown To**
- **Auto-Store Captures to Trainer Folders**
- **Throw Travel Duration**
- **Shake Duration**
- **Pause Between Shakes**
- **Sprite Size**
- **Throw Arc Height**
- **SFX: Throw**
- **SFX: Ball Reaches Pokémon**
- **SFX: Shake**
- **SFX: Successful Capture**
- **SFX: Failed Capture**

### Token Visibility
When the ball reaches the target token, the module (GM-executed) hides the target during the shake sequence.
- If capture is **successful**, the token remains hidden.
- If capture is **failed**, the token's previous hidden/visible state is restored.

### Auto-Store Folder Structure
If enabled, the module will create/reuse:
- A root actor folder named `X` (trainer name)
- Child folders: `X: Active` and `X: Box`

The captured Pokémon actor is cloned into the chosen folder and renamed to `X's <Pokémon Name>`, with prototype token **Link Actor Data** enabled.

## Extensibility
After resolution, the module calls:
- `Hooks.callAll("pokeballCaptureResolved", data)`

After a GM stores a captured Pokémon, the module calls:
- `Hooks.callAll("pokeballCaptureStored", data)`

## Extensibility
By using this module, you accept that you are okay with AI being used to assist in the creation of the module.

https://github.com/user-attachments/assets/671e7583-1884-4a60-b07c-de2d9a4a2687
