# How this started

It all started because I was looking for a good Homer Simpson voice for my Piper + Home Assistant setup.

There isn't a lot of documentation on how to create high-quality custom Piper voices. My first attempts used audio from an audiobook, but no matter what I tried, I could never completely get rid of the robotic sound.

Then I discovered Simoniz0r's GitHub repository and heard an incredibly clean Eminem voice. That was the moment I realized this level of quality was actually possible. After looking into his workflow, I saw he was using F5-TTS together with TextyMcSpeechy, so I started experimenting with those tools myself.

My results improved significantly, but I still wasn't completely satisfied. So I kept refining the process, experimenting with different datasets, preprocessing techniques, and training methods until I consistently achieved the quality I was aiming for.

# The goal

From what I've seen in the Piper community so far, I can confidently say these voices are among the best custom Piper voices currently available.

My workflow is simple:

1. Learn the target voice with F5-TTS.
1. If F5-TTS struggles with a particular voice, use Voicebox instead.
1. Generate around 200–300 Harvard sentences for natural, general speech.
1. Add a collection of iconic catchphrases, emotional lines, and character-specific expressions.
1. Use this dataset to train a Piper voice.

The result is a voice that sounds natural during everyday speech while still being able to reproduce the character's most iconic moments.

Homer's "D'oh!" and "Woohoo!" were the original reason I started adding these iconic clips. Once I saw how well it worked, I ended up doing the same for nearly every character voice I created.