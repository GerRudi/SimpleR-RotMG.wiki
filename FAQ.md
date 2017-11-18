# Frequently asked questions
- [What programming language was used to develop this?](#what-programming-language-was-used-to-develop-this)
- [How can I help / report a bug / request a feature?](#how-can-i-help--report-a-bug--request-a-feature)
- [How to play with my Kongregate account?](#how-to-play-with-my-kongregate-account)
- [Can this get me banned?](#can-this-get-me-banned)
- [What is the difference between "Fullscreen", "Maximizing in 4:3 aspect ratio" and "Actual 4:3 Fullscreen?"](#whats-the-difference-between-all-the-fullscreen-modes)
- [Why isn't my custom cursor working?](#why-isnt-my-custom-cursor-working)

# What programming language was used to develop this?
Both the game wrapper and settings were developed using [AutoIt scripting language](https://www.autoitscript.com/s).

# How can I help / report a bug / request a feature?
- If you can code, create a fork and do magic!
- If you found a bug, please open an Issue on the [Issue Tracker](https://github.com/GerRudi/SimpleR-RotMG/issues)
- If you have an idea, please also post it on the issue tracker as a feature request


# How to play with my Kongregate account?
For now, please follow the instructions on the [RealmEye Wiki](https://www.realmeye.com/wiki/using-the-adobe-flash-projector#kongregate)<br/>
In the end, you should have a looking looking similar to this: <br/>
> ?kongregate_username=*A*&kongregate_user_id=*B*&kongregate_game_auth_token=*C*&kongregate_api_path=*D*


# Can this get me banned?
This is **not** a hacked client! The game itself is untouched and the program is only a wrapper around the original client. 
SimpleR only combines features of hardware or other software in one tool customized for RotMG - to shorten things up and increase your *Quality of Life*. However, 3rd party software is not endorsed by Deca - so use at your own risk.

# What's the difference between all the fullscreen modes?

| Option| Description |
|     :---:      | --- |
| Reset to default<br/><img src="https://i.imgur.com/MchTY06.png" width="400"> | Default size after starting the game. <br/>(Activated via hotkey) |
| 4:3 maximized<br/><img src="https://i.imgur.com/15Om9Hx.png" width="400"> | The game is resized while the aspect ratio remains the same. You can still click outside the window or on the taskbar. <br/>(Activated via hotkey) |
| Flash fullcreen<br/><img src="https://i.imgur.com/oBihLue.png" width="400"> | This is the built-in flah projector fullscreen function. The 4:3 image will be stretched to your monitors' aspect ratio (e.g. 16:9). The taskbar is not visible. You get used to the slightly stretched image pretty quickly. <br/>(Activated by pressing **Ctrl + F**)|
| Actual 4:3 fullscreen<br/><img src="https://i.imgur.com/s130ApV.png" width="400"> | This mode is probably the best in terms of performance. The screen resolution of your monitor gets changed to 800x600 and the game will be set in fullscreen mode. There will be black bars on the right and left side of the monitor. <br/>(Activated via hotkey) |

"Actual 4:3 fullscreen" not working as expected?

Sometimes it's possible, that even with "4:3 fullscreen" enabled, the game get's stretched across the whole screen. <br/>
Possible fixes:

**Nivida graphics card:** Nvidia Control Panel -> Adjust desktop size and position -> Scaling Mode: Aspect ratio

**AMD graphics card:** See [AMD Support site](https://support.amd.com/en-us/kb-articles/Pages/UnableToSetGPUScaling.aspx)

Your **monitor** has a built in scaling feature - please read your user manual. This option has to be changed in the on-screen menu of your monitor. <br/>Example for common Acer Monitors: Open the menu -> Navigate to Settings -> Change "Wide mode" to "Aspect"

# Why isn't my custom cursor working?

Please **DISABLE** the games' own custom cursor option: Settings -> Graphics -> Custom Cursor "OFF"
