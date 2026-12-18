# AIVRA Public Preview — 80-second demo recording script

Record the existing public preview with the fictional Northstar/Meridian dataset. This is a manual recording guide; no video is included.

## Prepare

- Use a fresh browser profile and a 1920 × 1080 content viewport at 100% zoom. Record only the application; hide desktop notifications, bookmarks and other tabs.
- Ensure no private environment files, inherited provider credentials or founder-only activation settings can reach the preview process. If isolation is unavailable, stop before launching. Never show configuration files or credentials on screen.
- Use the existing production build and ordinary public-preview server. For example, in an already isolated environment: `npm start -- --hostname 127.0.0.1 --port 3142` (`npm.cmd` on Windows if required). Open `http://127.0.0.1:3142`. If no production build exists, follow the repository's approved setup procedure first.
- Start with the original synthetic session. If necessary, use **Reset demo session**, then **Confirm reset**. Keep the same browser tab throughout the recording.
- Use an existing screen recorder, such as Windows Snipping Tool screen recording where available. Select the application viewport and enable microphone narration if desired. Do not install recording software as part of this guide.

## Recording timeline

| Time | Screen and action | Suggested narration |
| --- | --- | --- |
| 0:00–0:12 | **Home**: hold on the Northstar/Meridian transaction overview and its counts. | “AIVRA brings a fictional M&A transaction into one workspace. This public preview starts with 30 applications, ten license positions and five transition services, without sign-in or AI configuration.” |
| 0:12–0:30 | **Data Mapper**: open the module, show the buyer inventory, switch to the target tab, then scroll slowly through a few records. | “Data Mapper gives teams a common view of buyer and target applications, including business function, vendor and annual cost. The preview also supports local CSV preparation and manual mapping.” |
| 0:30–0:44 | **License Optimizer**: show the read-only inventory and its quantities, usage and annual spend. Keep the **AI not enabled** notice visible briefly. | “License Optimizer brings software positions and spend together for discussion. These records are synthetic. AI findings and savings recommendations are not enabled in the public preview.” |
| 0:44–1:00 | **TSA Tracker**: show the inventory, select **Planned** in the status filter, then return to **All statuses**. Scroll to the CSV and JSON download controls. | “TSA Tracker keeps transition services, ownership, dates and source-reported status visible. Public tools support adding, editing, filtering and exporting synthetic TSA records.” |
| 1:00–1:20 | **Integration Health**: show application counts, then scroll to the TSA summary. Pause on the unavailable protected-result labels. | “Integration Health reflects available application and TSA inventory metrics. Protected analysis stays explicitly unavailable. Explore this preview with synthetic data; these observations are illustrative, not verified transaction KPIs.” |

## Finish

Stop recording at approximately 80 seconds and review the clip for readable text, smooth navigation and absence of private information. Save it locally for founder review; do not upload or publish it.

Stop the server with **Ctrl+C** before restoring any configuration relocated during preparation. Verify that configuration was restored without changing its contents or permissions. Close only the browser profile created for recording.

## Scope and limitations

Show only the five public modules. Do not activate AI, visit the founder-only launcher, fabricate results or imply that protected and planned capabilities are operational. Capturing this demo does not establish completion of DISC-11 validation.
