<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/trace-dark.svg">
  <img src="images/trace-light.svg" alt="A jagged line showing a regex engine going back and forth over nine characters, 766 times." width="100%">
</picture>

<sub>A regex engine reading nine characters 766 times. <a href="notes/nine-characters-766-reads.md">Why it does that</a></sub>

## Soul

Computer programming student. I build small tools for things that annoy me, mostly around playing games with friends and moving files between two computers.

**Now:** getting [Nearlan](https://github.com/soulforcode/nearlan) from beta to 1.0.

---

### Projects

<a href="https://github.com/soulforcode/nearlan"><img src="images/nearlan.png" alt="A Nearlan room with three people, a map of their connections and the chat" width="100%"></a>

**[Nearlan](https://github.com/soulforcode/nearlan)** · [Website](https://soulforcode.github.io/nearlan/) · [Microsoft Store](https://apps.microsoft.com/detail/9PKD8TLXG64R)<br>
Play LAN games with friends who are far away. One person opens a room, the others join with a code, and nobody touches their router. For Minecraft Java it also runs the server, and moves it to another player's PC when the host leaves. Windows, beta.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://soulforcode.github.io/farkal/"><img src="images/farkal.png" alt="The FarkAl start page"></a>
<br><b><a href="https://github.com/soulforcode/farkal">FarkAl</a></b> · <a href="https://soulforcode.github.io/farkal/">Try it</a><br>
Compares a folder on two computers and sends only the files that differ, straight from browser to browser.
</td>
<td width="50%" valign="top">
<a href="https://soulforcode.github.io/regex-seismograph/"><img src="images/regex-seismograph.png" alt="Regex Seismograph drawing the trace of a dangerous pattern"></a>
<br><b><a href="https://github.com/soulforcode/regex-seismograph">Regex Seismograph</a></b> · <a href="https://soulforcode.github.io/regex-seismograph/">Try it</a><br>
Finds regular expressions that can freeze a program, proves it with a real input, and draws what happens.
</td>
</tr>
</table>

### Research notes

Things that took a while to figure out while building these, written down with the measurements and sources.

- [**Nine characters, 766 reads**](notes/nine-characters-766-reads.md): how one small regex doubles its work with every letter, and how to rewrite it
- [**The network adapter that sometimes won't start**](notes/wintun-code-31.md): Wintun, Windows error code 31, and what we changed without knowing the exact cause
- [**Chrome hides DLLs from your folder**](notes/browsers-hide-dlls.md): the folder picker skips files without telling anyone, and what still works

### Built with

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript" title="JavaScript" height="30">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" height="30">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" title="Node.js" height="30">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/electron/5FA8B8" alt="Electron" title="Electron" height="30">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" alt="Vite" title="Vite" height="30">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" alt="HTML" title="HTML" height="30">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" alt="CSS" title="CSS" height="30">
</p>
