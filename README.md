![Sweeping the Moon](assets/banner.png)

# Sweeping the Moon

**What would it really take to clean the whole Moon?**

In the game *Moon Sweepers* you get a toothbrush and an entire Moon covered in dust. You sweep, sell the dust, upgrade to brooms, vehicles and robots, and eventually run an automated factory. This notebook does the same thing with real physics: how much material there is, how long each tool tier would take, what a self-building robot fleet changes, what the dust can be turned into, and whether removing it would affect the Moon's orbit, Earth's tides or the length of a day.

<p align="center"><img src="assets/sector_sweep.gif" width="400" alt="Animated rotating Moon being cleared sector by sector by a self-replicating robot fleet"></p>

## Mission stats

![Mission stats](assets/mission_stats.png)

*Scenario: every bit of loose regolith (about 7 m deep on average) dug out by a robot fleet that builds copies of itself and doubles every year. The orbit and day-length figures assume all of it is shipped to Earth.*

## The upgrade path

![Upgrade path](assets/upgrade_path.png)

One person with a broom would need about 12 million years to give the Moon a single 1 cm pass. A million autonomous robots could do it in under three months. The hard part isn't covering the area, it's the mass: the full regolith layer is roughly **450 trillion tonnes**, which is about 9,000 years of all the earth humans move in a year.

## What's inside

| # | Section | The question |
|---|---|---|
| 1 | How much stuff is there? | Mass at a 1 cm, 10 cm and full-depth sweep, against Earth benchmarks |
| 2 | Toothbrush to robot fleet | Time to sweep the Moon for each equipment tier and fleet size |
| 3 | Automation | Self-replicating robots vs. a giant fleet built on Earth, plus an animated sector map |
| 4 | Processing | Real counterparts of the game's Moon Sand and Moonstone; oxygen, metals and helium-3 yields; energy per stage |
| 5 | Ship it or use it? | Energy to launch material to Earth, and what it does when it lands |
| 6 | Gravity | Effects on the Moon's orbit, tides and Earth's day length, in years of natural drift |
| 7 | Mission control | Sliders to replay the whole job with your own numbers |

## Mission control sliders

Section 7 lets you replay the whole job with your own numbers. Every run starts with 100 robots shipped from Earth.

| Slider | Range | What it changes |
|---|---|---|
| **Depth (cm)** | 1 cm to ~16 m | How deep you sweep, from a 1 cm dusting to deeper than all the regolith (~7 m). Sets the total mass, which drives everything else. |
| **Doubling (Years)** | 0.25 to 10 | How fast the robot fleet builds copies of itself. |
| **Fleet Cap (10^x)** | 10⁴ to 10¹⁰ robots | The most robots you can run at once (the power and logistics limit). |
| **Robot (t/hr)** | 0.1 to 1,000 | Metric tons of dust each robot digs and processes per hour. |
| **Launcher Efficiency** | 10% to 95% | How much of the mass driver's electricity becomes launch speed. Only matters once you ship material to Earth. |
| **% Shipped to Earth** | 0 to 100% | How much of the swept material is launched to Earth instead of used on the Moon. |

**What you get back:** a progress chart marking the year the job finishes, plus the full fleet's size and power draw, processing energy, launch energy, and the effects on the Moon's orbit, Earth's tides and the length of a day. The last three stay at zero until **% Shipped to Earth** is above 0.

**Reset to Defaults** puts every slider back where it started.

## Run it

```bash
pip install -r requirements.txt
jupyter lab sweep_the_moon.ipynb
```

Then **Kernel > Restart Kernel and Run All Cells**. Every assumption sits in the **Parameters** cell near the top. The sliders in section 7 only work in a running notebook; on GitHub you'll see a static preview. The last cell redraws all the images in `assets/` from the notebook's own numbers, so if you change a parameter, the README graphics update to match. That cell takes about 30 seconds, because it renders the 3D globe pixel by pixel.

> **On WSL?** If the browser opens to a "Token authentication is enabled" page, start Jupyter with `jupyter lab --no-browser sweep_the_moon.ipynb` instead and Ctrl+click the `http://localhost:8888/lab?token=...` link it prints.

## Caveats

These are back-of-envelope estimates using rough, round public values (regolith depth and density, global energy use, earthmoving rates, processing energy). Anything marked *assumption* in the notebook is a judgment call. Change it and see what moves.

---

*Fan project, not affiliated with or endorsed by DragDrop Games. The game supplied the premise; all art here is original and drawn in matplotlib.*
