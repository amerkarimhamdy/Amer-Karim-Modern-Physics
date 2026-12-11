# Amer Karim - Modern Physics Calculator

The Thanawiya modern physics chapter as a working page: photon energy from a frequency or a wavelength,
the photoelectric effect with its threshold and stopping voltage, de Broglie wavelengths, and
radioactive decay with the half life. Every number on the page comes from `lib.js`, the file the test
suite runs.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Modern-Physics-Calculator/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Modern-Physics-Calculator

## The constants and formulas

```
h = 6.62607015e-34 J s     c = 299792458 m/s     eV = 1.602176634e-19 J     mₑ = 9.1093837e-31 kg
E = h f                    f = c / λ             E = h c / λ
KE max = h f − W           f₀ = W / h            stopping voltage = KE max (in volts)
λ = h / (m v)
N = N₀ (1/2)^(t/T)         T = t ln2 / ln(N₀/N)
```

## Worked examples the tests assert

- **500 nm light:** **2.4797 eV**, and its frequency is c/λ to 1e-12.
- **Twice the wavelength is half the energy**, exactly.
- **Photoelectric with f = 10¹⁵ Hz and W = 2.0 eV:** photon energy in eV, KE max = hf − W, the
  stopping voltage equal to the KE max in volts, and the threshold frequency W/h. Below the threshold
  the tool reports no emission and a stopping voltage of zero instead of a negative voltage.
- **An electron at 10⁶ m/s:** de Broglie wavelength about **0.73 nm**; a 145 g ball at 40 m/s is far
  below 1e-33 m, which is the point of the exercise.
- **Decay:** 100 units with a half life of 5 leaves **50** after 5, **25** after 10, **100** after 0,
  and **70.7** after 2.5.
- **Half life from counts:** 100 to 50 in 5 units, 100 to 25 in 10 units, and 80 to 10 in 15 units all
  give **5**.

## What the tests also check

- The four constants are the SI values to their stated precision.
- 200 seeded cases where doubling the frequency doubles the energy and halving the wavelength does the
  same, and 200 more where a decay curve's half life is recovered from its own counts.
- Refusals: a zero or negative frequency, wavelength, mass or half life, a negative time, a zero work
  function, and a "half life" asked for where nothing has decayed.

This repo needed no bug fix in the library: the suite passed against the shipped code once three of my
own expected numbers were corrected (I had rounded 2.4797 eV to 2.478 and used an absolute tolerance on
a number of order 10¹⁴).

## Tests

```bash
npm test          # node --test, 11 groups
```

## Layout

```
index.html   the page: one panel per topic
lib.js       the library (browser global ModernCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- Classical quantum mechanics for the school syllabus: no relativistic corrections, no energy levels
  beyond the photoelectric work function.
- Decay is the simple exponential with a constant half life; no chains, no equilibrium.
- de Broglie uses the non-relativistic momentum.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).