# rhythmic-foundation-app

Notes about a Vite, TanStack Router and Nitro web app for the Rhythmic Foundation idea. The application source is not
committed: there is no `package.json`, so none of the build, preview or deploy commands in `README.md` and `NOTES.md`
can be run here.

This is one of six `SalesSquad/rhythmic-foundation*` repositories, none of which imports code from another:
`rhythmic-foundation` holds the concept text, `-app` stack notes, `-visuals` image prompts, `-ui` a router demo,
`-studio` a small step sequencer and `-agent-studio` the furthest developed music studio.

## Check

The check in `.dot/check.json` parses every JSON file and follows every relative Markdown link. It needs Python 3 and
Git and says nothing about whether the text is right. To run it, in the repository root:

```sh
python3 -c 'import json,subprocess,sys; sys.exit(subprocess.run(["bash","-c",json.load(open(".dot/check.json"))["steps"][0]["command"]]).returncode)'
```

## What to know

- The "build completed successfully" lines in `README.md` and `NOTES.md` report on source that is not in this
  repository. Do not cite them as the state of any code.

<!-- agent-layout:entry:v1 -->
Read the [project agent guide](docs/agent/README.md) for ownership, implementation paths, checks and research handoff.
<!-- agent-layout:entry:end sha256=60ce9be3bafb1a943322cf7408e80073d1a46ad240d13fa86437f6a760d408c3 -->
