<a href="#selected-work"><img src="assets/overview/sydney.svg" width="100%" alt="Edward Hwang · Sydney, Australia · Backend, full-stack and applied ML. A ferry crosses Sydney Harbour at dusk."></a>

I built and shipped [**SportsGang for iPhone**](https://apps.apple.com/us/app/sportsgang/id6767027447) to help people in Sydney find a sports partner and organise a game. I’m a final-year Computer Science student at the **University of Sydney** looking for **graduate software engineering roles in Sydney**.

[**Projects**](#selected-work) &nbsp; · &nbsp; [LinkedIn](https://linkedin.com/in/soon-hyun-hwang-7212a42b7) &nbsp; · &nbsp; [Email](mailto:edwardhwang1223@gmail.com)

## Selected work

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/EdwardH-jedi/nightrunner"><img src="assets/overview/nightrunner.gif" width="100%" alt="A sorting machine passes a parcel of code through a builder, checks, a picture judge and a second reader, which sends it back once"></a>
</td>
<td width="50%" valign="middle">
<h3><a href="https://github.com/EdwardH-jedi/nightrunner">Nightrunner</a></h3>
<p><sub>Python · Claude Code · Codex</sub></p>
<p>One AI writes the code while nobody is at the keyboard. Two others try to refuse it. In one run of 24 tasks the last reader stopped 14 defects after every test had passed.</p>
<p><a href="https://github.com/EdwardH-jedi/nightrunner"><strong>Watch the replay</strong></a> · <a href="https://github.com/EdwardH-jedi/nightrunner/tree/main/tests">Tests</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/EdwardH-jedi/Sportsgang"><img src="assets/overview/sportsgang.svg" width="100%" alt="SportsGang iPhone screens for partner discovery, upcoming sessions and booking a time to play"></a>
<h3><a href="https://github.com/EdwardH-jedi/Sportsgang">SportsGang</a></h3>
<p><sub>React Native · FastAPI · PostgreSQL · Redis</sub></p>
<p>One player proposes a session. Only the invited player can confirm it. The integration test checks that both players see the saved booking.</p>
<p><a href="https://apps.apple.com/us/app/sportsgang/id6767027447"><strong>App Store</strong></a> · <a href="https://github.com/EdwardH-jedi/Sportsgang/blob/main/apps/api/app/services/bookings.py">Booking rules</a> · <a href="https://github.com/EdwardH-jedi/Sportsgang/blob/main/apps/api/tests_integration/test_booking_journey.py">Test</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/EdwardH-jedi/wardrobe"><img src="assets/overview/wardrobe.svg" width="100%" alt="Wardrobe illustration of a cardigan, a denim jacket and a striped shirt on a clothes rail"></a>
<h3><a href="https://github.com/EdwardH-jedi/wardrobe">Wardrobe</a></h3>
<p><sub>React · TypeScript · IndexedDB</sub></p>
<p>Build outfits from clothes you own and save them in your browser. Choose <strong>Load sample</strong> to try the closet without uploading a photo.</p>
<p><a href="https://edwardh-jedi.github.io/wardrobe/"><strong>Try the demo</strong></a> · <a href="https://github.com/EdwardH-jedi/wardrobe/blob/main/src/lib/storage/archiveStorage.ts">Storage fallbacks</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/EdwardH-jedi/EdwardH-jedi/blob/main/projects/afl-predict.md"><img src="assets/overview/afl-predict.svg" width="100%" alt="A red Australian football arcs over a floodlit oval at sunset"></a>
<h3><a href="https://github.com/EdwardH-jedi/EdwardH-jedi/blob/main/projects/afl-predict.md">AFL Predict</a></h3>
<p><sub>Python · pandas · XGBoost · FastAPI</sub></p>
<p>When a model gives an AFL team a 70% chance of winning, how often does it win? I test forecasts on later matches and compare them with Elo ratings.</p>
<p><a href="https://github.com/EdwardH-jedi/EdwardH-jedi/blob/main/projects/afl-predict.md"><strong>How I test forecasts</strong></a> · <sub>Private source</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/EdwardH-jedi/EdwardH-jedi/blob/main/projects/jakaranda.md"><img src="assets/overview/jakaranda.svg" width="100%" alt="Chat bubbles and falling purple blossoms in a sandstone university courtyard"></a>
<h3><a href="https://github.com/EdwardH-jedi/EdwardH-jedi/blob/main/projects/jakaranda.md">Jakaranda</a></h3>
<p><sub>Next.js · TypeScript · Supabase</sub></p>
<p>A Korean-language community board for University of Sydney students. Post a request for a study group and Jakaranda suggests groups for the same unit.</p>
<p><a href="https://github.com/EdwardH-jedi/EdwardH-jedi/blob/main/projects/jakaranda.md"><strong>How matching works</strong></a> · <sub>Private source</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/EdwardH-jedi/no-wukkas-cafe"><img src="assets/overview/cafe.svg" width="100%" alt="A customer arrives at the counter during the morning rush in No Wukkas Café"></a>
</td>
<td width="50%" valign="middle">
<h3><a href="https://github.com/EdwardH-jedi/no-wukkas-cafe">No Wukkas Café</a></h3>
<p><sub>Three.js · TypeScript · Vitest · Playwright</sub></p>
<p>Work a shift in a 3D café in Surry Hills. Start with a flat white for Gaz, practise pouring a heart, then take on the morning rush.</p>
<p><a href="https://edwardh-jedi.github.io/no-wukkas-cafe/"><strong>Play the prototype</strong></a> · <a href="https://github.com/EdwardH-jedi/no-wukkas-cafe/blob/main/tests/e2e/practice.spec.ts">Latte art test</a></p>
</td>
</tr>
</table>

## How I work with AI

Models write most of my code. I decide what it should be, and build the ways to find out when it is wrong. One thing each of these got wrong, and what caught it:

| Project | What went wrong | Caught by |
|---|---|---|
| AFL Predict | An early version beat the bookmaker. Missing odds had been filled with 0.5, so it had beaten a coin | Looking at the data |
| No Wukkas Café | One storage error at the wrong moment replaced a week of progress with a new game | A second model, with a test that failed |
| Jakaranda | When only the answer got lost on the way back, sending again posted the same message twice | A second model |
| Nightrunner | Seven tasks were lost to its own mistakes, not to the code | Reading the log |
