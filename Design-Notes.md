Design Notes

This page explains the main design choices in WebRotator. It covers why the app uses a controlled window instead of an iframe, how the timer works, and how the configuration tag in the footer is computed.

Why a controlled window instead of an iframe

Many news and corporate sites send headers or content security policies that prevent embedding. Examples include X-Frame-Options: DENY or SAMEORIGIN and a frame-ancestors directive. An iframe would fail for those pages. A single controlled window avoids that limitation because the browser simply navigates the window to each target URL. You also get a full native tab or window which is better for signage and kiosks. Reusing one named window keeps the experience tidy and avoids opening a new tab for each site.

Window lifecycle

On Start, the code opens a window named rotatorWindow. If the window already exists, it is reused. The app navigates that window by assigning win.location.href = urls[idx]. Stop closes the window and resets the UI. Next and Previous change the index and navigate immediately. Optionally, the last index is stored in local storage so the playlist position is restored on reload.

Timer model and progress bar

The timer uses a short interval for smooth updates and computes elapsed time with high precision.

let timer = null;
let startTs = 0;
let msPeriod = /* from input or default */;
function navigateToCurrent() {
  win.location.href = urls[idx];
  startTs = performance.now();
  progress.style.width = '0%';
}
function tick() {
  const elapsed = performance.now() - startTs;
  const pct = Math.min(100, Math.max(0, (elapsed / msPeriod) * 100));
  progress.style.width = pct.toFixed(2) + '%';
  if (elapsed >= msPeriod) { idx = nextIndex(); navigateToCurrent(); }
}
timer = setInterval(tick, 100);

performance.now() is used for stable timing. Pause clears the interval. Resume sets a fresh startTs and restarts the interval. Some browsers throttle background tabs, so the page works best when kept in the foreground.

Popup requirement

Modern browsers require a user gesture to open a new window. That is why the app opens the controlled window on the Start button click. If nothing appears, allow popups for this page and click Start again.

Configuration tag in the footer

The footer shows a version label that combines the base code version with a short signature of the playlist and the interval. The signature changes automatically when either the list or the interval changes. It is not a security feature. It is a compact fingerprint so you can confirm what configuration is live.

// Base version for code changes
$baseVersion = '1.15';

// Material that defines the running configuration
$cfgMaterial = [
  'urls'       => array_values($urls),     // order matters
  'intervalMs' => (int)$intervalMs,
];

// Short, stable fingerprint
$cfgHash = substr(sha1(json_encode($cfgMaterial, JSON_UNESCAPED_SLASHES)), 0, 8);

// Final label shown in the footer
$versionTag = $baseVersion . ' • cfg ' . $cfgHash;

Notes. array_values ensures a canonical order. JSON_UNESCAPED_SLASHES keeps a stable payload. Eight characters are enough to detect changes without cluttering the UI.

Logo handling

The script detects a logo in the same folder as the PHP file. A PNG is preferred for transparency. A JPEG is used if a PNG is not present. The image is wrapped with a link to https://Ramrattan.com and opens in a new window.

$logoFile = null;
if (file_exists(__DIR__ . '/RamrattanLogo.png')) {
  $logoFile = 'RamrattanLogo.png';
} elseif (file_exists(__DIR__ . '/RamrattanLogo.jpg')) {
  $logoFile = 'RamrattanLogo.jpg';
}
if ($logoFile) {
  echo '<a href="https://Ramrattan.com" target="_blank" rel="noopener">'
     . '<img src="' . htmlspecialchars($logoFile, ENT_QUOTES) . '?v=' . $cfgHash . '" alt="Ramrattan logo">'
     . '</a>';
}

Security and privacy notes

The page does not store data on the server. In the browser, it stores only the last index when the remember option is enabled. Output that reflects server variables is escaped with htmlspecialchars to protect the markup. The controlled window navigates to third party sites and those sites set their own cookies and policies. No scripting bridge exists from the target page back into the controller.

Extensibility ideas

Shuffle mode. Build a shuffled index array at Start and step through it.

Per site durations. Replace a single interval with an array of durations keyed by index.

DNS prefetch. You can add <link rel="dns-prefetch" href="https://example.com"> entries to hint names the browser should resolve early.

That is the core design. Keep it simple, keep it reliable, and keep everything in one file so updates are easy to deploy.
