DASHIQ 2.0 — DELIVERY INTELLIGENCE
Free installable web app for iPhone. No paid API, backend, or subscription.

INSTALL (free GitHub Pages hosting)
In repository Settings > Pages, select Deploy from a branch, main, / (root), then Save. Once published, open the URL in Safari on iPhone. Tap Share > Add to Home Screen > Open as Web App (if shown) > Add.

QUICK START
- Before dashing: set actual lifetime completed deliveries, mode, bike cost and target in Settings. Use the Lime pass calculator if helpful. Tap Prepare screenshot scanner online.
- While stationary: screenshot an offer, switch to DashIQ, tap Scan screenshot and select the image. Verify the extracted numbers against the original. Tap Confirm scanned figures. For ambiguous OCR amounts/distances, select the correct values or type them. Check order count and whether you need to ride back. Manual pay and km entry updates the decision instantly.
- Fast Pay favours short cycles; Balanced aims for consistent profit; Rush raises the target. Always judge safety first. Use only when stopped, and do not delay delivery to inflate active time.
- Start the shift clock in Shift. Once you accept an offer in DoorDash, tap Log accepted offer in DashIQ. After delivery, tap Complete in Shift to update completed earnings and lifetime delivery count. Export CSV before resetting if desired. The clock persists across app closures; pause at breaks.

OPTIONAL FAST PATH (not an installed Shortcut)
In Apple's Shortcuts app create a shortcut: Take Screenshot (or receive an image via share sheet) > Extract Text from Image > URL Encode the resulting text > Text: your hosted URL followed by #offer= and the encoded text > Open URLs. You can try assigning it to Back Tap. The app reads and removes the fragment. It is not sent to the hosting server in an HTTP request. iOS may open Safari rather than the standalone app. Test before using it on shift. The app does not monitor DoorDash or accept/decline for you.

LIMITATIONS
Screenshots are processed in browser memory with free Tesseract.js, whose code and language assets load from public CDNs. Manual entry works offline after the app shell has been cached; OCR may need internet. No screenshot, address or raw recognised text is saved to the shift log. No analytics. 
Scanner accuracy and speed depend on iPhone, image quality and internet on first load. OCR is not tested on an actual iPhone or with a real DoorDash screenshot in this build. Always verify figures, delivery count and destination. The app cannot infer all route details from an image.
Floor defaults are editable planning assumptions; verify current terms. The floor is a weekly scenario, not a per-order guarantee. Estimates before tax; excludes other expenses. Fast Pay count alone does not establish eligibility.
Local settings and numeric delivery logs are stored in the browser. They can be lost by clearing website data. No cloud syncing.

DASHIQ 3.0 — INTELLIGENCE UPDATE
The new Insights tab includes daily/weekly targets, measured restaurant waits, suburb return-distance history, learned travel speed, historical hourly/weekday earnings, a manually entered weekly minimum-pay estimator, a Lime pass tracker and archived shifts. End & archive keeps completed deliveries. Use Details on completed orders to correct actual pay and active time and optionally enter measured wait, ride time and return distance. Only enter business names and broad suburb labels, never customer information. Travel-speed learning is optional and needs five measured rides. Wait/return suggestions need three matching observations and are manually applied on the offer screen. Demand estimates use tracked online time and recorded completion time; not live demand. The existing #offer= Apple Shortcut still works. Optional voice output speaks the confirmed verdict. Vehicle selector is a label and learning filter; manually configure correct costs, speed and applicable minimum rate for the vehicle. Export all completed deliveries or a local JSON backup in Insights. JSON restore not yet implemented. Existing settings and current shift use the original storage keys. No paid service. Device/browser data is separate and can be cleared by iOS. Actual iPhone performance and the deployed UI have not yet been tested.
