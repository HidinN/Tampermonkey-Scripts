# Tampermonkey-Scripts
Basically a bunch of AI-generated tampermonkey scripts that I prompted because I felt that they would be helpful to me. Since it is the work of AI, I obviously own nothing. 

Qwen 4.0 made the $ai script while Gemini before the enshittification was able to make the pixiv.pictures link opener alongside eventually succeeding in a somewhat buggy mobile counterpart. 

# $ai Mudae Script

Mudae is a Discord gambling bot where you collect anime-themed cards. You can get richer, grind "keys" for the cards, and make them worth more through those keys. This script is intended on making the process of adding custom images easier. It allows you to:

• Use the extension on both Mobile and Desktop
• Scan already uploaded images and quickly archive them
• Easily copy the links or format them in either $ai [name]$[link]$[link] aka "compact" or $ai [name] $ link $link aka "spaced"

• Usually supports previews for whatever the command output might be
• Allows you to quickly format it right in the images section or click on a "Build" tab that allows you to tinker with a few more complicated features.
• A tools section that does simple, easy things like helping you format $remove, $removeall, to even more complicated stuff like $swap and $arrange

• A settings tab which is mostly there for a simple ui scale editor in case it is either too small or too big for your screen
• On mobile it roughly introduces a worse-than-native search function (found in settings and is off by default) to imgur as they for some reason decided not to have searching stuff up be a thing on mobile

• Will probably break if there are any major changes to imgur again or if imgchest also decides to shake things up as it tries to only scan images in what it identifies as posts.
• Only scans image formats supported by Mudae; should also format gifs correctly but that remains untested

# Pixiv.pictures scripts (adding later)

Makes browsing Pixiv.pictures easier on both Desktop and Mobile by allowing you to open posts in new tabs which they don't allow you to do natively for some questionable reason. It works, sure, but is a little buggy. Especially mobile. Gemini took a while to get that right.

# Mobile support?

Firefox mobile and derivative browsers support extensions. Extensions that include tampermonkey and these scripts are for that. Just create a new script, copy and paste the scripts from this repo, and enjoy.
