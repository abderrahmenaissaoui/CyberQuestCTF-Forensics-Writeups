# Paths to the Truth

### Challenge Description

> After a deep investigation, he realized that in this universe, secondary information often leads to the primary truth — hidden where few would think to look.

### Challenge Overview

The challenge provides a **password-protected ZIP file**.

The goal is to retrieve the flag by uncovering hidden information through multiple steps.

---

### Step 1: Cracking the ZIP Password

The ZIP file cannot be extracted directly, indicating it is password-protected.

Given the context of the challenge, a **dictionary-based brute force** using `rockyou.txt` is appropriate.

We use `fcrackzip` to brute-force the password:

`fcrackzip -v -u -D -p /usr/share/wordlists/rockyou.txt challenge.zip`

Once the correct password is found, the ZIP file can be successfully extracted (using unzip command).

---

### Step 2: Inspecting the Image Metadata

After extraction, an image file is obtained.

Since nothing suspicious appears visually, we inspect its metadata using `exiftool`:

`exiftool image.png`

In the **Comment** field, we find a reversed URL:

`sFKvnMaV/moc.nibetsap//:sptth`

---

### 🔁 Step 3: Reversing the URL

Reversing the string reveals a valid Pastebin link:

`https://pastebin.com/VaMnvKFs`

Visiting this URL leads directly to the flag.

---

### 🏁 Flag

`CyberQuest{pass_cr4ck_4nd_m3t4data}`

