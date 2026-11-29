# Chaotic Audio-Adaptive Fabric

A virtual fabric that shifts its colors, patterns, and gradients in response to music and environmental conditions. Those same inputs also shape how a bead moves along a Hopf fiber. Watch how bass and treble can shift both the palette and the bead’s phase, without moving the bead to a different fiber.

In the matched comparison, an uploaded track drives the fabric shader and the Hopf bead independently. Bass and midrange contribute a phase lead and treble contributes a lag. At a fixed shared cycle phase and environment, the song moves the bead along its current fiber. Temperature and humidity can also change which fibers are drawn. The fabric is a procedural visualization with manually controlled temperature, humidity, and lighting.

## Run locally

From the repository root, start a server with Python 3:

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory docs
```

Open <http://127.0.0.1:8000/> and choose **Open the studio**. The browser runs the studio with WebGL and Web Audio. Python serves the files. No accounts, keys, package installs, or backend services are required.

1. Keep **Driven and reference rows** checked. Click **Capture reference** at the conditions you want to hold as your baseline.
2. Under **Local playlist**, click **Add audio tracks**, choose a file from your device, and press **Play selected**. The local playlist supports up to ten tracks with a limit of 100 MiB each. WAV is a good first format for checking playback.
3. Open **Trajectory plots**. Compare the Hopf fibers in the **Driven** and **Reference** rows, then adjust one variable at a time. **Song response strength** changes the band drive and **Hopf sensitivity** scales bead phase and climate offsets. **Shared cycle phase** lets you inspect the plots at the same point in the material cycle.

Tracks stay in the browser tab and reloading clears the playlist. Optional microphone analysis also runs locally after browser permission. The matched song experiment uses the playlist. If your browser starts the visuals paused, click **Resume motion** before testing the song response.

## Files and verification

| Path | Contents |
| --- | --- |
| [math.md](math.md) | Audio-band extraction, the Hopf map and stereographic projection, phase and pigment equations, and reproducible checks. |
| [docs/index.html](docs/index.html) | Project overview and experiment guide. |
| [docs/studio.html](docs/studio.html) | Interactive browser studio. The adjacent JavaScript files contain the renderer, playlist, comparison, and trajectory code. |
| [tests/](tests/) | Numerical, mocked media, and simulated DOM and renderer checks. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Collaboration and reporting workflow. |

Run the test suites from the repository root with Node.js 22 or newer:

```sh
npm test
```

The checks exercise playlist behavior, phase lead and lag, matched reference behavior, pause and filter decay, trajectory drawing commands, and the numerical ODE integrator. The media and DOM tests use simulated devices and browser APIs.

## GitHub collaboration

To share with invited collaborators, create a **private** repository, upload or push the files from this folder to `main`, and add people through **Settings → Collaborators**. The static HTML can be previewed locally from a clone. [GitHub’s collaborator instructions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)

Keep GitHub Pages disabled for invited-only sharing on a personal repository. GitHub Pages can make a site and its browser source publicly accessible even when its repository is private. If you later choose to publish the demo, the prepared publishing source is **Deploy from a branch → `main` → `/docs`** under **Settings → Pages**. [GitHub Pages visibility](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#creating-your-site) · [Publishing source setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

This bundle is intended for invited collaboration. Ask the project owner before redistribution or public deployment.
