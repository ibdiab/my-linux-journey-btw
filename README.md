# My Linux Journey (btw) + Advice for Newcomers
No distro is best for everyone; pick what works for you



## 2. Intro
I decided to document my Linux journey to look back on, and I thought putting it on GitHub might help newcomers. Please note that these are my own thoughts and opinions; you are allowed to disagree, just keep it friendly :)

If you have any questions, concerns, or are simply curious, feel free to type away in the Q&A discussions, and I'll get back to you as soon as I can! 

For your information, I'm approaching my first year of daily driving Linux. I'm no expert by any means, but I have learned a lot about what I want from my system. I'll keep this up to date as I continue daily driving so we can all experience this adventure together!

Last Updated: Dec 2, 2026



## 3. Why I use Linux
The main reason why I use Linux is... Microsoft. They have been ruining Windows nonstop to the point it became unusable for me, and I think some of you can relate (unless you're already on macOS or Linux). My laptop at the time did support Windows 11, but after Windows 11 landed on that machine, it became unusable to the point I experienced issues I had never had on Windows 10. Things like File Explorer not loading and the desktop suddenly crashing and restarting. Because of that, I had to downgrade back to Windows 10. Beyond that, the usual things like being forced to sign into a Microsoft account, along with Copilot and Teams being forced onto the user, made me feel like I was used for value extraction over anything else. At that point, I knew it was time for me to switch to Linux. 

Despite preferring Linux over Windows as a whole, there are still some things about Windows I miss. Mainly game compatibility with specific titles, but also the nostalgia and the fact it used to serve all of my needs perfectly. I'm not upset with the OS itself; I'm upset with the direction Microsoft took it.



## 4. Where I started
My first Linux experiences actually go way back to roughly fall 2021. I had set up an Ubuntu VM in VirtualBox at the time for me to tinker with. At the time, I really knew nothing about Linux besides the penguin icon and the iconic "I use Arch (btw)" memes. Over time, I used a few more Linux VMs before using Linux extensively in my college courses by doing tasks like service management, file filtering, networking, firewall management, setting up LAMP stacks, programming, etc. This gave me a lot of experience I never had at the time. As such, I thought I had it in the bag when I decided to start daily driving Linux at the start of 2026. Little did I know, this would be the end of me for the first 11 months of my Linux adventure.

You might be wondering... What distro did I start with? 

I picked... Pop!_OS. At the time, I wanted an easy transition into Linux; I sought good hardware compatibility and driver support over everything else. I saw Pop!_OS had an NVIDIA ISO with all the drivers ready to go, as my laptop had an NVIDIA GPU. Given I was also very familiar with Debian- and Ubuntu-based distros, and Pop!_OS is based on Ubuntu, I thought it would be a good choice.

### Initial Experiences (Jan 2026 - Feb 2026)
The COSMIC desktop was really nice, and I see a lot of potential in it being a great desktop environment, but at the time it didn't suit my requirements. Why? I installed it not too long after COSMIC's first stable release dropped, and as such, it was not stable for me when I first used it. It felt unfinished, and from what I remember, basic features I heavily relied on, like Night Light, HDR, etc., were missing. As such, you'd expect me to have switched to a more reliable distro like Linux Mint, like a regular person? Well, not really. I installed KDE on top of it and removed every trace of COSMIC from the system. The experience was shockingly smoother than I expected, but something felt off about it. I can't recall what happened, unfortunately, and as such I had moved on to other distros.



## 5. The distro hopping era (Feb 2026 - Nov 2026)
I switched distros constantly, whether it was once a month, every 2 weeks, every week, or multiple times within a week. At the time, I wanted things to look and feel right to me, and as such I wasn't giving each distro enough time to make an informed decision on whether that distro suited my workflow. I also experienced massive FOMO (fear of missing out), where there were a ton of really beautiful Linux rices on the internet that caught my eye as everything looked exciting, different, and fresh. As someone who was new to Linux, seeing all the cool flashy lights excited me to the point I wanted to use everything that Linux had to offer. As a result, I was constantly switching distros, desktops/window managers, terminals, file managers, and more. As an example from my memory, I used Nobara for a month, then CachyOS for quite a bit, then Debian, then I tried NixOS for a few hours, then Fedora for a day or 2, then back to CachyOS. I also used plain Arch on my PC with various configurations.

I'll list some of the notable issues I ran into during this run below:

- System update breaking NVIDIA drivers + Vulkan: My NVIDIA laptop had CachyOS at the time, and I had run my usual update routine. Turns out the update not only broke my drivers, but also broke Vulkan. One game in particular I was playing at the time (Middle-earth: Shadow of Mordor) relied on Vulkan and, as such, would not launch, no matter the troubleshooting I did. I ended up switching distros afterward. As for which distro, I can't recall which one exactly.

- Stale Intel Arc drivers: My PC had an Intel Arc GPU, and some games required the newest GPU drivers to launch (mainly DOOM Eternal). At the time, my PC was on Fedora and, as such, the game would crash during the intro film sequences. After hours of debugging, I traced it down to stale drivers. Putting my PC on CachyOS, where the distro moved much faster (meaning I got the absolute newest Arc drivers the moment they dropped), fixed the crash.



## 6. What I settled on (Mid Nov 2026 - Present)
  
You're probably thinking, "Okay, this guy distro hopped nonstop, surely he has to have settled on something good?"

I have settled, but settling on something that could suit my needs took 11 months of getting it wrong first :)
I stopped asking myself "What distro is the most hyped up thing right now?" and instead I asked myself "What distro will serve my needs for my workflow?"

