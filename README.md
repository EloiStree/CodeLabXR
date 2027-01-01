**Project in one line:**

> Now that you've learned how to control robots over UDP with CodeLabTV, let's have some fun in XR!

**Ideal Workflow:**

[Learn code on TV](https://github.com/EloiStree/CodeLabTV) → [Have Fun in XR](https://github.com/EloiStree/CodeLabXR) → [Compete in Cinema](https://github.com/EloiStree/CodeLabCinema)

**Philosophy of CodeLab Games:**  
[ReadMe.md](https://github.com/EloiStree/CodeLabTV)  


**KISS: Keep It Simple, Stupid!**

The game is composed of simple robotic mini-simulations, nothing more.    
The goal is to keep things simple so I can focus on code stability and maintenance throughout the year.   
The main focus is CodeLabTV, followed by having fun in XR with features that have already been tested and validated in 2D.   

**Buyable component:**

Like [CodeLabTV](https://github.com/EloiStree/CodeLabTV), my aim is to create minigames that you could reproduce in real life by buying the components from hardware stores [🎵](https://www.youtube.com/watch?v=Chc9DwDkWn0).    


---

**Download:**

The game is designed to be sold on the Meta Quest Store.     
Play for free by sideloading it from this GitHub repository.     
Developed in Godot, using the Steam Frame.    

- [GitHub Releases](https://github.com/EloiStree/CodeLabXR/releases)
- ~~[Itch.io](https://eloistree.itch.io/codelabxr)~~
- ~~Meta Store~~
- ~~Steam Frame~~

**Install the project on your computer:**

```bash
git clone --recursive https://github.com/EloiStree/CodeLabXR.git
cd CodeLabXR
git submodule foreach 'git switch main'
```

**Install on the Quest 3 using Termux:**

```bash
cd storage/shared/documents
git clone --recursive https://github.com/EloiStree/CodeLabXR.git
cd CodeLabXR
git submodule foreach 'git switch main'
```

**Creator Guidelines:**

- Learn to code by having fun playing games.
- Provide playgrounds where people can practise coding through gameplay.
- The success of the project is measured by how many beginners become skilled enough to get hired. 😋

**Player Guidelines:**

- Keep the creator informed about your coding progress through [Discord](https://discord.gg/YDYqKKwXAt) or [GitHub Issues](https://github.com/EloiStree/CodeLabXR/issues).
  - Without spamming, please. 😋
- Support the project by donating through https://buymeacoffee.com/apintio

---

### Godotarium


[<img width="1307" height="668" alt="{A601B0FB-D977-44A3-88EE-7FFB04A96752}" src="https://github.com/user-attachments/assets/2bc4ae01-3d59-450a-8119-482663966a52" />
](https://youtu.be/5CaVhGTG8eA?t=463)   
https://youtu.be/5CaVhGTG8eA?t=463    

One of the ideas driving this concept is that robots, from Amazon to AliExpress, can cost anywhere between $20 and $600.
Professional robotics equipment for engineering jobs can cost anywhere from $1,000 to $20,000.

Meanwhile, with Godot XR, we can simulate 5 to 50 robots in a Quest game for free, without killing the CPU.   
The goal of CodeLabXR is to give kids the tools to learn robotics for the price of a cheap game, around $20 on Store.  

But, just like CodeLabTV, the rules are simple: no input devices allowed, only code!

If you still want to use Quest or Steam Frame inputs, you can load a GDScript mods into the game to read the inputs and forward them to your application code through UDP. Or use the default telemetry, I provide in the game.

I'm heavily inspired by the Robotarium and [this video by Fouloscopie](https://www.youtube.com/watch?v=5CaVhGTG8eA)
[Video 📼](https://www.youtube.com/watch?v=5CaVhGTG8eA).   
So don't be surprised if some games require you to manage several robots.

In most robotics schools, you have a large, flat table with borders where students learn to program and control robots.   
Here, we can simulate that environment for free.   


Note: One concept I'd really love to experiment with is a local GDScript coding tournament.     
The idea is to upload your GDScript to GitHub, allowing players to load your AI locally and compete against each other in mini-game battles.
But that's another topic!  


## Input Exceptions

Some games will have input controls implemented. I'd like kids to be able to play directly in the headset and get inspired to learn robotics.
Like that one time I put a Quest headset on some kids at a youth hostel, and they drained all the batteries! ;)
But Input should not be the main focus of the application.   

# Learning

## Previous Courses on the Topic
* https://github.com/EloiStree/2026_05_11_workshop_hello_godot_xr
* https://github.com/EloiStree/2026_03_20_workshop_hello_micro_bit
* https://github.com/EloiStree/2026_03_23_doc_micro_bit_sensor

### Hello Godot
* [💻 Code Section](https://github.com/EloiStree/HelloGodotCode)
* [🚂 Engine Section](https://github.com/EloiStree/HelloGodotEngineKeyword)
* [🕹️🎮 Hacking Game](https://github.com/EloiStree/HelloGodotRemoteControlHub)
* [👓 XR Section](https://github.com/EloiStree/HelloGodotXR)
* [🥽 Quest 3](https://github.com/EloiStree/HelloQuest3)
* [🍺🍻 Support the project](https://buymeacoffee.com/apintio)




