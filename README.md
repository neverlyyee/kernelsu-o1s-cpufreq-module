# kernelsu-o1s-cpufreq-module
a vibecoded module (for o1s)
perfgov

a kernelsu module for my s21 that i vibecoded with claude. it has a webui and lets you mess with clocks and stuff. works fine for me, idk about you

⚠️ read this first

this can overheat, freeze, crash or damage your phone and battery. you flash it, it's on you.

• only used on galaxy s21 5g (SM-G991B, o1s, exynos 2100) with kernelsu, root via kernel exploit, stock rom and stock kernel
• not for s21 ultra or snapdragon. don't
• one of the earlier builds / variants had phone landing in download mode and i still don't know exactly why
• don't charge with it on, it gets hot

what you can do

• cpu governor, min/max clocks from the real freq table, governor tunables
• turn cores and idle states on/off
• gpu governor and clocks (if your kernel shows them)
• ram / bus clocks (devfreq)
• io scheduler, read ahead, swappiness and other memory stuff
• block samsung's max clock limiter and raise the cpu throttle temp (risky ones)
• freq blacklist
• material you-ish ui

how to use

1. flash the zip in kernelsu
2. no reboot needed, it basically just runs linux commands
3. open the webui, pick stuff, hit apply
4. reset puts it back and forgets your settings

action button turns your saved settings on/off. nothing starts on boot on purpose, so if something goes wrong just force restart (you'll have to run the exploit again if it drops root).

if battery hits 45°C it turns itself off.

stuff that's not perfect

• samsung still restricts some things. it gets the job done anyway
• blacklist only hides freqs from min/max, the governor can still use the ones in between
• gpu card might not show up on your kernel

bugs

open an issue and say your model, firmware and what you changed. maybe ill fix it

credits

• kernel exploit (root): kurtulusakyuz/IonStack_S21

• KernelSU by tiann and contributors
• vibecoded with claude
