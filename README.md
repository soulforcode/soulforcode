<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/scene-dark.svg">
  <img src="images/scene-light.svg" alt="Soul. I build small tools for playing with friends. Three floating islands: two friends connected to each other, a file jumping between two folders, and a machine drawing a jagged line." width="100%">
</picture>

Hi, I'm Soul, a computer programming student. When something annoys me while I play with friends or move files between two computers, I build a tool for it.

**Now:** getting [Nearlan](https://github.com/soulforcode/nearlan) from beta to 1.0.

## Projects

<a href="https://github.com/soulforcode/nearlan"><img src="images/nearlan.png" alt="Nearlan. Host Minecraft for your friends. No port forwarding, no account, free." width="100%"></a>

### [Nearlan](https://github.com/soulforcode/nearlan)

Open a room, send your friends the code and play together from your own PCs. Nearlan runs the Minecraft server, shows everyone on a live map and keeps the room's mods the same. If the host leaves, the server can move to a friend's PC.

[Download](https://github.com/soulforcode/nearlan/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9PKD8TLXG64R) · `Windows` `Electron` `JavaScript` `P2P`

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/soulforcode/farkal"><img src="images/farkal.png" alt="The FarkAl start page. It says: Download only what changed, not the whole folder."></a>
<h3><a href="https://github.com/soulforcode/farkal">FarkAl</a></h3>
Compares a folder on two computers and sends only the files that differ, straight from browser to browser.
<br><br>
<a href="https://soulforcode.github.io/farkal/">Try it</a> · <code>TypeScript</code> <code>WebRTC</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/soulforcode/regex-seismograph"><img src="images/regex-seismograph.png" alt="Regex Seismograph showing a pattern with exponential backtracking and the trace of what the engine reads."></a>
<h3><a href="https://github.com/soulforcode/regex-seismograph">Regex Seismograph</a></h3>
Finds regular expressions that can freeze a program, proves it with a real input, and draws what happens.
<br><br>
<a href="https://soulforcode.github.io/regex-seismograph/">Try it</a> · <code>TypeScript</code> <code>Automata</code>
</td>
</tr>
</table>

## Research notes

Things that took a while to figure out, written down with the measurements and sources.

| Note | What it's about |
| :-- | :-- |
| [**Nine characters, 766 reads**](notes/nine-characters-766-reads.md) | One small regex doubles its work with every letter. How to rewrite it. |
| [**The network adapter that sometimes won't start**](notes/wintun-code-31.md) | Wintun and Windows error code 31, and what we changed without knowing the exact cause. |
| [**Chrome hides DLLs from your folder**](notes/browsers-hide-dlls.md) | The folder picker skips files without telling anyone. What still works. |

<a href="notes/nine-characters-766-reads.md"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/trace-dark.svg">
  <img src="images/trace-light.svg" alt="A jagged line showing a regex engine going back and forth over nine characters, 766 times." width="100%">
</picture></a>

<sub>A regex engine reading nine characters 766 times.</sub>
