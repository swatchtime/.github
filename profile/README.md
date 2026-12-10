# Swatch Internet Time Revival

### Welcome! 👋

This site is a fan-made revival and is not affiliated with or endorsed by Swatch Group. 
<img src="../img/swatch-meridian.jpg" alt="Meridian in Biel, Switzerland" align="right" height="350">

Swatch Internet Time is a decimal time concept introduced by the Swatch corporation in 1998. It divides the day into 1,000 "beats" instead of hours, minutes, and seconds. Each beat is equivalent to 1 minute and 26.4 seconds. The day starts at midnight BMT (Biel Mean Time, UTC+1) with the number of beats at `000.00`. Twenty three hours and 59 minutes later, the day ends at `999.99` beats.  The photo shows the meridian for BMT which is located in Biel, Switzerland at the Swatch headquarters.

Beats are written with an @ sign in front of them. So, @567 is "567 beats". Beats can also be subdivided into a 100 centibeats and the time can be displayed as @567.78 for greater precision. After @567.99, the time changes to @568.00. 

We think Swatch Internet Time was a good idea that was ahead of it's time. Back in 1998, people were still using slow dial-up modems and web and mobile applications didn't exist. Smartphones didn't come along for another 9 years. There were no smart watches or tablets. Back then, people went home and connected to the Internet on their desktop computer. The Internet wasn't ready for Swatch Internet Time in 1998.

Now, people live on the Internet 24/7/365. The Internet is always on and you have access to it wherever you go on a variety of devices. Having a global time-keeping standard that doesn't change based on time zones or daylight savings time (and is the same in all locations) is still a great idea! We are creating a collection of apps and tools which display Swatch Internet Time on a variety of devices and platforms including: web sites, desktops, mobile devices, smart watches, smart TVs, and much more!

- About Swatch Internet Time: https://www.swatch.com/en-us/internet-time.html
- Wikipedia page: https://en.wikipedia.org/wiki/Swatch_Internet_Time

<br>

# Apps and Services:

### Live Clocks:

  - **Main Clock**: https://swatchtime.online  

  - **Basic Clock**: https://kendawson.online/free/swatch/

### Desktop Apps:

  - **Cinnamon Desklet** (Linux): https://github.com/swatchtime/cinnamon-desklet

### Webmasters:

  - **Embeddable Javascript clocks**: https://clocks.swatchtime.online/

  - **Embeddable clocks library**: https://www.npmjs.com/package/@swatchtime/clocks

### Developers:

  - **Code examples for beat calculation**: https://github.com/swatchtime/sample-code

  - **API endpoint**: https://api.swatchtime.online/api/v1/current  

  - **API demo**: https://demo.swatchtime.online
  
  - **OpenClaw Skill**: https://github.com/swatchtime/openclaw-time-skill

<br>

# Screenshots

(Click to see full-sized image)

<table align="center">
  <tr>
    <td>
      <a href="../img/screenshot5.png" target="_blank" rel="noopener noreferrer" title="Swatch Internet Time Main Clock"><img src="../img/screenshot5.png" width="240" alt="Main Clock"></a>
    </td>
    <td>
      <a href="../img/screenshot2.jpg" target="_blank" rel="noopener noreferrer" title="Swatch Internet Time Basic Clock"><img src="../img/screenshot2.jpg" width="240" alt="Basic Clock"></a>
    </td>
    <td>
      <a href="../img/screenshot1.png" target="_blank" rel="noopener noreferrer" title="Swatch Internet Time desklet for Linux"><img src="../img/screenshot1.png" width="240" alt="Desklet for Linux"></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="../img/screenshot3.png" target="_blank" rel="noopener noreferrer" title="Swatch Internet Time API"><img src="../img/screenshot3.png" width="240" alt="Swatch Internet Time API"></a>
    </td>
    <td>
      <a href="../img/screenshot4.png" target="_blank" rel="noopener noreferrer" title="Swatch Internet Time API demo site"><img src="../img/screenshot4.png" width="240" alt="API Demo"></a>
    </td>
    <td>
      <a href="../img/screenshot6.png" target="_blank" rel="noopener noreferrer" title="Swatch Internet Time Embeddable Web Clocks"><img src="../img/screenshot6.png" width="240" alt="Embeddable web clocks"></a>
    </td>
  </tr>
</table>

<br>

# Technical Information

