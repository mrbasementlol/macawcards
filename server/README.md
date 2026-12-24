# Your own Pokémon Showdown server

The **Showdown** section of the website already runs the real battle engine in the browser (vs computer, two players on one device, and online rooms through your Supabase project). This folder is for running a full, separate Pokémon Showdown server of your own, with chat rooms, ladders and accounts, using the official open-source code from smogon/pokemon-showdown.

## Run it on your computer

1. Install Node.js 18 or newer.
2. In this folder run `npm install`, then `npm start`.
3. The server listens on port 8000. Open the official test client pointed at it:
   `https://play.pokemonshowdown.com/testclient.html?~~localhost:8000`

## Run it online for free (Render)

1. Sign in at render.com and choose **New → Blueprint**.
2. Pick this repository. Render reads `render.yaml` (at the top of the repository) and builds the server from this folder.
3. When it's live, open the test client with your Render address, for example
   `https://play.pokemonshowdown.com/testclient.html?~~your-service.onrender.com:443`

Free hosts go to sleep when nobody is playing, so the first connection can take a minute.

## Notes

- `--no-security` is set in `package.json` so it runs without Showdown's login server. Remove it if you register your server with Smogon.
- Pokémon Showdown is MIT-licensed by its contributors (github.com/smogon/pokemon-showdown).
