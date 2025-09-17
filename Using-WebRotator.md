# Using WebRotator

This page shows how to run a rotation, what each control does, and a few tips for smooth operation.  WebRotator opens one controlled browser window and navigates that window through the playlist on a timer.  It loops until you stop it.

## Quick start

1. Open the page in your browser.  
2. Set the **Interval** in milliseconds.  The default is ten thousand.  
3. Leave **Loop forever** on, unless you want a single pass.  
4. Optionally check **Remember last index** so your place is restored after a reload.  
5. Click **Start**.  If nothing opens, allow popups for this page, then click **Start** again.

## The controls

**Start**  
Opens or reuses the controlled window and begins the timer.  The window is named `rotatorWindow` so it is reused on every run.

**Pause**  
Freezes the timer.  The controlled window stays on the current site.

**Resume**  
Continues the timer from the start of the current interval.  Use this after changing the Interval to apply the new value.

**Next**  
Jumps immediately to the next site.  The timer restarts for the new site.

**Prev**  
Jumps immediately to the previous site.  The timer restarts for the new site.

**Stop**  
Stops the timer and closes the controlled window.  The progress bar resets to zero.

**Interval**  
Duration in milliseconds for each site.  Changing the number while running takes effect the next time you click **Resume** or **Start**.

**Loop forever**  
When enabled, the index wraps to the start after the last site.  You can toggle this at any time.

**Remember last index**  
When enabled, the current index is saved in the browser and restored on the next visit.

## Status and playlist

* **Current index** shows the numeric index of the site being shown.  
* **Now showing** displays the current URL.  
* The **progress bar** fills as the interval elapses and the time at the right shows seconds remaining.  
* The **Playlist** lists every site with the current item labeled.  Clicking a playlist link opens that site in a normal browser tab.  Use **Start** to run the controlled rotation.

## Working with popup blockers

Browsers require a user action to open a new window.  Always begin by clicking **Start**.  If the controlled window does not open, allow popups for this page and click **Start** again.

## Tips for reliable rotations

* Keep this page in the foreground during long runs.  Some browsers throttle background tabs which can slow timers.  
* Use a stable network connection for signage or kiosk scenarios.  
* If a site redirects to a sign in page, the controlled window will follow that site’s rules.  You may need to sign in once in that window.  

## What is stored

When **Remember last index** is enabled, the page stores one key in local storage named `url_rotator_idx`.  No other data is stored by WebRotator.

## Troubleshooting

**Nothing happens when I click Start**  
Allow popups for this page, then click **Start** again.

**The window opens but does not advance**  
Check that the **Interval** is set to a positive number.  Click **Resume** to apply any change.

**I changed the Interval but the timing did not change**  
Press **Resume** or **Start** to apply the new value.

**The rotation jumps to the beginning**  
When **Loop forever** is on, reaching the end of the playlist wraps to index zero by design.  Turn it off for a single pass.

**The playlist link took over my tab**  
Playlist links are for manual browsing and open in the current tab by default.  Use **Start** to run the separate controlled window.

## Keyboard notes

There are no global keyboard shortcuts.  Use the buttons for precise control.  Your browser may support access keys or extensions if you prefer keyboard control.

## Closing note

WebRotator is designed to stay simple and dependable.  One page controls one window, and the timer does the rest.  If you have a use case that needs a new control, add an issue in the repository and describe the workflow you want to support.
