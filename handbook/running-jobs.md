# 10. Running jobs and troubleshooting

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/running-jobs](https://afarco.com/docs/handbook/running-jobs)

> [!NOTE]
> **In this chapter**
>
> - First run: Start, then Pause and go step by step with Step; keep a hand near the emergency stop.
> - **Alert** mode stops and waits; **Defer** skips and reports at the end.
> - Look errors up in [Table 10.1](https://afarco.com/docs/handbook/running-jobs#tbl-10-1); check the Log tab when a message is unclear.

## 10.1 How OpenPnP runs a job

![Job run sequence: press Start, PreFlight checks, Fiducial Check of panels then boards, then repeat Plan, change nozzle tip if needed, Pick, Align with the bottom camera, Place, until no placements are left, then Finish. Errors in Pick, Align and Place are handled by Alert or Defer.](images/diagrams/dg07_en.png)

*Figure 10.1.* **The loop in the lower row runs until no placements are left.** Pause stops after the current step. Step runs exactly one step and stops. Stop ends the job and drops the part on the nozzle into the discard location. The “placed” status is kept, so when you continue, the machine only does what is left. The AFARCO machine has two nozzles, so each Plan cycle selects up to two placements: N1 and N2 both pick before passing over the bottom camera and placing. The job is ordered by part height (Job Order is PartHeight), so low parts are placed first.

## 10.2 The first run

> [!WARNING]
> **Safety**
>
> During the first run, always keep a hand near the machine’s emergency stop button. The Stop button in the software stops the job, but it does not replace the hardware emergency stop.

1. **Prepare**
   Home the machine, check that the board has `Check Fids?` ticked, and go through the checklist in [Appendix B](https://afarco.com/docs/handbook/pre-run-checklist).
2. **Press Start**
   Or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>. Let the machine finish the Fiducial Check step.
3. **Pause, then Step**
   Press Pause, then use Step to go through the first few components one step at a time: watch the pick, the bottom camera image and the placement.
4. **Continue automatically**
   Once you are confident, press Start (now Resume) to let the machine continue.
5. **The next board**
   Load a new board, choose `Job › Reset All Placed`, run Fiducial Check again if the board position may have shifted, then Start.

## 10.3 When the machine stops on an error

In **Alert** mode the job pauses and shows a message. Read it, fix the cause (for example adjust the feeder), then press Start to continue from where it stopped. In **Defer** mode the machine skips the failed placement and carries on. At the end of the job, review the placements whose Placed column is not ticked.

## 10.4 Common errors and fixes

**Table 10.1.** Common errors and how to fix them

| Symptom | Common cause | What to do |
|---|---|---|
| **Job does not run**, placements show Missing Feeder | The part has no enabled feeder. | Create or enable a feeder; check the feeder is assigned the correct part. |
| **Safe Z error** on the first pick | The part height is 0. | Enter a Height for the part. |
| **No compatible nozzle tip** | The package does not have Compatible ticked for the tip fitted on N1 or N2, or the Loaded? column does not match the tip actually fitted. | Packages tab › Nozzle Tips; check the tips fitted (section [6.3](https://afarco.com/docs/handbook/parts-and-packages#s-6-3)). |
| **Missed pick**, the nozzle does not pick up the part | Feeder Z too high; tip dirty or blocked; pick location off. | Lower the feeder Z by 0.1 mm at a time; clean the tip; move the camera to the pick location and re-centre it (Feeders tab). |
| **Part stays stuck** to the tip when placing | Board Z too high; dwell time when placing too short. | Recapture the board Z. If it still happens, ask whoever set up the machine to increase the nozzle’s Place Dwell Time. |
| **Bottom vision cannot find** the part | Lighting or exposure not suitable; recognition parameters do not suit the part. | Test Alignment, adjust the recognition sliders (section [8.4](https://afarco.com/docs/handbook/vision#s-8-4)). |
| **Fiducial Check fails** | Board origin far off; dirty marks; fiducial footprint with the wrong diameter. | Recapture the board origin; check the fiducial package. |
| **AF Feeder does not advance** when pressing Feed or when the job calls it | AD address differs from the number in OpenPnP; feeder is in its settings menu; loose RS485 cable; AF FEEDER driver not connected. | Look at the feeder’s LED display, return it to the main screen, check the cable, disable and re-enable the machine in OpenPnP. |
| **Two feeders advance** at the same time | Two feeders share the same address. | Set a new AD on one of them. |
| **Picks drift further off** after each feed | The St step on the feeder does not match the component spacing on the tape. | Reset St (2, 4, 8… mm). |
| **The cover does not peel in time** and parts are dragged along | PE too small, or Rt is 0 so the machine picks before the tape has stopped. | Increase PE; set Rt = 1. |
| `Unable to locate reference hole` | The strip feeder cannot see the tape holes. | Check the light, the direction of the strip, recapture the two reference holes. |
| **Feeder disables itself** during a job | The feeder failed to pick several times. With the machine’s current settings, 3 failures out of the last 6 picks make OpenPnP disable the feeder. | Fix the feeder, then tick Enabled again. |
| **All parts offset** in the same direction | Machine not homed; wrong board origin. | Home; recapture the board origin; run Fiducial Check. |

## 10.5 Issues & Solutions and the Log

![Issues & Solutions tab on the AFARCO machine: Find Issues & Solutions button, Milestone Advanced, a table of issues with Subject, Severity, Issue, Solution and State columns; the first row is ReferenceMachine with the issue that the machine must be enabled and homed; the lower part explains the fix and has Accept, Dismiss and Reopen buttons.](images/10-issues.png)

*Figure 10.2.* **Issues & Solutions tab.** ① `Find Issues & Solutions` re-checks the configuration. ② `Accept` applies the selected fix. On the first row, Accept will home the machine, so the machine will move.

**Issues & Solutions:** each row has a Subject (component), Severity, Issue, Solution and State. Select a row to read the explanation below; `Accept` applies the fix, `Dismiss` hides it, and the `i` button opens the help page. On the AFARCO machine most open rows are camera and nozzle calibration suggestions intended for whoever sets up the machine. Operators should ask that person before accepting any suggestion.

**Log:** the Log tab records everything OpenPnP does. When a job stops with an unclear message, open the Log and look for lines containing ERROR or WARNING around the time it stopped. For example, when a camera is unplugged the Log shows `No camera found with ID…`. When asking for help, include this part of the log.
