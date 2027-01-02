# Collaborative composition

**Working draft.** We're exploring how musicians could work on the same Osso song at different times, with or without Git. The examples below are proposals. Edit them in place as we learn what works.

## The first listening test

Two people start with the same song. You rewrite the bass in the chorus. I add a drum fill and turn up the piano reverb. You've also turned the reverb down.

Can you find my fill, hear it against your new bass, keep both parts and dial in a reverb level neither of us picked? Can you do it without leaving Osso or learning Git?

That's the experience to judge the design by. It should also work alone, when you want to hear yesterday's bassline against today's mix.

## What to build first

Each step should be useful even if we stop there.

1. **Compare two songs.** List what changed in musical terms, then let the player hear both. This helps anyone who uses Save As, and needs no shared start, no Git and no second person.
2. **Review an agent's changes.** An [agent](#an-agent-as-a-collaborator) works on a copy, and the player brings what they like into the open song.
3. **Combine two people's copies** of the same song, however they were sent: AirDrop, a shared folder or Git.
4. **Git**, for people who already use it.

Matching and describing changes is the hard part, and every step needs it. Step 2 depends on agents making changes worth keeping, which the [roadmap](ROADMAP.md#work-with-an-agent) tests first. Start step 3 once people who swap songs have asked for it. Neither has to wait for the other.

Editing together live is out of scope. It needs networking, and passing a song back and forth may be enough.

## Compare

The reference is Perforce's visual diff and merge tool, P4Merge. Borrow the way it lines up related changes, lets you step through them and gives you an editable result.

Start with two saved songs. Show their arrangements on a shared bar ruler. **Previous change** and **Next change** move the selection and loop to the passage in question. Each change gets a plain-language description a screen reader can announce, such as “Drums, bar 24, two hits added.” Use shapes and labels alongside colour.

Open a change where you'd normally edit it.

- In the piano roll, outline removed notes and fill in additions. When a move is clear, leave a ghost at the old pitch and time. Show velocity changes below.
- In the rack, put the old and new values beside the same knob. Let the player hear the change in the mix.
- For a recording, distinguish trimming a clip from replacing its source. Let the player listen to either take.

**Listen in context.** Loop the chorus and switch versions at the same beat. Keep the full mix audible by default. Offer a way to isolate the changed tracks. If one version has an extra verse or a different tempo, show what will play next before switching. We still need to decide how to align those cases.

Louder often sounds better, so offer to match the two levels, and say when that's on. Leave it off when the change being judged is the level itself.

We can try this before building any of it. Export both songs as WAV files with `app.bounce.main`, and switch between them in step. At the same tempo, with the same bars, they line up. That compares whole versions. To judge a single edit, use the [exports described below](#next-design-pass).

## Combine

When both versions share a known starting point, use it to explain who changed what. Here's the listening test as a three-way merge.

| Change | Yours | Shared start | Theirs | Editable result |
| --- | --- | --- | --- | --- |
| Chorus bass | New line | Original | Original | New line |
| Drum fill at bar 24 | None | None | Two hits | Two hits |
| Piano reverb | 15% | 20% | 35% | Choose or turn the knob |

Keep the three sources available alongside the result. Link the playheads where the music lines up. Let the player audition each source and the result, undo a choice and keep the result. Leave the sources as they were. [Where the result goes](#where-git-fits) depends on what changed.

Independent edits can go into the first preview automatically. A clean merge can still sound wrong. If one player changes the chords and another writes a melody, hearing them together is part of review.

### A laptop walkthrough

On paper, try both layouts with the last two bars of the chorus looping. The fill uses a separate pattern here. The bass, drums and piano play together.

**Four panes** make it easy to trace each edit back to the shared start.

```text
               Yours       Shared start   Theirs           Result
Bass           New line    Original       Original         New line
Drums, bar 24  No fill     No fill        Two hits         Two hits
Piano reverb   15%         20%            35%              15% · undecided
```

**Two panes** leave room to open the selected change in the piano roll or rack. Keep the result in place and let the player switch the reference on the left.

```text
Loop 23–24        Full mix              Playing: Result
Reference         [Yours ▾]             Result
Bass              New line              New line
Drums, bar 24     No fill               + Two hits
Piano reverb      15%                   15% · undecided

Selected          Drums · bar 24        [With this change | Without]
                  [Previous change]     [Next change]
More              Listen to a whole version: [Yours] [Shared start] [Theirs]
```

1. Select the fill and switch between **With this change** and **Without**. Only the two hits come and go. Your bass and the 15% reverb stay.
2. Select **Next change**. Keep the loop running. In the rack, offer **Yours 15%**, **Shared start 20%**, **Theirs 35%** and a knob. Try 25% while the new bass and fill keep playing. Mark the choice resolved only when the player confirms it.
3. Return to the drums and switch the fill off and on again. The reverb stays at 25%, so you hear the fill in the mix you've just made.

The key listening test is whether the player can hear **just the selected edit in the current result**. Switching to a whole version can't do that: **Yours** would also put the reverb back to 15%, and **Theirs** would change the bass too. Keep whole versions as a second way to listen, for questions such as “was the chorus better before?”

**With this change** and **Without** follow a few rules:

- **Without** plays the shared start for that one edit, and the current result for everything else. It's for edits that only one person made.
- When both people changed the same thing, there's no single “without”. Offer the named versions, as with the reverb.
- Until the player decides, the result plays **Yours** and marks the change as undecided. Something has to play, and your own version is the least surprising.
- Listening isn't deciding. Switching a change off is temporary, and rejecting it is a separate action.
- If a change depends on others, name the group that will switch together.

An [agent's](#an-agent-as-a-collaborator) small changes can use the same control, with **Keep** and **Discard** beside it.

This may also be the easier way to listen to build first. Switching one edit could use the commands that Osso already applies while a song plays, on a preview that stays out of the undo history. Switching whole songs in step needs more. Check what happens to notes and echoes that are still sounding at the switch.

For a paper test, ask someone to point to what they'd press at each step and predict what they'd hear. Try both layouts before explaining the controls. Record where they lose track of which version is playing or mistake a preview for a decision.

### Cases to try before trusting automatic merges

| What happened | What should the player see or hear? |
| --- | --- |
| A drum pattern repeats four times. I add a fill for the last chorus. | Show every occurrence affected. Offer to make a separate pattern for the last chorus. |
| You insert eight bars before the chorus. I edit the old bar 24. | Show where the edit would land. Ask if the destination is ambiguous. |
| You delete a track. I edit its automation. | Offer to restore the track with my edit or keep the deletion. |
| We each record into the same free slot. | Preserve both recordings. If the song is full, explain what needs room before applying anything. |
| We each write something new in pattern 5 of the same track. | Keep both. Move one to a free pattern and update the bars that play it. A track has eight patterns, so say so if none is free. |
| You remove the first effect in a rack. I turn a knob on the second. | Put my change on the effect I meant, which has moved up a slot. |

## An agent as a collaborator

If Osso ever works with an AI agent, it should go through this design, with no separate way in. The agent gets a copy of the song and the player reviews what comes back, as they would with a friend's copy. Nothing in the open song changes until the player accepts it.

This is an easier first case than two people. Osso makes the copy, so it knows the shared start exactly, and can include edits that aren't saved yet. The player can carry on working meanwhile, because their edits and the agent's are combined afterwards.

Small requests need a short review. Ask for a fill in bar 24, and Osso should loop that bar in the mix, switch between [with and without the change](#a-laptop-walkthrough), and offer **Keep** or **Discard**. Open the full comparison when the changes are spread out, or when the player has changed the same part since.

Label the changes as the agent's. Show everything that changed, including anything the player didn't ask for.

## What we can match today

This comes from reading the code at 0.27.0. Nothing in a song has a permanent ID, so a match is either a position or a guess from the contents.

| Part | Match by | Where that goes wrong |
| --- | --- | --- |
| Tracks | Track number, which never changes. Display order is stored separately. | A new track takes the first unused number. Remove the bass and add a piano, and the piano can have the bass's number. Two people who each add a track usually get the same one. |
| Patterns | Track and pattern number | Two people can fill the same empty pattern with different music. |
| Notes | Start and pitch, which are unique within a pattern | A moved note looks like one removed and one added. Calling it a move is a guess. |
| Effects | Rack slot, then the kind of effect | Removing an effect moves later ones up, and adding a split can move them down. Two of the same kind are hard to tell apart. |
| Audio clips | Track, sound, and place in the song and in the sound. Not their number in the list. | Splitting a clip makes two that both partly match the old one. |
| Sounds | The contents of the file | Names and numbers both mislead, as below. |
| Track names and markers | The text. The song stores each as a number in a list of names. | Two people who each add a name can get the same number for different text. |
| Bars | Bar number, unless a section was inserted, removed or moved | Look for runs of bars that play the same patterns, and use markers as a hint. Repeated sections can match in several places. |

Two examples where position gives the wrong answer:

- **Sounds.** Opening a song drops the sounds nothing uses and renumbers the rest (`Project.tidy`). Delete the only clip that used the first sound, save, reopen and save again, and every later sound has a new number. Names are no safer: if we each record a take, both can be called `Tune 4.wav`. Compare the files, and rename one when the names clash.
- **Effects.** A rack has an EQ, then a reverb. You remove the EQ, so the reverb moves into its slot. I turn up the reverb in the old slot. Merging slot by slot puts my change in a slot that is now empty, and my edit is silently lost.

So start cautiously. Combine changes to different tracks. Within a pattern, combine notes if no note was changed in both copies, and show the result. Combine changes to a rack only if both copies still have the same effects in the same slots. Otherwise let the player choose one rack or the other, with its knobs, automation and modulation together. Tempo, key, the buses and the master affect every track, so always show those.

## Where Git fits

Git can supply history, shared starting points and a way to send songs. It can't combine the music, and beginners shouldn't need it. Osso should do the comparing and combining, and work the same without Git.

**Without Git**, Osso needs to keep the shared start itself. One option is to put a small copy of `song.json` inside the song when the player shares it. It needs an ID, so Osso can tell that two copies began at the same place. Keep any sounds that it uses too, or the shared start can't be played. Two arbitrary songs may have no shared start. In that case offer comparison and manual copying, with no guesses about who deleted what.

**With Git**, the shared start comes from history. Begin with a command that Git can run to merge two songs, and let people keep the Git tools they have. If that proves useful, a player could later **Save version** with a short note, **Start a variation** on a branch and **Share** it from inside Osso. That means handling sign-in, remotes and failed pushes, so it's a much larger job.

Git must never merge `song.json` as text:

- It's saved as one line, so if both copies changed at all, they conflict.
- Spreading it over many lines would be worse. Git could then merge without a conflict and still get the music wrong, as in the effects example above.

Until Osso has a merge command, a `.gitattributes` file with `song.json -merge` makes Git stop and ask for a choice.

A few details of Osso matter here.

- [Saving and recovery](GUIDE.md#saving-and-recovery) already distinguishes Save, Save As and crash recovery. Keep named versions explicit so recovery snapshots stay out of shared history. They live in `.recovery` inside the song, so Git has to ignore that folder.
- A song folder travels with its sounds. Decide how to share large recordings while preserving that portability. Test a fresh checkout on another Mac and report missing sounds before auditioning. Make clear which takes would be uploaded, including any unused audio: a deleted clip's file stays in the song's `audio` folder. Git also keeps every recording ever committed, so a repository only grows.
- The [engine and window](ARCHITECTURE.md) already apply song edits through commands. Where the combined song goes depends on what changed:
  - **Into the open song, as one undo step**, when commands can make every change: notes, knobs, effects, automation and the arrangement. This suits an agent, since ten small requests shouldn't leave ten songs. `edit_all` skips an edit that doesn't fit and carries on, so try the whole set on a copy first, and apply all of it or none.
  - **Into a new song**, when there are new sounds or the master's Audio Unit changed. Commands don't change those, so undo wouldn't cover them. It's also the safer choice for a large merge between two people.
- Opening an older song brings it up to the current format. Do that to all three versions before comparing. If a copy came from a newer Osso, say that an update is needed.

## Next design pass

Try the [laptop walkthrough](#a-laptop-walkthrough) with a musician. For a listening test without a merge tool, prepare the result by hand. Export it twice at 25% reverb, once with the fill and once without. The two source songs alone cannot demonstrate that comparison.

Questions still open, with where we lean:

1. **How well does matching work on real songs?** Take two copies of a song, edit both by hand and write down what changed. Then see whether the rules under [What we can match today](#what-we-can-match-today) find the same list.
2. **Two versions on screen, or four panes?** We lean towards two, with a way to reveal the shared start. Four piano rolls on a laptop leave little room to edit, and you can only listen to one version at a time. Try both with the same chorus.
3. **What should switching do when tempos differ?** We lean towards carrying on from the same beat of the same bar, with each version at its own tempo. That keeps your place in the music and lets you hear the tempo change, which is itself one of the differences. Try it against waiting for the next bar.
4. **Who wants this?** Ask two people to finish a song by sending the folder back and forth, and note where it hurts. That should decide whether combining people's copies comes next.
5. **How does an agent's copy get there and back?** The player could choose when to hand one over, and Osso could notice when the agent has finished. Work out where the copies live and when they're cleared away.

Record decisions here with the example that convinced us. Keep alternatives open until we've tried them.
