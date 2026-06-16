# Echoes of Another Dimension

### Challenge Description

> Moving forward, he encountered people who were supposed to be his friends — yet something was wrong.They spoke in a strange language… not words, but beeps.
Confused, he managed to record a short sequence of their conversation to aid his investigation, along with an image of the FST gate as it appeared in this new universe.


The challenge provides two files:

- **fst_threshold.jpg** — a seemingly normal JPEG image with nothing suspicious at first glance

- **ANOTHER_LANGUAGE!!!.wav** — a WAV audio file containing strange beeping sounds

### Step 1: Image Analysis

Upon inspecting the JPEG file, nothing obvious stands out visually. Given the file type, **steganography** immediately comes to mind. A common first tool for this is `steghide`:

`steghide extract -sf fst_threshold.jpg`

The command prompts for a passphrase. Trying an empty passphrase fails, meaning the data is protected.

### Step 2: Audio File Analysis

The next logical step is to analyze the WAV file. Listening carefully to the audio reveals a clear pattern:

- Short beeps → dots (`.`)

- Long beeps → dashes (`-`)

- Pauses → letter or word separators

This strongly indicates **Morse code**.

### Step 3: Decoding the Morse Code

Using an online Morse audio decoder:

[https://morsecode.world/international/decoder/audio-decoder-adaptive.html](https://morsecode.world/international/decoder/audio-decoder-adaptive.html)

The decoded message reveals the passphrase:

`FST BEYOND DIMENSION`

### Step 4: Extracting the Hidden Data

Using this passphrase with `steghide` successfully extracts a file named `flag.txt`. Displaying its contents gives the final flag:

`CyberQuest{new_d1m3ns10n_d1ff3r3nt_l4ngu4g3}`


