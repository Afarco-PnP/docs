# Part F — Start the job

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job/run-job](https://afarco.com/docs/first-job/run-job)

> [!NOTE]
> **In this part**
>
> - [F1. Final check before you start](https://afarco.com/docs/first-job/run-job#f1)
> - [F2. Start and step through the first parts](https://afarco.com/docs/first-job/run-job#f2)
> - [F3. Run all parts and check the result](https://afarco.com/docs/first-job/run-job#f3)
> - [F4. Run the job again](https://afarco.com/docs/first-job/run-job#f4)

> [!TIP]
> **Good result**
>
> Test Alignment passed for both 0603 and 0805 ([E4](https://afarco.com/docs/first-job/af-feeders#e4)): the machine is ready. Start the job and watch the first parts closely.

## F1. Final check before you start

- [ ] Board on the bed, double-sided tape applied, the 4 fiducials uncovered ([Part A](https://afarco.com/docs/first-job/prepare-hardware)).
- [ ] Job open: only the 4 fiducials and the 32 resistors enabled, **Check Fids** ticked ([B4](https://afarco.com/docs/first-job/create-job#b4), [C5](https://afarco.com/docs/first-job/locate-board#c5)).
- [ ] Feeder 1 = 0603 and feeder 2 = 0805 loaded, pick locations taught and tested ([E3](https://afarco.com/docs/first-job/af-feeders#e3), [E4](https://afarco.com/docs/first-job/af-feeders#e4)).
- [ ] Nozzle N1 with tip N065, calibrated ([D2](https://afarco.com/docs/first-job/parts-and-nozzle#d2)–[D4](https://afarco.com/docs/first-job/parts-and-nozzle#d4)).
- [ ] Machine homed. Always home before a job: the motors lose position when they sit idle.

## F2. Start and step through the first parts

1. In the **Job** tab, click **Start** (picture [C3](https://afarco.com/docs/first-job/locate-board#c3), item 1). OpenPnP first runs the fiducial check: the camera visits the 4 fiducials.
2. When the fiducial check has finished, click **Pause**.
3. Click **Step**. Each step feeds one part, picks it with N1, checks it over the bottom camera and places it on the tape.
4. Step through the first 3–5 parts and check each one with the top camera before you go on.

If a part is picked badly, remove it from the nozzle with **Discard** in the **Special** tab of Machine Controls.

![OpenPnP screenshot: Special](images/s23-special.png)

## F3. Run all parts and check the result

1. When the first parts are placed correctly, click **Start** and let the job run all 32 parts.
2. Check every part with the top camera or a magnifier:
   - each part is centred on its footprint;
   - the 45° parts sit exactly on the diagonal;
   - no part is missing, tilted or standing on end.

> [!TIP]
> **Good result**
>
> All 32 parts placed correctly: your AFARCO PnP is ready for your own boards.

## F4. Run the job again

1. Remove the placed parts, or put in a new board with fresh tape.
2. Choose **Job > Reset All Placed** so that OpenPnP places every part again.
3. Home the machine and click **Start**.
