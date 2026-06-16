# Paths to the Truth

### Challenge Description

> Our friend discovered a strange fact about this planet: they fasted from dusk to sunrise, yet this didn’t stop them from enjoying the Ramadan Trio at breakfast!

### Challenge Overview

The challenge provides a set of three images representing the "Ramadan Trio": `brika`, `chorba`, and `slata_mechweya`. As the name implies, the flag is split into three separate parts, each hidden inside one of the images using different steganography techniques. 

The goal is to analyze each image with the appropriate forensic tool, extract the fragments, and combine them to reconstruct the full flag.

---

### Step 1: Extracting Part 1 from the First Image (brika)

The first image, `brika`, contains the beginning of the flag hidden within its least significant bits (LSB). 

We use `zsteg`, a tool specifically designed to detect and extract hidden data in PNG and BMP images:

```bash
zsteg brika.png
```

From the output, we successfully extract the first fragment:
`CyberQuest{r4ma`

---

### Step 2: Extracting Part 2 from the Second Image (chorba)

The second image, `chorba`, uses a different steganography method that embeds data using a passphrase or specific hiding algorithms.

We use `steghide` to extract the embedded secret payload:

```bash
steghide extract -sf chorba.jpg
```

This extracts the second fragment of the flag:
`d4n_kar`

---

### Step 3: Extracting Part 3 from the Third Image (slata_mechweya)

The third image, `slata_mechweya`, contains plaintext data embedded directly into the file's binary structure without complex encryption.

We can quickly isolate this data by dumping the printable strings of the file and filtering for the closing format of the flag using `strings` and `grep`:

```bash
strings slata_mechweya.png | grep "}"
```

This reveals the final fragment:
`eeem!!!}`

---

### 🏁 Flag

By concatenating the three extracted parts in order (`CyberQuest{r4ma` + `d4n_kar` + `eeem!!!}`), we arrive at the complete flag:

`CyberQuest{r4mad4n_kareeem!!!}`
"""
