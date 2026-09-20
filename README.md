# VisionForge AI V3

Mobile-first AI image generator/editor for GitHub + Vercel.

## V3 changes
- Uses the OpenAI Images API directly with `gpt-image-2`.
- Prompt generation uses `/v1/images/generations`.
- Reference-image editing uses `/v1/images/edits`.
- OpenAI API key stays server-side in Vercel.
- Detailed errors + request ID.
- PWA manifest, service worker, 192/512 icons.
- Local browser history (last 8).
- Mobile-first UI.

## Deploy
1. Upload the ZIP contents to a NEW GitHub repository.
2. Import the repo into Vercel.
3. Project Settings -> Environment Variables -> add `OPENAI_API_KEY` for Production (and Preview if needed).
4. Redeploy after changing the variable.
5. If the Vercel URL asks for login, check Project -> Security -> Deployment Protection. For a public production domain, use a configuration that leaves production public (for example Standard Protection rather than All Deployments).

Never put your OpenAI key in frontend code or GitHub.

## Local
`vercel dev` with `OPENAI_API_KEY` in `.env.local`.
