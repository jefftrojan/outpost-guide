# Outpost for Jira

[Watch the live Jira demo](https://youtu.be/xHK_S0s0qFw) · [Privacy](privacy.md) · [Support](https://github.com/jefftrojan/outpost-guide/issues)

A ramp closes at seven. Bridge bearings are due at 7:14. How does rain change which crew you call first?

## Install

Use the installation link in the Codegeist entry as a Jira Cloud site admin. Select Jira and a test site with Rovo enabled. Review app storage and Jira read and write permissions, then install. Open **Apps → Outpost** and authorize when prompted. No additional keys or external accounts are needed.

## Reproduce the demo

1. Choose **Northern Bypass → Roads** and close East ramp. Open **Crews**. The bridge delivery now arrives at 7:22.
2. Once the map syncs, select **Ask Scout**. In Outpost Scout, ask “Which crew should I call first and why?” If needed, open Ask Rovo and select Outpost Scout manually.
3. Turn on **Rain**. Wait for sync and ask “What changed on my current map?” in the same chat. Check the revision and arrival times against the map. The bridge delivery now arrives at 7:35, 21 minutes late. Scout’s wording can vary.
4. Open **Field report → Create Jira task**. Choose a test project with Create permission and a standard Task type accepting summary and description without extra required fields. Review before confirming. Confirmation writes a real simulation task. Open it to check the evidence. For a read-only trial, export text instead.

## Two more experiments

Choose **OUTPOST** in the header to change sites.

- **Wildpass** — Try the proposed road, add a crossing, then compare seasons. In Cameras, ask Scout why 21 detections dropping to three might be misleading when the camera ran just one day.
- **Echo Basin** — Take Meander offline, restore it, enable Wind and try Find better coverage. Ask Scout which river samples remain uncovered.

These are fictional training scenarios. Check the map calculations directly before using any generated explanation. The app does not provide real-world routing or safety advice.
