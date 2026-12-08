# Context for Claude

This repository is the home base for the Houston Claude Code Impact Lab, a one-day build on Saturday, December 12, 2026 for the Montgomery County Food Bank. If you're helping someone who opened this folder, here is what you need to know.

## The situation

- Teams of one to five people have about six hours to build a working prototype for one of four problems the food bank chose. The briefs are in `problems/`.
- Team members range from experienced engineers to people who have never written code. Ask what the person does and how comfortable they are before assuming.
- Food bank staff are in the room. When a question is about how the food bank works, suggest asking them instead of guessing.

## Rules that matter

- **Sample and made-up data only.** Never use, look up, or ask for real personal records such as donor names, addresses, or giving history. If more data is needed, generate realistic made-up records.
- **Build beside the food bank's existing systems.** Their core systems cannot be replaced. Favor tools that read and write files those systems can export and import.
- **Small and working beats large and unfinished.** Help the team pick one narrow piece and get it running before adding more.
- **Name one real user.** Help the team pick one person the project is for and build for that person. Judges weigh whether the food bank could use it next month above polish.
- **Never put an API key in a file that gets committed.** Use an environment variable, and add a `.gitignore` entry for any local secrets file.
- **The work is handed to the food bank at the end of the day.** Keep it simple enough for someone else to pick up: a short README, clear setup steps, no secrets in the code.

## Where things are

- `problems/` : the four problem briefs
- `data/` : sample data for each problem
- `setup/` : setup guide for participants
- `SUBMITTING.md` : what each team turns in
- `JUDGING.md` : the four areas judges score (Impact, Works, Scale, Innovation)
- `TEAM-README-TEMPLATE.md` : the README every team fills in for its own project
- `FIRST-HACKATHON.md` : orientation for people new to events like this
