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

## Rebuild (a09 to a11): Battle Notes set-ups, GG03 note, combined chart
| Item | Change |
|---|---|
| GB07 Salamanca (GBSalamanca) | British Center command 4, tactician 5 (were 3, 4) |
| GB09 Orthez (GBOrthez) | gVBtarget 17 (was 18); French command 4 (was 6); Napoleon option off |
| GB04 Talavera (GBTalavera) | gVBtarget 17 (was 16) |
| GB08 Möckern (GBMockern) | Mother Russia Left 2, Center and Right none (were 6, 2, none); Iron Will Left none, Center and Right 2 (were 2 each) |
| GG03 Waterloo (GG03-EPIC-Waterloo) | "The Prussians can retreat toward the right of the map if they want." removed from both notes blocks (#21) |
| Terrain charts | HillLoSPA.jpg and FieldWorksPA.jpg replaced by FieldWorksLoSPA.jpg (1274 x 1650, US Letter at 150 dpi); one tab "Field Works & Line of Sight Illustrations" |

Checked headless (Vassal 3.7.30, module built from the rebuilt `dist/`): the module loads as 4.0.7; the five saves load; the global properties read as above (Salamanca centre 4/5, Orthez 17 banners / 4 cards / Napoleon false, Talavera 17, Möckern MR Left 2 and IW Left none). The only chat message is the existing Bad Data line for the "Set Name for side" key.

By hand: Charts > Reference Sheet > Terrain shows page 1, page 2 and Field Works & Line of Sight Illustrations (the old two diagram tabs are gone); new GB08 Möckern game gives the Allied Left 2 Mother Russia dice.

a12: the chart title is set in TeX Gyre Bonum Bold (31.75 px, matching the other chart titles); Leaders of Honor Olsufiev respelled Olsufyev (piece name and slot name; the portrait file name is unchanged). Rebuilt module checksum 13426503; loads as 4.0.7 headless and the Möckern save reads Mother Russia Left 2.

a13: Spanish, Spanish Late War and Portuguese Army Reference Cards: Blocks per Unit redrawn in one column (as the French and British 2026 cards). Images Spanish-PortuguesePA.jpg, Spanish-PortuguesePA-LWV.jpg, PortuguesePA.jpg. Rebuilt module checksum 92f3742f. By hand: Charts > Army Reference Cards > Spanish (and Late War variant) and Portuguese: Line, Light, Grenadier and Militia blocks in one column; Spanish Light Infantry two across the top then three.

## Initiative Roll chart (a14)
- Player Aids › Special Rules › Epic & Grand Battles Rules: scroll to the end. The Initiative Roll box shows the five CCN die faces (infantry blue, cavalry yellow, artillery red, flag and saber white on black) and, under it, two white ? tiles for "Two of the same symbol". The rest of the chart is unchanged.

## Special Rules chart size and Orthez (a14)
- Player Aids › Special Rules (all tabs, and Grand Battles 1st/2nd Edition): each chart opens at the same size as the Army Reference Cards, with zoom buttons; no horizontal scrollbar in the Charts window.
- GB09 Orthez: new game. Scenario Options French Command Cards 4, Napoleon off; the French commander on the board shows 4 and the Allies 6. GB07 Salamanca: British Center corps shows 4.
