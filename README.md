# Eardrum: a radio-style app where the artist's story plays first

**Product case study by Nicole Montiel, founder (Brightstack Labs LLC)**
Website: [eardrum.app](https://eardrum.app)

> Status: the public website is live. The mobile app is not launched. An invite-only beta is planned for December 31, 2026.

![Eardrum website on desktop](images/website-desktop.png)

## In one line

Eardrum is a music-discovery app built like a radio station: before you hear a song from an independent artist, you hear who they are and why they made it.

## The problem

The site puts it simply: "Some of the best music out there is made by people you've never heard of." And: "Every app is fighting for your attention, and the loudest song wins."

Two groups lose in that setup:

- **Independent artists** get skipped. A song gets a few seconds to prove itself, with no context.
- **Listeners** hear the track but never the person behind it. So they rarely become fans.

Eardrum's answer is on the homepage: "Your story plays first." The site's own reasoning: "When you know the story, you start to care about the person who made it, and that's how a listener becomes a fan."

The product serves three groups, in the site's words:

- **Artists:** "Be known for more than a few seconds of a song."
- **Creators:** "Make stations around the music you love and put people on to artists they haven't heard yet."
- **Listeners:** "Find someone new and get completely immersed in their music."

## My role

I am the founder and product owner.

- I set the product scope and priorities for **a contract development team**. That team built the mobile app, the backend and the admin tools. I did not write the app code.
- I directed a redesign of the app and the feature work that followed.
- I directed an 11-page rebuild of the public website, using AI assistance (Claude Code). The site is live at eardrum.app.

## The product decisions I made, and why

When I walked through the first version as a new listener, I found it was built around an earlier concept that no longer matched the product vision. So I chose to change its shape and keep what worked: sign-in, the player, song search, voice recording, likes and follows.

**1. Press play first.** It took about 8 screens before any sound played. The new goal: a station is already playing when you open the app. Guests can listen first; sign-in is asked for only to like, follow or create.

**2. Shorter sign-up.** Five steps, including a mood quiz and a pop-up, became one question: what should we call you?

**3. Fewer tabs.** Five tabs became three: Home, Search and Library, plus an always-visible mini-player. "Create" became a button.

**4. Remove the mood system.** Five made-up moods touched almost every screen. I removed them. They added work and said nothing about the music.

**5. Plain words, used everywhere.** "Playout" became **Station**. The spoken part between songs became a **Host break**. People who make stations are **Creators**; **Artists** means musicians only. The same words apply in the app, on the website and in store listings.

**6. Less friction in creation.** Making a station took 9 screens. The plan cuts it to 3 steps: name it, add songs, record your voice. I also hid the automatic station builder, so the focus stays on real artists.

**7. A station should sound like radio.** A host opens the show, introduces each small artist and their story, and the show flows naturally, not as a rigid story-song loop. Artists only give their voice and story.

**8. Honest screens.** The old player could show "pause" while nothing played. Now it must always show the true state, including "couldn't load this track" with Skip and Retry.

## How I approached quality and beta readiness

I treat quality as a process, not a final check.

- **One change at a time.** Each redesign phase goes on its own branch, and I see it running before it is merged.
- **A pre-beta checklist,** now **in progress**:
  - Real account deletion, so a person can fully remove their account.
  - Analytics events, so I can see where people get stuck.
  - Feature switches, so unfinished parts stay off in the beta.
- **A small, invite-only beta first,** to learn before any public launch.

## What I learned

- **Fix the shape before the polish.** The biggest problems were not visual.
- **Clear labels beat clever ones.** A name only helps if a new person gets it on first sight.
- **Count the taps.** Measuring the steps to first sound made the priorities obvious.
- **Write the scope down.** A plain phased plan made it easier to direct a contract team and say no to extras.
- **AI speeds things up, but I still check it.** I review what it produces and confirm facts before anything goes public.

## What's next

- An **invite-only beta is planned for December 31, 2026**.
- After the beta: bring in founding artists and fill the first stations with their stories.

## Honest notes

- **Status:** the website is live. The app is not public yet. The beta is planned, not launched.
- **No traction claims:** there are no listener, artist or sales numbers to report yet.
- **Code:** the app code is private. A contract development team built it. I directed the product.
- **AI-assisted:** I used Claude Code for the website rebuild and for planning and directing app work.
- **Screenshots:** the images here show only the public website. The app is unreleased, so no app screens are shown.

![Eardrum website on a phone](images/website-phone.png)

Visit [eardrum.app](https://eardrum.app).
