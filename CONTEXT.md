# osu! Timing Alignment

This context defines the language used to align an osu! beatmap's timing with
its audio.

## Language

**Beatmap**:
One playable difficulty represented by a selected `.osu` file and its
associated audio. It is the primary unit of analysis.
_Avoid_: Map file, difficulty file

**Beatmapset Context**:
The optional collection of sibling Beatmaps that share an audio source and can
be switched without starting a separate analysis.
_Avoid_: Analysis target, map folder

**Beat Grid**:
The sequence of expected beat positions produced by a beatmap's Timing Model.
_Avoid_: BPM grid, waveform grid

**Timing Model**:
The BPM values, timing points, and timing-section boundaries that determine a
beatmap's Beat Grid.
_Avoid_: BPM settings, offset settings

**Timing Correction**:
A single signed time displacement that aligns the Beat Grid with the musical
beats in the audio while leaving the BPM and timing structure unchanged.
_Avoid_: Offset, global offset

**Timing Structure Error**:
A mismatch that changes over time and therefore cannot be corrected by one
Timing Correction, such as an incorrect BPM or timing-section boundary.
_Avoid_: Offset drift

**Timing Model Correction**:
A change to BPM, timing points, or timing-section boundaries that repairs a
Timing Structure Error.
_Avoid_: BPM fix, timing point fix

**Manual Alignment**:
The primary workflow in which a user adjusts the Beat Grid while judging its
alignment against the audio.
_Avoid_: Manual mode

**Assisted Estimate**:
An on-demand proposal for Timing Corrections or Timing Model Corrections that
never changes the accepted Timing Model without explicit user action.
_Avoid_: Auto-fix, automatic mode

**Local Offset Recommendation**:
The required playback result that gives one representative adjustment without
modifying the Beatmap file. When timing error is nonuniform, the recommendation
is approximate, maximizes Playback Coverage, and is accompanied by its Residual
Timing Error. For osu!stable, it is expressed in whole milliseconds.
_Avoid_: Recommended offset, playback offset

**Residual Timing Error**:
The time-varying mismatch that remains after applying a Local Offset
Recommendation.
_Avoid_: Remaining offset, offset variance

**Gameplay Weight**:
The relative importance of a time span based on the presence and density of
HitObjects during active play.
_Avoid_: Section importance, audio weight

**Playback Coverage**:
The gameplay-weighted share of a Beatmap that falls within an accepted timing
error for a candidate local offset.
_Avoid_: Accuracy coverage, corrected percentage

**Authoring Edit**:
A persisted change to a Beatmap's Timing Model for beatmap creation work. It is
not used as a playback correction because it changes the Beatmap file identity.
_Avoid_: `.osu` fix, map patch
