# YTMS Music

The page that keeps YouTube Music playing in the background on the PS5, for [YTMS](https://github.com/MounirHero/YTMS).

On firmware 5.00 and newer the console has a system music service that plays music while you're on the Home screen
or in a game, with the music card in the control center. When you press **Play in the background** in YTMS's YouTube
Music player, YTMS hands the song, the position and the queue to a small companion app (YTMB00000, installed by YTMS
itself) and closes. The music service then loads this page, which carries on from there with YouTube's own
embeddable player.

There is nothing to install from here: YTMS does it. On firmware below 5.00 the button tells you it isn't available.
