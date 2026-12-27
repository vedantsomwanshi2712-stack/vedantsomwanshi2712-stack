<p><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-top-night.svg"><img src="game/game-top-day.svg" width="100%" align="top" alt="Vedant Somwanshi, electrical engineering, IIT Delhi"></picture><a href="https://github.com/vedantsomwanshi2712-stack/sarvam-hackathon"><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-coach-night.svg"><img src="game/game-coach-day.svg" width="33.33%" align="top" alt="Interview practice coach"></picture></a><a href="https://github.com/vedantsomwanshi2712-stack/sda-market-3d"><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-sda-night.svg"><img src="game/game-sda-day.svg" width="33.33%" align="top" alt="SDA World"></picture></a><a href="https://github.com/vedantsomwanshi2712-stack/kineos"><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-kineos-night.svg"><img src="game/game-kineos-day.svg" width="33.33%" align="top" alt="Kineos"></picture></a><a href="https://www.kaggle.com/competitions/physical-engineerings-last-exam"><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-agent-night.svg"><img src="game/game-agent-day.svg" width="33.33%" align="top" alt="Physical-Engineering's Last Exam agent"></picture></a><a href="https://github.com/vedantsomwanshi2712-stack/exam-generator-claude"><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-drill-night.svg"><img src="game/game-drill-day.svg" width="33.33%" align="top" alt="The Drill"></picture></a><a href="https://github.com/vedantsomwanshi2712-stack/cbc-iitd-website"><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-club-night.svg"><img src="game/game-club-day.svg" width="33.33%" align="top" alt="Claude Builder Club, IIT Delhi"></picture></a><picture><source media="(prefers-color-scheme: dark)" srcset="game/game-end-night.svg"><img src="game/game-end-day.svg" width="100%" align="top" alt=""></picture></p>

Electrical engineering at IIT Delhi. I build voice AI, agent tooling and 3D for the browser, and I run the Claude Builder Club on campus as a Claude Campus Ambassador.

Every level is a project. Pick one to open it.

<details>
<summary>All six, in words</summary>

## Interview practice coach

[![Kiran, a cartoon interviewer, asks a question while the candidate types an answer](interview-coach.jpg)](https://interview-practice-coach-7k6p.onrender.com)

Spoken interview practice for job seekers with disabilities in India, in 11 languages. My entry for the [Sarvam Year-End Hackathon](https://www.sarvam.ai/year-end-hackathon). It never cuts you off when you pause, and it never grades how you speak.

```mermaid
flowchart LR
    B["Saaras<br/>hears it"] --> C["Prism<br/>checks what<br/>is covered"]
    C --> D{"Python<br/>decides"}
    D -->|gap| E["Sarvam 105B<br/>asks one<br/>follow-up"]
    E -->|Prism checks| G["Bulbul<br/>says it"]
    D -->|covered| G
    G ~~~ H["#nbsp;"]
    style H opacity:0
```

- **Turn-taking:** silence only marks where one audio clip ends. The turn ends when the person says so, by button or by phrase.
- **Checked output:** a second model checks each follow-up and each note before anyone sees it. Plain code, not a model, decides what happens next.
- **Spending limits:** the public demo has a daily cap and a cap for each interview.

`Python` `FastAPI` `JavaScript` `AudioWorklet` `three.js` `Sarvam AI`

**[Try it](https://interview-practice-coach-7k6p.onrender.com)** (the first load can take a minute) · **[Demo video](https://youtu.be/oQncGFR0pic)** · **[Code](https://github.com/vedantsomwanshi2712-stack/sarvam-hackathon)**

## Agent for Physical-Engineering's Last Exam

An entry in progress for [Google's agent harness competition](https://www.kaggle.com/competitions/physical-engineerings-last-exam) on Kaggle. The agent gets an engineering task with its drawings, spreadsheets and building models, and has to hand back finished files. The code is private while the competition is open.

`Python` `LLM agents` `PDF, DXF and IFC files`

## SDA World

[![The entrance to SDA Market in SDA World, with the welcome sign, a parked car and the shops behind it](sda-world.jpg)](https://vedant-sdaworld.pages.dev)

SDA Market, the market across the road from IIT Delhi, as a 3D place you can walk around in the browser. There is no game engine.

- **Real layout:** building outlines come from OpenStreetMap, and shop positions were measured from photographs and video.
- **Tested by walking:** a robot walks the route in the automated checks, next to the unit tests.

`TypeScript` `three.js` `Vite` `Blender Python`

**[Walk around](https://vedant-sdaworld.pages.dev)** (laptop or desktop) · **[Code](https://github.com/vedantsomwanshi2712-stack/sda-market-3d)**

## More projects

| Project | What it is | Built with |
|---|---|---|
| **[Kineos](https://vedantsomwanshi2712-stack.github.io/kineos/)** ([code](https://github.com/vedantsomwanshi2712-stack/kineos)) | Site for a smart compression shirt that is still in R&D, with a 3D model and a sensor simulator | React, TypeScript, React Three Fiber |
| **[The Drill](https://github.com/vedantsomwanshi2712-stack/exam-generator-claude)** | Turns your lecture notes into a timed exam, then marks your answers | React, Claude API |
| **[Claude Builder Club, IIT Delhi](https://iitd.claudebuilders.club)** ([code](https://github.com/vedantsomwanshi2712-stack/cbc-iitd-website)) | The club's site, with projects built by members | HTML, CSS, JavaScript |

</details>

I direct and test these projects, and most of the code is written with Claude Code. [LinkedIn](https://www.linkedin.com/in/vedant-somwanshi)
