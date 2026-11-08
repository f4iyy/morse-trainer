# Morse Trainer

A minimal, single-screen Morse code copy trainer based on the CW Academy beginner curriculum (sessions 1 to 13). No scrolling, no clutter. Two themes: Catppuccin Latte (light) and Mocha (dark).

## Quick start

1. Press the big circle, or **Start**, to hear a message.
2. Type what you heard in the input field.
3. Press **Enter** to check. Correct characters turn green, wrong ones red, and the Morse pattern is shown.
4. Press **Enter** again for the next message.

The circle lights up in time with the tone, so you can also watch the rhythm.

## Path mode (default)

The **Path** chip walks you through each session step by step:

1. Characters, one at a time
2. Words
3. Abbreviations
4. Numbers
5. Callsigns
6. Phrases

Not every session has all six steps:

- Session 1 has four steps: characters, words, abbreviations and phrases (no numbers or callsigns).
- Sessions 2 to 9 have all six steps.
- Session 10 has seven steps, with Q codes added after numbers.
- Sessions 11 to 13 have one step, phrases only.

A step is passed after **10 messages with at least 80% correct**. Then the next step starts. After the last step, the next session unlocks. If you miss the threshold, you repeat the step. A small bar under the chips shows progress, for example `Step 1/4 · Characters · 3/10`.

To practice one type only, click its chip (Characters, Words, ...) instead of Path.

## Sessions

Use the arrows at the top to move between sessions 1 and 13. Each session adds new characters, words, abbreviations, callsigns and phrases, following the CW Academy beginner curriculum. The word lists come from the original trainer at morsecode.world.

## Controls

| Action | Control |
| --- | --- |
| Start a message, or replay the current one | Circle button |
| Replay the current message | **Replay** button or **Esc** |
| Check answer / next message | **Enter** |
| Reveal the answer (counts as a miss) | **Tab** or **Reveal** |
| Switch theme | **Latte / Mocha** button |
| Switch language (French / English) | Flag button |

When nothing is focused, **Space** or **Enter** also starts a message.

### Prosigns

Sessions 8 to 10 use prosigns. Type them with one key:

| Key | Prosign |
| --- | --- |
| `+` | `<AR>` |
| `=` | `<BT>` |
| `*` | `<SK>` |
| `%` | `<BK>` |

You can also type them out in full, for example `<AR>`. A reminder appears under the circle when a message contains prosigns.

## Customization

Click **Customization** at the bottom to open or close the panel.

- **Callsign**: replaces `[your callsign]` in the phrases of sessions 11 to 13. Defaults to `N0CALL`.
- **Speed**: character speed in WPM (5 to 40).
- **Farnsworth**: overall speed in WPM. Characters are sent at the Speed value, with longer gaps between characters and words. It cannot exceed Speed.
- **Pitch**: tone frequency (350 to 900 Hz).
- **Volume**: 5 to 100%.

## Scoring

The header shows the number of messages, your accuracy, and your current streak. Accuracy is counted per character (each correct character in the right position counts). The streak counts consecutive messages with every character correct. Spaces are ignored when checking. The score resets when you reload the page.

## Saved settings

Speed, Farnsworth, pitch, volume, callsign, session, message type, theme and language are stored in your browser (local storage). They stay on your device and are not sent anywhere. Clearing site data resets them.

## Notes

- Audio starts only after you interact with the page, as required by browsers.
- Copy practice only. There is no sending or keyer mode.
- Phrases in sessions 11 to 13 are long. Type them in one go and press **Enter**.