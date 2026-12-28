---
title: "I built a page that does nothing for 5 minutes"
date: 2026-12-28T16:58:55+07:00
draft: false
tags:
  - focus
  - web-audio
  - webgl
categories:
  - projects
author: "Ty Van"
summary: "A five-minute browser detox that uses WebGL scenes and generated spatial audio to help you switch from scrolling to focused work."
ShowToc: true
TocOpen: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowCodeCopyButtons: true
---

![The five-minute browser detox page at sunset](pic1.png)

My problem is the switch. I'll be scrolling, then I sit down to do something that needs real focus, and my head is still on the feed. With everything on my phone built to keep me there, I figured I needed some kind of detox I could take right before work.

So I made one: [detox.tyvan.dev](https://detox.tyvan.dev/)

You type what you're about to work on and hit start. For 5 minutes you get a slow scene and some quiet sound. Then a bell rings, the page shows you what you typed, and that's it.

It's boring on purpose. I left out the countdown because I'd just stare at it. There are no streaks or stats either.

(Yes, I know 5 minutes doesn't literally reset your dopamine. "Detox" is just the word everyone gets.)

## If you leave, you fail

I asked for this rule before I'd even seen a mockup. Switch tabs, open another app or lock your phone, and the session is dead. You start over.

The browser already tells you when a page loses focus, so most of this was easy. Fullscreen was the annoying part. Browsers can report a lost focus for a split second while going fullscreen, so the first second and a half gets some slack. Pressing Esc also had to count as quitting, which just takes you back to the start screen.

## The first version was ugly

I built this with Claude, and the first mockup was a few thin circles on a dark background. That was supposed to be water. My feedback was, word for word, "so ugly, no taste at all" (it sounds worse in Vietnamese).

The next round had a lake at night, foggy mountains and a rainy window. I couldn't see why I had to pick one, so now you get a random one each time. Later I added snow, embers and a beach at sunset.

They're all WebGL shaders, so there are no videos or images to load. The whole site is one HTML file, about 113 KB with the fonts baked in.

## Heavy rain, four raindrops

The sound is generated in the browser too. It's mostly filtered noise. When I first played the lake scene it sounded like a downpour, but on screen there were maybe four ripples. It was also too loud.

Turning it down would only have fixed half of that. The sound and the picture had nothing to do with each other, so now they share the same event:

```js
function happen(now) {
  if (now < nextEvent) return;
  nextEvent = now + random(280, 1050);

  const drop = spawn(now); // draws the ripple
  if (audio) audio.hit(drop); // plays that drop, on the same side
}
```

One ripple, one plop. The sparks in the ember scene work the same way, and the waves get louder as the water comes up the sand.

Then I wanted it to feel like the sound was around me, so everything goes through the Web Audio panner in HRTF mode. Wind drifts around your head, and in the window scene some drops land on the roof above you. You need headphones for this. On laptop speakers it's basically just stereo.

## Other stuff

It was 10 minutes at first. That felt way too long, so I cut it to 5.

Hosting is one small container on my own Kubernetes cluster. There's no database and no login, and whatever you type is gone when you close the tab.

It won't block TikTok for you. If you try it, put on headphones and turn on Do Not Disturb first, because a popup that steals focus will fail your session too.
