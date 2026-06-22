# Stage Bloom Leaderboard

A deploy-ready Next.js leaderboard for StageBloom contest likes.

## Fast deploy
1. Upload this folder to GitHub.
2. Go to Vercel → New Project → import the GitHub repo.
3. Click Deploy.
4. Open your Vercel URL and tap **Fetch Live Results**.

## Local test
```bash
npm install
npm run dev
```
Then open http://localhost:3000

## Note
This scrapes public StageBloom pages. If StageBloom changes the page markup or hides counts behind bot protection, update `app/api/leaderboard/route.ts` with the new selector/pattern.
