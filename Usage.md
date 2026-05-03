<html><head></head><body><h1>Usage</h1>
<h2>Interface Overview</h2>
<p>Tunez3DS uses both screens of the 3DS:</p>
<ul>
<li><strong>Top screen</strong> — Now Playing view showing album art, track title, artist, progress bar, and playback status</li>
<li><strong>Bottom screen</strong> — File browser for navigating folders and selecting tracks</li>
</ul>
<h2>Controls</h2>

Button | Action
-- | --
D-Pad Up / Down | Navigate the file list
A | Open a folder / Play a track
X | Pause / Resume playback
Y | Stop playback
B | Go up one folder
START | Quit Tunez3DS


<h2>File Browser</h2>
<p>The bottom screen shows the contents of your current directory, starting at <code>sdmc:/Music</code>. Folders are shown in blue with a <code>/</code> prefix. Use D-Pad Up/Down to navigate and A to open a folder or play a track.</p>
<p>Long filenames scroll automatically after a short pause when selected.</p>
<p>A scrollbar appears on the right edge when there are more entries than fit on screen.</p>
<p>Pressing B to leave a folder will automatically re-select that folder when you return to the parent directory.</p>
<h2>Now Playing Screen</h2>
<p>When a track is playing, the top screen displays:</p>
<ul>
<li><strong>Album art</strong> — extracted from the MP3's embedded ID3 tags (JPEG or PNG). A placeholder box is shown if no art is found.</li>
<li><strong>Track title</strong> — from the ID3 <code>TIT2</code> tag, falling back to the filename if no tag is present</li>
<li><strong>Artist</strong> — from the ID3 <code>TPE1</code> tag</li>
<li><strong>Progress bar</strong> — shows playback position with current and total time (e.g. <code>1:23 / 3:45</code>)</li>
<li><strong>Playback status</strong> — shows <code>&gt; PLAYING</code> or <code>|| PAUSED</code></li>
</ul>
<h2>Supported Formats</h2>
<ul>
<li>MP3 (<code>.mp3</code>)</li>
</ul>
<h2>Music Folder Structure</h2>
<p>Tunez3DS starts at <code>sdmc:/Music</code> and supports any subfolder structure. For example:</p>
<pre><code>sdmc:/Music/
├── song.mp3
├── Artist Name/
│   ├── Album Name/
│   │   ├── 01 - Track.mp3
│   │   └── 02 - Track.mp3
</code></pre></body></html>