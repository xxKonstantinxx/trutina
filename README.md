# Trutina

**Reference A/B, loudness matched. For iPhone, iPad and Mac.**

Trutina (Latin for the balance a merchant weighs on) puts a finished song next to your mix so you can flip between them and hear where yours differs, without louder winning by default. Use it as an Audio Unit (AUv3) on your master, or on its own.

## Quick start

- **As a plugin:** put Trutina on the master of GarageBand, Logic, AUM, Loopy Pro, Cubasis or any AUv3 host. Tap **Add** to load a reference from Files. Tap **MIX / REF** to switch.
- **Standalone:** press **Play**. A demo mix plays and a demo master is already loaded, so you can try matching straight away. Choose **MIX** to use your microphone or one of your own songs as the mix.
- **Matching:** **Ref to Mix** plays the reference at your mix's loudness. **To Target** brings both to −14, −16, −18 or −23 LUFS. **Off** compares raw levels. **Ref Trim** nudges the reference by hand.
- **Meters:** short term (big number), integrated, momentary, true peak, the gain Trutina applies, and what you hear. The dot shows stereo correlation.
- **Spectrum:** your mix in black, the reference in orange. The strip below shows where the reference has more or less than your mix once the level difference is taken out.
- **Reference:** up to eight. Drag the two handles on the waveform to loop a section, tap to jump. **Loop** turns the loop region on or off. **Follow** (in a host) plays the reference only while the host is playing.
- **Monitor:** Stereo, Mono, Side, Left or Right, for whatever you are hearing.
- **Blind test:** Trutina hides which side is which; flip between X and Y, then say which is your mix.

## Support

Need help, found a bug, or have a feature request? Email **[konst.schuetz@gmail.com](mailto:konst.schuetz@gmail.com)** and I'll get back to you.

## FAQ

**How does it measure loudness?**
With the ITU-R BS.1770 method that streaming services and broadcasters use (K weighting, gated integrated loudness, 4 times oversampled true peak). It reads the EBU's own test signals exactly.

**Why is the reference quieter when I switch to it?**
Because it is matched to your mix. Finished masters are usually much louder than a mix in progress, and louder sounds better, so an unmatched comparison mostly tells you which is louder.

**Where are my references stored?**
Trutina copies each file into its own storage, so a project can always find it again. Removing a reference deletes the copy, never your original.

**Does it change my mix?**
No. Your mix passes through untouched unless you choose To Target or a monitor mode, which only affect what you hear while Trutina is on.

## Privacy

Trutina collects nothing. No accounts, no tracking, no analytics, no ads. Read the [Privacy Policy](PRIVACY.md).

---

© 2026 Konstantin Schütz · [Privacy Policy](PRIVACY.md) · [Press](press/)
