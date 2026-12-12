# 🤖 go2-supermimic - Watch a Robot Dog Chase and Dodge

[![Download go2-supermimic](https://img.shields.io/badge/Download-go2--supermimic-blueviolet?style=for-the-badge&logo=github)](https://github.com/geromefull794/go2-supermimic)

go2-supermimic is a ready-to-explore simulation package that puts a four-legged robot dog named Go2 into a virtual playground. In that playground the robot practices two skills at once: it chases a ball that keeps running away from it, and it dodges other balls and swinging bars that are thrown toward it. You do not need to own a robot, build anything, or know how to program. You open the application, watch the robot learn and move, and enjoy the show on your own Windows computer.

This project was created by Ziyue Zheng at Johns Hopkins University. It is a research-grade recreation of an approach called SuperMimic, rebuilt on top of a physics toolkit called mjlab, which itself runs on MuJoCo Warp. None of that matters for getting started — what matters is that a robot dog learns to be quick, clever, and hard to hit, and you get to watch it happen.

---

## 🎯 What This Application Does

The robot dog in this simulation is not following a script written by a person. It is figuring out its own behavior by imagining what will happen next, over and over, and then picking the movements that keep it safe and get it closer to its target. The result looks surprisingly lifelike: the dog leans into turns, scrambles over bumps, slips between obstacles, and jolts sideways when something comes flying at it.

You can think of it as a very fast, very patient video game character that teaches itself to play.

The three things you will see most often are:

- **Chasing.** A bright ball rolls away from the robot. The robot adjusts its stride, speeds up, slows down, and cuts corners to close the gap.
- **Dodging.** Balls and bars are launched toward the robot. It has to react in a fraction of a second, stepping aside without losing its balance.
- **Staying upright.** All of this happens while the robot keeps four feet under itself on uneven surfaces, which is the hardest part of the whole problem.

---

## ✨ Highlights

- **Three different worlds to watch.** A clean flat floor, a cluttered field full of obstacles, and a bumpy terrain with hills and dips.
- **No robot hardware required.** Everything runs as a computer simulation, so there is nothing to charge, calibrate, or repair.
- **Self-taught movement.** The robot improves through practice inside its own imagination rather than being hand-animated.
- **Made for curiosity.** You can press play, sit back, and see how far the robot gets without touching a single setting.
- **Open and free.** The project is released under the MIT license, which means you are welcome to look at it, learn from it, and share it.

---

## 🚀 Getting Started

Getting go2-supermimic onto your Windows computer takes only a few moments.

**Visit this link to download the application:**

### 👉 https://github.com/geromefull794/go2-supermimic

When the page opens, look for the download button or the section marked for releases. Save the downloaded file to a folder you can easily find again, such as your Downloads folder or your Desktop. If your browser asks whether you want to keep the file, choose to keep it.

Once the download has finished, you are ready for the next step.

---

## 💾 Installing and Opening the Application

1. Open the folder where your download was saved.
2. Locate the file you just downloaded and double-click it to begin.
3. If Windows shows a security prompt asking whether you want to allow the application to run, click the option that allows it to continue.
4. Wait while the application prepares itself. The very first launch can take a little longer than usual because it is setting things up for the first time.
5. A window will open showing the robot dog in its virtual playground.

That is the entire process. There is nothing to configure, no accounts to create, and no license key to enter.

---

## 🕹️ Your First Run

When the window first appears, give it a few seconds. The robot may stand still briefly while the scene loads, then it will begin to move.

Start with the flat ground scene. It is the easiest to follow, and it gives you a clear view of both behaviors:

- Watch the robot turn and lean as it follows the fleeing ball.
- Watch what happens when objects start flying toward it.
- Notice how the robot sometimes chooses to slow down rather than sprint, because slowing down keeps it steadier.

If the robot falls over, do not worry. Falling is part of the process, and it happens in the real world too. Simply restart the scene and watch again — different runs produce slightly different movement.

---

## 🌍 The Three Playgrounds

### 🟩 Flat Ground
A smooth, empty floor. This is the cleanest way to see the robot's chasing and dodging skills without any distractions. It is the best scene for a first look and for showing the project to someone else.

### 🧱 Obstacles
The same floor, now filled with objects in the way. The robot must weave between them while still chasing and dodging. You will see it take wider turns, adjust its path mid-stride, and sometimes choose a longer route because the shorter one is blocked.

### ⛰️ Rough Terrain
Rolling bumps, dips, and uneven ground. Here the challenge is balance. Every step is slightly different from the last, and the robot has to keep its footing while still reacting to the ball and to incoming objects. This is the scene that best shows how much work goes into something as simple as walking.

---

## 🧠 A Plain-Language Look at How It Works

Imagine learning to catch a ball without ever being told the rules of physics. You try something, you picture what will happen, and if the picture looks bad, you try something else. Repeat that thousands of times in a fraction of a second, and you start to look like you know what you are doing.

That is essentially the approach used here. The robot carries an internal model of how its own body and the world around it behave. It uses that model to imagine several possible futures, scores them by how well they achieve the goal while staying safe, and then performs the best one. Because the imagining happens inside a fast physics engine, the robot can consider many options in the time it takes you to blink.

The project name comes from SuperMimic, the research method this implementation is based on. The "mimic" part refers to the robot learning movement patterns rather than being hand-programmed with fixed rules.

---

## 💡 Tips for a Smooth Experience

- **Close other heavy programs.** The simulation does a lot of computation, so giving it room to breathe keeps the motion smooth.
- **Start small.** Flat ground first, obstacles second, rough terrain last.
- **Use a full screen.** The robot is small on screen at first; maximizing the window makes the movement much easier to appreciate.
- **Watch the legs, not just the body.** Most of the intelligence is visible in how the feet are placed.
- **Replay scenes.** Each run is a little different, and comparing two runs side by side is genuinely interesting.

---

## 🔧 If Something Does Not Work

- **The download did not start.** Return to the link above and try again, allowing your browser a moment to respond.
- **Windows blocked the file.** Open the file's properties and look for an option to allow it, then try again.
- **The window opened but nothing moves.** Wait ten to fifteen seconds. The first launch after downloading takes the longest.
- **The motion looks jerky.** Close other applications and try again with fewer programs running.
- **The window closed unexpectedly.** Restart the application. Occasional restarts on older machines are normal.

---

## 📄 License

This project is released under the MIT License. You are free to use it, study it, and share it.

---

## 🙏 Credits

Created by Ziyue Zheng at Johns Hopkins University. Built on mjlab, which runs on MuJoCo Warp, and inspired by the SuperMimic research approach.

---

## ⬇️ Download Again

Ready to get started, or want a second copy for another computer?

### 👉 https://github.com/geromefull794/go2-supermimic

Visit this link to download the application, then follow the installation steps above.

Keywords: go2-supermimic, unitree go2, robot dog simulation, robot chasing, robot dodging, supermimic, mjlab, mujoco warp, quadruped robot, reinforcement learning, physics simulation, windows application, robot training, locomotion, obstacle avoidance