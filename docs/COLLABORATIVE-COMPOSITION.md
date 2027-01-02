# Collaborative composition

**Working draft.** We're exploring how musicians could use Git to work on the same Osso song at different times. The examples below are proposals. Edit them in place as we learn what works.

## The first listening test

Two people start with the same song. You rewrite the bass in the chorus. I add a drum fill and turn up the piano reverb. You've also turned the reverb down.

Can you find my fill, hear it against your new bass, keep both parts and dial in a reverb level neither of us picked? Can you do it without leaving Osso or learning Git?

That's the experience to judge the design by. It should also work alone, when you want to hear yesterday's bassline against today's mix.

## Compare

The reference is Perforce's visual diff and merge tool, P4Merge. Borrow the way it lines up related changes, lets you step through them and gives you an editable result.

Start with two saved songs. Show their arrangements on a shared bar ruler. **Previous change** and **Next change** move the selection and loop to the passage in question. Each change gets a plain-language description a screen reader can announce, such as “Drums, bar 24, two hits added.” Use shapes and labels alongside colour.

Open a change where you'd normally edit it.

- In the piano roll, outline removed notes and fill in additions. When a move is clear, leave a ghost at the old pitch and time. Show velocity changes below.
- In the rack, put the old and new values beside the same knob. Let the player hear the change in the mix.
- For a recording, distinguish trimming a clip from replacing its source. Let the player listen to either take.

**Listen in context.** Loop the chorus and switch versions at the same beat. Keep the full mix audible by default. Offer a way to isolate the changed tracks. If one version has an extra verse or a different tempo, show what will play next before switching. We still need to decide how to align those cases.

## Combine

When both versions share a known starting point, use it to explain who changed what. Here's the listening test as a three-way merge.

| Change | Yours | Shared start | Theirs | Editable result |
| --- | --- | --- | --- | --- |
| Chorus bass | New line | Original | Original | New line |
| Drum fill at bar 24 | None | None | Two hits | Two hits |
| Piano reverb | 15% | 20% | 35% | Choose or turn the knob |

Show the three sources above the result. Link the playheads where the music lines up. Let the player audition each source and the result, undo a choice and save the result as a new version. Keep the sources intact.

Independent edits can go into the first preview automatically. A clean merge can still sound wrong. If one player changes the chords and another writes a melody, hearing them together is part of review.

### Cases to try before trusting automatic merges

| What happened | What should the player see or hear? |
| --- | --- |
| A drum pattern repeats four times. I add a fill for the last chorus. | Show every occurrence affected. Offer to make a separate pattern for the last chorus. |
| You insert eight bars before the chorus. I edit the old bar 24. | Show where the edit would land. Ask if the destination is ambiguous. |
| You delete a track. I edit its automation. | Offer to restore the track with my edit or keep the deletion. |
| We each record into the same free slot. | Preserve both recordings. If the song is full, explain what needs room before applying anything. |

## Where Git fits

A player could **Save version** with a short note, **Start a variation** on a branch and **Share** it through a Git remote. Another player could fetch the variation, compare it with their work and save a merge that retains both histories. Local comparison and listening should work offline with the sounds on hand.

Osso would interpret changes to the music. Git would supply history, shared ancestors and transport. Two arbitrary songs may have no reliable common ancestor. In that case offer comparison and manual copying, with no guesses about who deleted what.

A few details of Osso matter here.

- [Saving and recovery](GUIDE.md#saving-and-recovery) already distinguishes Save, Save As and crash recovery. Keep named versions explicit so recovery snapshots stay out of shared history.
- A song folder travels with its sounds. Decide how to share large recordings while preserving that portability. Test a fresh checkout on another Mac and report missing sounds before auditioning. Make clear which takes would be uploaded, including any unused audio.
- The [engine and window](ARCHITECTURE.md) already apply song edits through commands. Explore comparing saved project states and applying accepted changes as one undoable edit. Check sound imports separately because the window manages sound files outside the command stream.

## Next design pass

Try a paper walkthrough with two local copies of the listening test song. Sketch the arrangement comparison and the reverb choice on a laptop screen. Check whether a musician can find the fill and hear the combined chorus before introducing remote setup.

Questions for the next reviewer, including Claude Code and Codex:

1. Which tracks, patterns, notes and clips can we reliably match across two saves today? Find one example where matching by position gives the wrong answer.
2. Would a two-version view with a way to reveal the shared start leave more room to edit than four visible panes? Try both with the same chorus.
3. When tempos differ, should switching preserve the beat, restart the passage or play each version at its own tempo from the next bar?

Record decisions here with the example that convinced us. Keep alternatives open until we've tried them.