- [Deployment runbook](https://github.com/swatchtime/.github/blob/main/docs/DEPLOYMENT.md)

<br>

### The Definition of Beats

Swatch Internet Time is expressed in "beats" (written as `@nnn`), where a day is divided into 1,000 equal parts.

Canonical definition used by this organization:

- Reference zone: Biel Mean Time (BMT) defined as a fixed offset of UTC+1 (no daylight-saving adjustments).
- One beat = 86.4 seconds (86.4 = 86400 / 1000).
- Beats run from `@000.00` at Biel midnight (00:00:00 UTC+1) through `@999.99` just before the next Biel midnight.

<br>

### Note on centibeat rounding

Implementations that display centibeats (two decimals) should take care to round then wrap, rather than wrapping then rounding. If you round a raw beat value like `999.995` directly it will display `1000.00` briefly; correct behavior is to round then normalize values >= 1000 back into range (e.g., subtract 1000) before formatting. Example:

```js
let rounded = Math.round(rawBeats * 100) / 100;
if (rounded >= 1000) rounded -= 1000;
const out = rounded.toFixed(2);
```
<br>

Computation (pseudocode):

Integer beats (display `@nnn`):

```js
// JavaScript-style pseudocode — integer beats
now = new Date()
utcSeconds = now.getUTCHours() * 3600 + now.getUTCMinutes() * 60 + now.getUTCSeconds()
// convert to Biel time (UTC+1) and wrap into 0..86399
bielSeconds = (utcSeconds + 3600) % 86400
beat = Math.floor(bielSeconds / 86.4) % 1000
display = `@${String(beat).padStart(3,'0')}`
```
<br>

Centibeats (display `@nnn.nn`) — safe rounding + wrap:

```js
// JavaScript-style pseudocode — centibeats (safe)
now = new Date()
utcSeconds = now.getUTCHours() * 3600 + now.getUTCMinutes() * 60 + now.getUTCSeconds()
// convert to Biel time (UTC+1) and wrap into 0..86399
bielSeconds = (utcSeconds + 3600) % 86400
rawBeats = bielSeconds / 86.4
rounded = Math.round(rawBeats * 100) / 100
if (rounded >= 1000) rounded -= 1000
display = '@' + rounded.toFixed(2)
```
<br>

Examples (UTC timestamps -> beats):

- `2025-01-01T00:00:00Z` -> Biel 01:00:00 -> `@041` (see note below)
- `2025-01-01T23:00:00Z` -> Biel 00:00:00 (next day) -> `@000`

<br>

#### Mathematical definition:

If you prefer a compact mathematical form, the canonical formula can be written as:<br>

![Beat calculation formula](../img/formula.png)

Plain-text version:

```
beats = floor(seconds_since_Biel_midnight (UTC+1) / 86.4) % 1000
```
<br>

#### Rationale / decision on DST:

Historically there is ambiguity about whether to follow local Biel civil time (which observes DST) or to treat Biel as a fixed UTC+1 reference. To maximise interoperability, predictability, and simplicity for implementers, this project uses Biel as a fixed UTC+1 reference and does not apply daylight-saving adjustments. That means beats are stable across the year and do not jump when DST would otherwise change local civil time.

 Note: small off-by-one differences may occur in example arithmetic if seconds are truncated or rounded differently. If you integrate with this organization's API or libraries, compute beats using the formula above so implementations are consistent.

<br>

## Sample Code

We maintain a companion repository with runnable, single-file examples in many languages that implement the canonical Swatch beat calculation (UTC+1, no DST). The repo is intended for developers who want copy-pasteable snippets and quick verification vectors.

- Repository: https://github.com/swatchtime/sample-code

The `sample-code` repo contains one-file examples (JavaScript, Python, Go, Rust, C, C++, C#, Java, PHP, Bash, PowerShell, Haskell, Ruby, Swift, Kotlin, Lua, Elixir, and more) and a README with test vectors and run instructions.

<br>

## Planned projects

Some apps and tools we plan to build and add to this organization:

- Android and iPhone apps
- Desktop applications on a variety of platforms
- Desktop gadgets/widgets/desklets for multiple platforms
- Smart watch (WearOS) app
- Smart TV apps
- Generic libraries to help others build Swatch Internet Time clocks

<br>

# Other Implementations and Resources

Here are some other projects which have added support for Swatch Internet Time. 

- [inet-time for Java](https://github.com/wrprice/inet-time) by [@wrprice](https://github.com/wrprice/)
- [Awesome Swatch Internet Time](https://github.com/wrprice/awesome-internettime) by [@wrprice](https://github.com/wrprice/)
  * A curated list of awesome Swatch Internet Time libraries, software and resources.


## Contributing

This is a work in progress. Contributions, issues, and ideas are welcome. Feel free to start a thread in our [Discussions forum](https://github.com/orgs/swatchtime/discussions) if you have any questions or comments. If you're a developer familiar with GitHub, open issues or create pull requests in the appropriate repository, and we'll triage them as needed.

If you are here to report a bug related to the Swatch Time Cinnamon Desklet (for Linux Mint) please create a new issue here: 
 - https://github.com/swatchtime/cinnamon-desklet/issues

<br>

## Contact Info

- GitHub: https://github.com/kendawson-online
- Email: <a href="mailto:admin@swatchtime.online" title="Send Email">admin@swatchtime.online</a>

<br><br><br>

## Disclaimer:

This fan site is an independent revival of Swatch Internet Time and is not affiliated with Swatch Group. Swatch® is a registered trademark of The Swatch Group LTD. You can visit the official Swatch web site here: <a href="https://www.swatch.com/en-us/" target="_blank" rel="noopener noreferrer">https://www.swatch.com/</a>