On my PC I have Bazzite (GNOME). All I do on that machine is game, watch media, and browse, so I need it to stay out of the way. I had CachyOS on my PC for a while but left due to constant system updates, and I didn't want a system update to break things when I wanted to chill. Bazzite's updates are all or nothing. And if one goes wrong, I can roll back. So far, nothing has broken for me. Ironically, I actually prefer KDE Plasma over GNOME, but I'm a heavy tinkerer, and GNOME's design philosophy gives me less to mess with, so I can turn on my PC and chill. There were definitely some trade-offs, mainly driver updates: DOOM Eternal crashed on Fedora because of stale Arc drivers, which CachyOS fixed. I haven't tested this on Bazzite, but since I'm not playing right now, I'm willing to accept that.

On my laptop, I have Fedora (KDE). It's my work machine for building various projects (mainly Python, and I'm slowly learning C/C++) and running VMs. It has an NVIDIA GPU, which means I need recent drivers, and on my work machine I can't waste time due to an update breaking my system. CachyOS taught me that a normal update can break my drivers and Vulkan. Fedora packages are newer than Debian-based distros, but slightly behind Arch, meaning I get a good balance of the 2. Additionally, KDE lets me customize my desktop to fit my specific workflow. The tradeoff with Fedora is the one-time setup of third-party repos for NVIDIA drivers and other packages like starship, topgrade, etc.

This setup works for me because I have 2 different machines that run separate distros because they serve different purposes.



## 7. What I don't like about the Linux community
When it comes to the broader Linux community, there are a few things I dislike, like the occasional elitism I notice, but also the amount of conflicting opinions that can overwhelm newcomers.

### Elitism: 
You've probably seen the "I use Arch (btw)" jokes online more times than you can count, and a lot of people will make fun of one another if they're using a "normie distro" like Ubuntu or Linux Mint. Some will say you haven't used Linux unless you've used the really advanced distros that have "difficult" installs and need a lot of knowledge to make the most out of them and debug potential problems. That isn't to say a beginner can't use advanced distros, like Arch or NixOS. They absolutely can, and for some it might go really well, while for others it might not. It entirely depends on the user's workflow and what they want out of their system. But there are distros that are better designed for beginner Linux users, like Ubuntu or Mint. Using a distro that's harder to use doesn't make it better.

One particular example of elitism I hate is with DWM. For those who aren't aware, DWM is a tiling window manager that is known for being configured by directly editing its source code. To be clear, I don't hate DWM. In fact, I think it's a cool concept to design a WM around editing its source code. But what I hate about it is this specific statement on their homepage: "Because dwm is customized through editing its source code, it's pointless to make binary packages of it. This keeps its userbase small and elitist. No novices asking stupid questions."
<img width="790" height="67" alt="image" src="https://github.com/user-attachments/assets/8eb64129-827e-4123-8b4a-c0098d8aff8f" />
`https://dwm.suckless.org/`

> Screenshot of the official dwm homepage, showing the statement discussed above.

The first time I read this, I thought to myself, "Why mention this on your homepage?" Maybe it's just me, but a homepage that suggests that novices don't belong here still bothers me. Sure, some beginners might have questions that look dumb to more experienced Linux users, and that's natural. Honestly, I'd have been one of those novices asking "stupid" questions.

### Too Many Choices: 
Having a choice in Linux is always a great thing, dare I say it's one of its biggest strengths. But to a newcomer, it's one of its biggest weaknesses. There are hundreds of Linux distros out there. Pair that with the various package managers, boot managers, init systems, desktops, release models, etc. It quickly becomes overwhelming for beginners. Here's what I'd keep in mind:
        - Ask 5 people, and you'll get 5 different, confident answers.
        - A distro is the kernel plus a bundle of choices, so "best" depends on who's choosing.
        - Tier lists can't tell you what's best for you.

The question I wish I'd asked sooner isn't "What's the best Linux distro?" but rather "Best for what?"



 ## 8. What I'd tell past me
 If I could speak to past me, I would say, "January me, there's no need to distro hop every other day. Pick something boring that works with your machine, give it some time, and satisfy your tinkering needs in a VM so you stop breaking your main system. And don't overthink it; it's just a desktop OS (btw)."



## 9. What I don't know yet
Despite being almost a year into Linux, there's still a lot I have yet to learn. Some things I want to learn include:
  - NixOS (btw)
  - Installing Gentoo (btw) and compiling from source
  - Different init systems like runit, OpenRC, s6, and dinit
  - musl libc
  - Linux From Scratch (btw)
  - Trying other Linux distros outside of Fedora, Debian, and Arch like Void Linux, Alpine, Chimera Linux, etc.

I want to try these things to gain a deeper understanding of key Linux components while also being able to experiment with new Linux distros and learn new things while breaking random things on a spare machine or in a VM :)



## 10. Conclusion
Switching to Linux doesn't have to feel like a science experiment. Rather, it should be an experience in which we can learn something new while also reviving older hardware and being able to try out new rice setups And most importantly, enjoy using Linux (btw)!
