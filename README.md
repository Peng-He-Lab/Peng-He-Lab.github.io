# Peng He Lab website

This repository contains the source for the [Peng He Lab website](https://peng-he-lab.github.io/). Please [open an issue](https://github.com/Peng-He-Lab/Peng-He-Lab.github.io/issues) to report inaccurate or outdated information.

## Preview and check changes

The site is a single HTML page with assets in `materials/`. No build step is required.

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [the local preview](http://127.0.0.1:8000/). Check the edited section at desktop and mobile widths, including its images and links. For membership changes, expand the alumni table and confirm each person appears in only one group.

Stop the server with Ctrl+C. Run `git diff --check` to check whitespace and `git diff -- index.html` to review homepage edits.

See the [Vibe Change handoff](docs/HANDOFF.md) for project history and [AGENTS.md](AGENTS.md) for maintenance conventions.
