# 1.0.13

- No black shape over the character in the Transmogrify window (and the Dressing Room) when the window lies over your or your target's unit frame. While such a window covers a unit frame, the portrait under it is the game's flat picture.
- No corner of the 3D model sticking out past the round frame on targets with a big head (a wing or a crest reached the corner of the model's square). The square is a little smaller now; the face and the dark edge around it keep their size.

# 1.0.12

- A portrait that showed an empty dark circle instead of a face loads its model again by itself.
- A portrait in a window (a merchant, a quest giver, the character window) that stayed flat because its model was slow to load turns 3D by itself, like the ones on unit frames.
- No 3D model on the buttons of the gamepad action bars, where the game draws a unit's portrait as a button's icon.
- "Background in unit colour" follows a unit that turns hostile or friendly while it is on the portrait.
- Less work every frame while the target of your target is shown.
- The ready check portrait no longer counts as a party one for a player whose name starts with "Party" or "Raid".
- Help texts in the settings window match what the switches do: the ready check belongs to the first switch, there is no PvP window with a portrait, the size slider changes the size of the face.
- Where the game keeps a mob's identity from addons (dungeons), the mob's portrait stays the game's picture. Nothing changed here, it is now written in the description.

# 1.0.11

- Party portraits stay 3D in a fight. The game showed its flat picture again over the 3D face every time the member's health changed, so the portrait looked still until the model was loaded anew.

# 1.0.10

- Party portraits move the way the target's does. They were made to play one standing animation and stood still once it ended, so they looked like the flat picture.
- A party portrait that stayed flat turns 3D by itself: when the member was out of sight as the group formed and has now come close, or when the model failed to load.
- A model is loaded again when its frame comes back on screen.
- /ff debug also prints each model's load state.

# 1.0.9

- The target's level is back in its circle: the game hid the circle after you targeted someone's pet and showed it again only on a /reload.
- Thinner dark edge around the 3D face: it fades in over a much narrower band, so more of the face shows inside the ring.
- New "Background in unit colour" option: the background takes a dark shade of a player's class colour, or of an NPC's name colour (red hostile, yellow neutral, green friendly).

# 1.0.8

- A grey or coloured portrait (a mob tapped by someone else, a ghost, low health) no longer darkens the square corners outside the ring.

# 1.0.7

- Dead, ghost, offline and low-health units keep their 3D model, tinted like the game's picture: grey, blue or red, instead of switching to the flat picture.
- The trade window's other player gets a round portrait with its ring, not a square model over the frame.

# 1.0.6

- Party portraits play their own idle animation, apart from the character in the world.
- A low-health tint no longer reloads the model.
- A model that fails to load out of combat is tried again.
- The Options button no longer closes the game's Options.

# 1.0.5

- The minimap button stays where a minimap button collector (like Leatrix Plus) put it: it was put back on the minimap's edge at every fight.
- The target of target portrait, which the game redraws every frame, no longer does its layout work every frame.
- A unit whose identity the game hides keeps the flat picture instead of showing the previous unit's model; its model comes when combat ends or on the next swap.
- A new unit's model shows only once it has really loaded, and the portrait's own alpha changes are kept.
- Closed windows no longer reload their model; the help texts say which portraits each switch covers.
- The Options page button no longer errors in combat.

# 1.0.4

- Renamed to Forever 3D Portraits. The folder and /ff stay the same, so your settings stay too.
- Minimap button: left-click opens the settings, right-click turns the addon on or off, and a switch in the window hides it. It's made with LibDBIcon, so minimap button collectors (like Leatrix Plus) take it in with its own tooltip.

# 1.0.3

- The model's square never grows past 80% of the circle, where its corners stay under the ring art; a bigger face comes from bringing the camera closer, so no corner sticks out and the dark edge stays thin.
- Unit frame portraits follow the game's own tint: when the game greys, blues (ghost), reddens (low health) or desaturates (offline) the picture, the flat picture shows so you see it; back to 3D when the tint goes.

# 1.0.2

- Fix: a model the game had cached could fire its loaded event while being shown and loop until a "C stack overflow" error.
- Dead, released, offline and tapped units show the game's own picture instead of a full-colour model (the game tints it grey where it does so on its own); a new unit on the same frame is checked afresh.
- A unit that comes back after its frame was hidden (target cleared, then targeted again) gets its model loaded again, so a new look or shape shows.
- A model that finishes loading after the unit came back into sight is shown, not left blank.
- With the Edit Mode party background on, party portraits stay above it: the background moves to the bottom layer.
- Where the game hides a unit's identity, a model is not reloaded on every redraw; a new target, focus, pet or party member is noticed from the game's events and shows the flat picture until its model is there.
- Tapping by someone else is noticed at once.
- Health and state events only check portraits that are on screen.
- Where the game hides a unit's identity from addons, portraits no longer risk a Lua error.
- The side tabs of the character and inspect windows keep their icons instead of getting a model.
- The NPC windows help and the README list every window that gets a model.

# 1.0.1

- 3D under the ring only on unit frames; windows keep the model above their portrait.
- A model is loaded again only for a new unit, not on every portrait update.
- The portrait size is kept inside 70-85% in the window too.
- The game's Options page follows the language picked in the window.

# 1.0.0

- First version: living 3D portraits for unit frames, party frames and NPC windows.
