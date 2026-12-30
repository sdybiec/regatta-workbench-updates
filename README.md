# Regatta Workbench updates

The update site of Regatta Workbench's programs, served by GitHub Pages. The programs read it themselves: choose **Check for Updates**, in the Tools menu of Results Manager and Media Hub and the Help menu of Timer Simulator, Live Capture and the Sprint Race Timer.

**[What is new on the test channel](TEST-NOTES.md)**

| Folder | Holds |
|---|---|
| `resultsmanager`, `mediahub`, `timersimulator`, `livecapture`, `sprintracetimer` | Each program's versions: `release` for everybody, `test` for those with **Get Test Versions** on |
| `files` | The files of all of them, each kept once |

The files are made by the build and put here by its `releng/updates/publish.sh`. Don't edit them by hand.
