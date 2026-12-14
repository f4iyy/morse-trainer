# Morse Trainer

A minimal, single-screen Morse code copy trainer based on the CW Academy beginner curriculum (sessions 1 to 13). No scrolling, no clutter. Two themes: Catppuccin Latte (light) and Mocha (dark).

## Quick start

1. Press the big circle, or **Start**, to hear a message. It repeats, with a short pause, until you answer.
2. Type what you heard in the input field.
3. Press **Enter** to check. Correct characters turn green, wrong ones red, and the Morse pattern is shown.
4. The next message starts by itself: about a second later if you were right, or after the message has been played three more times if you made a mistake.

Pressing **Enter** with an empty field just replays the message.

Need a break? Press **Space** or the circle (it shows a pause icon while the trainer is running). Everything stops, including the repeats and the move to the next message, until you press it again. Space works even while typing: spaces are not needed in answers, since they are ignored when checking. The circle lights up in time with the tone, so you can also watch the rhythm.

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

### What each session teaches

Sessions 1 to 10 each add a few new characters and reuse those from earlier sessions. Sessions 11 to 13 add no new characters: they practice full exchanges (QSOs), using everything learned so far.

| Session | New characters | What you practice |
| --- | --- | --- |
| 1 | `A` `T` `E` `N` | First letters: short words (TEA, EAT, TEN), a few abbreviations (AA, NET) and tiny phrases. |
| 2 | `S` `I` `O` `1` `4` | First digits. Words like STONE, NOISE; abbreviations ES, SN, STN; first numbers and callsigns (N1AS). |
| 3 | `R` `H` `D` `L` `2` `5` | Common English words (THE, HER, HALL), and the first signal reports: RST, `RST IS 555`, DE, HR, NR. |
| 4 | `U` `C` | Words with CH and OU (CHAT, COUCH); abbreviations UR, TU, CUL, OC; phrases like `UR RST IS`. |
| 5 | `M` `W` `3` `6` `/` | The slash, used in portable callsigns (`N3AM/4`, `DL1AT/5`). Words like WATER, WHERE; abbreviations OM, WL, SHUD; phrases like `SWR IS 2 TO 1`. |
| 6 | `F` `Y` `?` | The question mark: `NAME?`, `UR NAME?`, HW?. Abbreviations FER, CW, RF, SWR; telling your name: `NAME IS WILL`. |
| 7 | `G` `P` `Q` `7` `9` `,` | The comma, in locations: `HOME IS CODY, WY`, `QTH IS TRAPPE, MD`. More portable callsigns (`G4AN/3`, `W3/PY2AA`). Abbreviations GM, GE, CPI, RIG, OP; describing your station: `RIG IS ICOM`. |
| 8 | `B` `V` `<AR>` | First prosign, `<AR>` (end of message). Abbreviations 73, FB, PSE, PWR, QRM, POTA; reports like `UR RST IS 559`. |
| 9 | `J` `K` `8` `0` `<BT>` | All ten digits now known. Prosign `<BT>` (break). Abbreviations K, R, SK, TKS, OK, YL; antenna words (DIPOLE, VERTICAL). |
| 10 | `X` `Z` `.` `<BK>` `<SK>` | The full alphabet. Prosigns `<BK>` (break-in) and `<SK>` (end of contact). The 13 most common Q codes (QRL, QRM, QRS, QSB, QSL, QSY, QTH, ...), city names and DX callsigns (ZL2TT, VK4OM). |
| 11 | none | The opening of a contact: calling, signal report, name and location, e.g. `[your callsign] DE K6RB UR RST 579 ...`. |
| 12 | none | The middle of a contact: weather, temperature, rig, antenna and age. |
| 13 | none | Closing a contact: thanks, 73, `<SK>` and the final goodbye. |

`[your callsign]` is replaced by the callsign set in Customization.

This trainer moves three punctuation marks compared with the original CW Academy order: `/` is taught in session 5 (instead of 7), `?` in session 6 (instead of 5) and `,` in session 7 (instead of 6). The words and phrases that use them were moved to match, so no message ever contains a character you have not learned yet.

## Controls

| Action | Control |
| --- | --- |
| Start a message | Circle button (play icon) |
| Pause / resume | Circle button (pause icon while playing) or **Space** |
| Replay the current message | **Replay** button or **Esc** |
| Check answer | **Enter** |
| Replay the current message | **Enter** with an empty field |
| Reveal the answer (counts as a miss) | **Tab** or **Reveal** |
| Switch theme | **Latte / Mocha** button |
| Switch language (French / English) | Flag button |

Before the first message, when nothing is focused, **Space** or **Enter** also starts one.

### Prosigns

A prosign (procedural sign) is a group of letters sent as one character, with no gap between them. They are taught in sessions 8 to 10, and used throughout the full exchanges of sessions 11 to 13. Type each one with a single key:

| Prosign | Morse | Meaning | Example | Key |
| --- | --- | --- | --- | --- |
| `<AR>` | `.-.-.` | End of message. Sent at the end of a transmission, before handing over (often followed by the callsign and `K`). | `... UR RST 579 <AR>` | `+` |
| `<BT>` | `-...-` | Break between two parts of the same message, like a new paragraph. Also written `=`. | `WX RAIN TEMP 42 <BT> RIG IS K3` | `=` |
| `<BK>` | `-...-.-` | Break-in: hand over at once, for a quick exchange without repeating the callsigns. | `NAME IS PETE <BK>` | `%` |
| `<SK>` | `...-.-` | End of contact: the QSO is over and the station stops transmitting. Usually sent after `73`. | `TNX FER QSO 73 <SK>` | `*` |

You can also type them out in full, for example `<AR>`. A reminder appears under the circle when a message contains prosigns.

## Customization

Click **Customization** at the bottom to open or close the panel.

- **Callsign**: replaces `[your callsign]` in the phrases of sessions 11 to 13. Defaults to `N0CALL`.
- **Speed**: character speed in WPM (5 to 40). Defaults to 20.
- **Farnsworth**: overall speed in WPM. Characters are sent at the Speed value, with longer gaps between characters and words. It cannot exceed Speed. Defaults to 15.
- **Pitch**: tone frequency (350 to 900 Hz).
- **Volume**: 5 to 100%.

## Scoring

The header shows the number of messages, your accuracy, and your current streak. Accuracy is counted per character (each correct character in the right position counts). The streak counts consecutive messages with every character correct. Spaces are ignored when checking. The score resets when you reload the page.

## Saved settings

Speed, Farnsworth, pitch, volume, callsign, session, message type, theme and language are stored in your browser (local storage). They stay on your device and are not sent anywhere. Clearing site data resets them.

## Notes

- Audio starts only after you interact with the page, as required by browsers.
- The page is a single self-contained file: the fonts (DM Sans and JetBrains Mono, SIL Open Font License) are embedded, so it works offline and makes no network requests.
- Copy practice only. There is no sending or keyer mode.
- Phrases in sessions 11 to 13 are long. Type them in one go and press **Enter**.