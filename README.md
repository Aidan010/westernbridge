# The School That Never Failed

A standalone branching story game set at Westbridge Academy. You play as Maya, make choices, discover notebook clues, and unlock 10 different endings.

## Description

The School That Never Failed is a branching story game about Maya, a new student at Westbridge Academy. Choose whether to survive, investigate, or resist as you uncover the school's secrets, unlock 10 endings, save progress, and share all-ending rankings with JSON export/import.

## Play Online

You can play the game here:

<https://adf179cd-2039-4218-9821-46bdf9814ba9-00-s7pry59skteq.pike.replit.dev/>

Demo video:

<https://bssgj-my.sharepoint.com/:v:/g/personal/aaron_zhang800947-bicd_basischina_com/IQCRSr_DiBGmS7Yn1zTWrQ1dAb9uAyDNKRGbeQYknpUu7KM?e=pNXX8G>

## How to Play

1. Open `westbridge_branching_game.html` in a web browser.
2. Click `Start Story`.
3. Read each scene and choose one option.
4. Replay different paths until you unlock all 10 endings.

The game saves progress in your browser automatically, including visited scenes, endings found, and the all-endings ranking.

## Files

Keep these files in the same folder:

- `westbridge_branching_game.html` - the game
- `westbridge_sound_gate.wav`
- `westbridge_sound_surveillance.wav`
- `westbridge_sound_cafeteria.wav`
- `westbridge_sound_auditorium.wav`
- `westbridge_sound_documents.wav`
- `westbridge_sound_hallway.wav`
- `westbridge_sound_network.wav`
- `westbridge_sound_ending.wav`

`westbridge_background_sound.wav` is an older sound file. The current game uses the scene-specific sound files above.

## Ranking and JSON

The ranking is local to each browser. Other people cannot see your ranking automatically unless you share it.

To share rankings:

1. Unlock all 10 endings.
2. Use `Export JSON` in the ranking section.
3. Send the downloaded `westbridge-ending-ranking.json` file to another player.
4. They open the game and use `Import JSON` to merge that ranking into their copy.

This works without a server. A live ranking that everyone can see at the same time would need an online database or backend.

## Notes

- No installation is needed.
- The game works as a single HTML file plus audio files.
- Sound is optional and controlled by the in-game sound button/audio controls.
- Progress is stored in browser local storage, so clearing browser data can remove saved progress.
