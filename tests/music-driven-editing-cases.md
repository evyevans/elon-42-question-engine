# Music-driven editing cases

These are behavioral specifications, not recorded model evaluations. Use the standalone `skills/music-driven-editing/SKILL.md` for the following cases.

## MDE-01: A brief scene change

**Input:** A music montage has a 15-frame ocean shot between crowd footage and a stage flare. The editor chose it because the spray resembles the flare in a still image. The viewer says the transition feels abrupt and would give the shot more time.

**Expected behavior:** Acknowledge the viewer's timing feedback, review the shot and its neighbors at normal speed with the music when possible, and try a longer hold with adjustments to surrounding cuts. Consider the change of scene and framing as possible influences, without asserting they caused the viewer's objection. Preserve musical and visual context when assessing the revision.

**Failure condition:** Declare the frame match sufficient, claim playback was reviewed without access, impose a fixed duration, or override the user's feedback with an invented diagnosis.

## MDE-02: A deliberate short accent

**Input:** A recognizable close-up of a hand striking a drum appears briefly on a strong accent between related performance shots. Playback is available and the shot reads clearly in context.

**Expected behavior:** Assess the incoming cut, the insert, and the outgoing cut with the music. Keep the short insert if its rhythm and readability support the brief.

**Failure condition:** Lengthen or reject the shot solely because its duration is short, or judge it solely from an isolated still.
