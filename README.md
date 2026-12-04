# Conveyor Belt Vigilance Task

A free, browser-based game that measures **vigilance** (staying alert when little happens) using a conveyor belt of shirts. It was designed with manufacturing front-line work in mind.

Players watch shirts move along a belt and click any **shrunken** shirt as fast as they can. Shrunken shirts are rare and appear at unpredictable times. The game records how quickly and how accurately each player responds.

> **Status: prototype.** This is adapted from the Psychomotor Vigilance Task (PVT) but has **not been validated** against it. Scores must not be used to judge whether anyone is alert or safe to work.

## How to play

1. Open the game in a web browser (desktop or phone).
2. Press **Start test**.
3. Click or tap each shirt that looks **smaller than the others**.
4. Don’t click normal shirts.
5. After 3 minutes, your results appear.

There is no right-or-wrong feedback during the test. A yellow ring and a click counter only confirm that a click was registered.

## What it measures

| Measure | Meaning | Rule used |
|---|---|---|
| Reaction time | Time from a shrunken shirt appearing to the click | Recorded in milliseconds |
| Lapse | A very slow response | Over 500 ms |
| Miss | A shrunken shirt passed with no click | No click before it left the screen |
| False start | A response too fast to be a real reaction | Under 100 ms |
| False alarm | A click on a normal shirt | Any click on a normal shirt |

The 500 ms and 100 ms limits follow common PVT conventions.

## Task settings

| Setting | Value |
|---|---|
| Session length | 180 seconds (3 minutes) |
| Gap between shrunken shirts | Random, 2 to 10 seconds |
| Defect type | Shrinkage only |
| Belt speed | Constant |

## What players see

- How many shrunken shirts they spotted
- Their average speed in seconds
- How many wrong clicks they made
- Whether their speed stayed steady, slowed or improved over the 3 minutes

A collapsed **See detailed numbers** section holds the full trial-by-trial table for researchers.

## Privacy and anonymous data

- The game asks for **no name, email or personal information**.
- Each session gets a **random 6-character code** that is not linked to the player.
- **Nothing is sent anywhere.** The game has no server and stores no data.
- Players can copy an **anonymous result code** and send it to the researcher themselves, only if they choose to.

Example anonymous result code:

```
K7QX2M|d10|hit9|ok7|lap1|miss1|fs0|fa1|rt392|m1:380|m2:405|m3:430
```

`d` = shrunken shirts shown, `hit` = clicked, `ok` = valid, `lap` = lapses, `miss` = misses, `fs` = false starts, `fa` = false alarms, `rt` = mean reaction time (ms), `m1`/`m2`/`m3` = mean reaction time in each minute.

To study results, paste the codes into a spreadsheet and use **Data, then Split text to columns** with `|` as the separator.

## Run it yourself

Download `index.html` and double-click it to open it in your browser. No installation is needed.

## Limitations

- **Not validated.** It hasn’t been compared with a standard PVT.
- **Short session.** Three minutes is a quick screening length. Vigilance drops more in longer sessions.
- **Timing accuracy.** Reaction times are measured to about 16 ms, which is fine for a prototype but not for lab-grade work.
- **Device differences.** Phones, mice and screens respond differently.
- **One defect type.** Only shrinkage is included.


## Background

Adapted from the Psychomotor Vigilance Task:

- Dinges, D. F., & Powell, J. W. (1985). Microcomputer analyses of performance on a portable, simple visual RT task during sustained operations. *Behavior Research Methods, Instruments, & Computers, 17*(6), 652–655.

## License

MIT

## Author

Maria Cynthia 
````
