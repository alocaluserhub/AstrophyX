astrophyX

Live site: https://alocaluserhub.github.io/AstrophyX/

I'm an IB Physics HL student, and I made this because I understand a topic best once I can push on it. Drag a slider, watch what changes, then try to explain why. astrophyX is a set of small physics labs that run in the browser, one per topic from the course, each with a plain-English explanation, live controls, the databook equations, and an exam-style question at the end.

What's in it
#	Section	Things to try
00	Galileo Lab	Place bells along a ramp so they ring at equal time intervals (you end up rediscovering 1 : 3 : 5 : 7). Pendulum clock on Earth, Moon, Mars and Jupiter.
01	Orbits	Slingshot a satellite around a central mass and see circular, elliptical and escape paths. Kepler Detective: fit a line through the eight planets to find T^2 proportional to a^3, then weigh the Sun.
02	Motion	Projectile launcher with air drag against the vacuum parabola. Bridge-drop lab with terminal velocity.
03	Forces	Buoyancy tank, lift scale N(t), rubber band hysteresis, three-mass force table with an auto-solve button.
04	Momentum	1D collisions from elastic to sticking, a rolling race between a sphere, cylinder and hoop, Lorentz factor and length contraction.
05	Waves	Two-source interference, standing waves, Doppler shift, and beats you can actually hear.
06	Nuclear	400-nucleus random decay against the smooth exponential, binding energy per nucleon, and a small geothermal model inspired by Iceland.
07	Defend Earth	A cannon game: hit the asteroid in three shots, with gravity and drag that change as you play.

Each section also has a short "crazy fact" box and a "rabbit hole" note about where the idea leads (relativity, dark energy, fusion and so on), with facts linked to NASA missions, ETH Zurich and Iceland's geothermal power.

Running it

It's one file. Open index.html in a browser, or use the link above. It needs an internet connection because React, Tailwind and the fonts load from CDNs. Sound starts after your first click, which is a browser rule.

How it's built
React (loaded from a CDN, no build step) for the interface
Tailwind for styling
HTML5 canvas for every simulation, with simple numerical integration (velocity Verlet for orbits, small time steps for drag)
Plain JavaScript, in a single file

Some units in the orbit and game sections are arbitrary display units. The numbers in the readouts and exam checks use real SI values.

Notes and limits
The binding energy curve is drawn through a table of real nuclides, so it is straight lines between them, not a smooth fit.
The facts come from public NASA, ETH Zurich and geothermal sources, but I wrote them from memory. Check the originals before quoting any in coursework.
Exam checks accept an answer within 3 percent.
Credits

Built by Douae Mahamide. The length contraction section grew out of mentoring in Casablanca with Prof. Amine Abdelaziz (Chouaib Doukkali University) on the FitzGerald-Lorentz contraction.
