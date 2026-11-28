# 4.0.7 release checks

**4.0.7 = the 2026 charts (#32) and the earlier 4.0.7 alphas, plus the set-up corrections below and set-ups without a player roster (#49).**

## Set-up corrections (a07)
Applied by editing the eight saves in place, copying the new piece from a fresh unit of the right type so its state matches. Everything else in each save is unchanged, and no roster lines were added.

| Scenario | Save | Change |
|---|---|---|
| EPIC02 Vimeiro | EP602 Vimeiro 21 August 1808 | British Line Infantry added at 19,2 |
| EPIC03 Eggmuhl | EP603 Eggmuhl 22 April 1809 | French Light Infantry at 5,8 (was Line) |
| EPIC14 Heilsberg | EpicHeilsberg | French Guard Horse Artillery at 19,11 (was Guard Foot Artillery) |
| EPIC16 Medellín | EpicMedellin | French Heavy Cavalry at 3,8 (was Light Cavalry) |
| EPIC19 Toulouse | EpicToulouse | Portuguese Foot Artillery at 16,1 (was Spanish); Fieldworks 3 added at 11,6 (NW NE E, facing 4) |
| EPIC20 Ligny | EpicLigny | Leader Jürgass (was Jügass) |
| GB04 Talavera | GBTalavera | British Light Infantry at 13,1 (was Line) |
| GB08 Möckern | GBMockern | Leaders Lagrange and Olsufyev (were Legrange and Olsuvier) |
| EPIC10 Möckern | EP610 - Mockern | Leader Olsufiev respelled Olsufyev to match GB08 |

EPIC10 Möckern keeps the Tower at 5,7 and EPIC22 Wavre keeps Hobe: both were already right in v4.

## Checked headless (Vassal 3.7.30, module built from `dist/`)
- All eight edited saves load; the only chat message is the existing Bad Data line for the "Set Name for side" key, which the unedited EP602 save shows as well.
- Vimeiro: 417 to 419 pieces (the unit and its stack). The unit at 19,2 reads British Line Infantry, strength 4, Allies.
- Toulouse: Fieldworks 3 sits at 11,6 with the French Line Infantry, the leader and the red highlight.
- Talavera: British Light Infantry, strength 5, at 13,1. Heilsberg: French Guard Horse Artillery, strength 3. Eggmuhl: French Light Infantry. Medellín: French Heavy Cavalry.
- Ligny and Möckern: leaders read Jürgass, Lagrange and Olsufyev.
- Refresh (all options) on Vimeiro, Toulouse, Talavera and Heilsberg: every piece stays at the same position, none appears or disappears.

## By hand
1. File > New Game > EPIC19 Toulouse: Field Works at 11,6 on the three sides NW, NE and E.
2. File > New Game > GB04 Talavera: the British unit at 13,1 is Light Infantry.
3. Player Aids: the 2026 Army Reference Cards, Combat Tables and Terrain charts (4.0.7 charts, #32).
4. Player Aids > Combat Tables: Note 5 reads "Rifle Light, Grenzer, Cossack, and militia type units do not hit on sabers in melee except vs a lone leader." in two lines, with Note 4 above and Note 6 below unchanged (#48).
