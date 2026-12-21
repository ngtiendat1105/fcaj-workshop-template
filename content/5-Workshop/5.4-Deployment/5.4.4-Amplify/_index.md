---
title: "Build the Next.js website and host it on Amplify"
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.4-dns-simulation/"]
---

## Initialize the website

Create the following files under `web`. [Next.js static export](https://nextjs.org/docs/app/guides/static-exports) produces an `out` directory for Amplify. The browser can read `NEXT_PUBLIC_` values included in the build. The workshop publishes the static `out` directory. The LegalAI repository deploys `.next`. [LegalAI Amplify configuration](https://github.com/ngtiendat1105/Rag/blob/8838a8e/amplify.yml)

**`web/package.json`**

```json
{
  "name": "policy-assistant",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build"
  },
  "dependencies": {
    "next": "^16.2.0",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "@supabase/supabase-js": "^2.95.0"
  }
}
```

**`web/next.config.mjs`**

```javascript
export default { output: "export" }
```

**`web/.env.example`**

```text
NEXT_PUBLIC_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_KEY=YOUR_PUBLISHABLE_KEY
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```powershell
Copy-Item web\.env.example web\.env.local
```

In `web/.env.local`, fill in the Supabase URL and publishable key from 5.4.1. Set `NEXT_PUBLIC_API_URL` to the Invoke URL from 5.4.3 if the API is deployed. Keep the sample value when using FastAPI locally. Leave off `/api/chat`.

## Write the sign-in and question form

**`web/app/layout.js`**

```jsx
import "./style.css"

export default function Layout({ children }) {
  return <html lang="vi"><body>{children}</body></html>
}
```

**`web/app/style.css`**

```css
body { margin: 0; background: #f1f5f9; color: #172e4c; font: 17px/1.6 system-ui }
main { max-width: 640px; margin: 8vh auto; padding: 24px }
article, form { background: white; padding: 24px; border-radius: 14px; margin: 18px 0 }
input, button { font: inherit; border: 1px solid #64748b; border-radius: 8px; padding: 10px }
input { width: 100%; box-sizing: border-box; margin: 8px 0 16px }
button { background: #144592; color: white; cursor: pointer }
button:disabled { opacity: .6 }
summary { cursor: pointer; color: #144592 }
p { overflow-wrap: anywhere }
```

The form progresses from email to OTP to question. The browser keeps the session in memory, so reloading the page requires a new sign-in. The source below the answer displays the original passage returned by the API.

**`web/app/page.js`**

```jsx
"use client"

import { useState } from "react"
import { createClient } from "@supabase/supabase-js"

const auth = createClient(process.env.NEXT_PUBLIC_SUPABASE_URL,
  process.env.NEXT_PUBLIC_SUPABASE_KEY,
  { auth: { persistSession: false } }).auth

export default function Home() {
  const [email, setEmail] = useState("")
  const [step, setStep] = useState("email")
  const [result, setResult] = useState(null)
  const [busy, setBusy] = useState(false)
  const [status, setStatus] = useState("")

  async function submit(event) {
    event.preventDefault()
    const value = new FormData(event.currentTarget).get("value").trim()
    setBusy(true)
    setResult(null)
    setStatus("")
    try {
      if (step === "email") {
        const { error } = await auth.signInWithOtp({
          email: value, options: { shouldCreateUser: false }
        })
        if (error) throw error
        setEmail(value)
        setStep("otp")
      } else if (step === "otp") {
        const { error } = await auth.verifyOtp({ email, token: value, type: "email" })
        if (error) throw error
        setStep("question")
      } else {
        const { data: { session } } = await auth.getSession()
        if (!session) throw Error("Đăng nhập lại / Sign in again")
        const response = await fetch(process.env.NEXT_PUBLIC_API_URL + "/api/chat", {
          method: "POST",
          headers: { "Content-Type": "application/json",
                     Authorization: "Bearer " + session.access_token },
          body: JSON.stringify({ question: value })
        })
        if (!response.ok) throw Error("HTTP " + response.status)
        setResult(await response.json())
      }
    } catch (err) {
      setStatus(err.message)
    } finally {
      setBusy(false)
    }
  }

  return <main>
    <h1>Sổ tay / Staff handbook</h1>
    <form onSubmit={submit}>
      <label>
        {step === "email" ? "Email" : step === "otp" ? "Mã OTP / Email code" :
          "Câu hỏi / Question"}
        <input key={step} name="value" required maxLength={500}
          type={step === "email" ? "email" : "text"} />
      </label>
      <button disabled={busy}>{busy ? "…" : "Gửi / Submit"}</button>
    </form>
    <p role="status">{status}</p>
    {result && <article>
      <p>{result.answer || "Chưa đủ căn cứ / Insufficient evidence"}</p>
      {result.sources.map(s => <details key={s.title}>
        <summary>{s.file} · {s.title}</summary><p>{s.text}</p>
      </details>)}
    </article>}
    {step !== "email" && <button disabled={busy} onClick={async () => {
      await auth.signOut({ scope: "local" })
      location.reload()
    }}>Bắt đầu lại / Start over</button>}
  </main>
}
```

```powershell
Set-Location web
npm.cmd install
npm.cmd run dev
```

Open `http://localhost:3000`, sign in with your test account and ask about shift swaps. Once you see an answer and its source, stop the web server with Ctrl+C. If you used a local API, switch `NEXT_PUBLIC_API_URL` to the Invoke URL before building.

## Publish a test site

```powershell
npm.cmd run build
python -c "import shutil; shutil.make_archive('site','zip','out')"
Set-Location ..
```

In Amplify Hosting, choose a [manual deployment without Git](https://docs.aws.amazon.com/amplify/hosting/userguide/manual-deploys.html), create a test app and upload `site.zip`. Inspect the archive to confirm that `index.html` and the `_next` directory are at its root. Keep other project files out of the upload.

Add the website origin, such as `https://branch.app-id.amplifyapp.com`, to API Gateway’s allowed origins without any path or trailing slash. Test again in the browser. Rebuild and upload a fresh archive whenever public variables change.

## Check the deployment status

Find your app under **All apps** and check for **Deployed**. Open the app URL, sign in and ask a question. The workshop uses a manual `site.zip` upload, so your branch name may differ from the one shown below.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="./legalai-amplify.png" alt="The LegalAI app card on AWS Amplify shows Deployed and lists main as the production branch." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Figure 5.4.4 · AWS Amplify shows the deployed LegalAI website on the <code>main</code> branch.</em></figcaption>
</figure>

**Next** · [5.4.5 · Configure a custom domain with Amazon Route 53 (optional)]({{< relref "/5-Workshop/5.4-Deployment/5.4.5-Route53" >}})

**Keep the Amplify URL** · [5.5 · Test and troubleshoot]({{< relref "/5-Workshop/5.5-Validation" >}})
