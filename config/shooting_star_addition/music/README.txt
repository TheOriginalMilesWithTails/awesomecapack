Your own music for The Shooting Star Addition: SA Series
========================================================

Put an Ogg Vorbis file (.ogg) here with one of these names and it plays in place of the addon's own music
(no restart needed: it is looked for each time a strike's music starts). Delete it to get ours back.

  luna.ogg        SA-02 Luna. Starts at the alarm; the moon hits 16.0 seconds into it.
  luna_epic.ogg   SA-02 Luna in Epic mode (G on Luna's card). Starts at the alarm; the hit is at 20.0 seconds.
  proxima.ogg     SA-04 Proxima. Starts as the gate opens; the flare hits 22.5 seconds into it.

So put your track's drop at that second (trim the start, or add silence before it). The addon keeps it in step with
the strike as it plays, and the remote's Speed slider speeds it up or slows it down with everything else.
It plays on Minecraft's Music volume, while Music (M) is on in the Stellar Remote's menu (H).

To turn any audio file into .ogg you can use Audacity (File > Export > Ogg Vorbis) or ffmpeg:
  ffmpeg -i "my song.mp3" -c:a libvorbis -q:a 5 luna.ogg
Only use music you have the right to use.
