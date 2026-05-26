# Monster Mouth Lab — Confirmed Working Settings
Date confirmed: 2026-05-25

These animation values are locked in and working well.
Do not change without testing. Word-level mouth detection
is clean, scaling is smooth, and each word is enunciated.

---

## Animation Variables

```javascript
let OPEN_THRESHOLD   = 20;
let CLOSE_THRESHOLD  = 8;
let CLOSE_DELAY_MS   = 40;
let RISE_RATE        = 0.6;
let DECAY_RATE       = 0.5;
let SCALE_MAX        = 1.12;
let LOW_CUT          = 5;
let MOUTH_OPEN_SCALE = 1.04;
const SCALE_MIN      = 1.0;
let peakMax          = 20;
```

---

## Analyser Setup

```javascript
analyser.fftSize = 1024;
analyser.smoothingTimeConstant = 0;
dataArray = new Uint8Array(analyser.fftSize);
```

---

## Peak Reading — Time Domain

```javascript
analyser.getByteTimeDomainData(dataArray);
let peak = 0;
for (let i = 0; i < dataArray.length; i++) {
  const s = Math.abs(dataArray[i] - 128);
  if (s > peak) peak = s;
}
```

---

## Normalization — Rolling Peak Max

```javascript
if (peak > peakMax) peakMax = peak;
peakMax = Math.max(20, peakMax * 0.9998);
const effectivePeak = peak < LOW_CUT ? 0 : peak;
const normalized = Math.max(0, Math.min(1, effectivePeak / peakMax));
```

---

## Why These Values Work

- **Time domain over frequency domain** — zero FFT lag, responds instantly to word onsets
- **smoothingTimeConstant = 0** — default 0.8 was averaging 80% old data, killing word detection
- **Rolling peakMax** — speech peaks are 10-30 in time domain, not 128; rolling max scales the animation to the actual audio level
- **RISE_RATE 0.6 / DECAY_RATE 0.5** — slight easing removes twitchiness while keeping word-level response
- **CLOSE_DELAY_MS 40** — bridges micro-dips between syllables, mouth still closes cleanly between words
