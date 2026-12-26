# TubeTrace

<img src=".github/banner.png" alt="TubeTrace: the page that asked for the Google Takeout file" width="100%" />

**TubeTrace is now part of Small Web Apps: [open the YouTube Watch History Analyzer](https://smallwebapps.com/apps/tubetrace/).**

You give it the watch history that Google Takeout exports, and it shows the channels you watch most, the hours you watch at and your longest sittings. The file is read in your browser and is not uploaded.

This repository is the first version, a site of its own. It is archived: what changed since then is in [smallwebapps](https://github.com/LucasHenriqueDiniz/smallwebapps), and problems with the tool go in [its issues](https://github.com/LucasHenriqueDiniz/smallwebapps/issues).

## Running this version

With Node 22 and pnpm:

```bash
pnpm install
pnpm --filter @workspace/yt-history run dev
```

It is a React and Vite app, with Recharts for the charts and fflate to open the ZIP. The code that reads the history is in `artifacts/yt-history/src/lib/parser.ts`.
