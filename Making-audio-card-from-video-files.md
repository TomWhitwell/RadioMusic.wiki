Maybe you happen to have a collection of video files that you'd like to extract audio from and roll your own SD card.  Maybe you sourced these videos from [archive.org](https://archive.org) or from, uh, another place...

In general, extracting and splitting useful audio can be a lot of work if done by hand.

User [breedx](https://github.com/breedx2) has created a utility which can help you do this: [the mtm_radio_extractilizer](https://github.com/breedx2/mtm_radio_extractilizer).

The [mtm_radio_extractilizer](https://github.com/breedx2/mtm_radio_extractilizer) will extract the audio from a collection of video files, remove quiet parts, normalize the remaining audio, split it into chunks of <N> minutes, and then spread the split audio across 16 directories.  The containing directory can then be copied to an SD card and used by the RadioMusic.