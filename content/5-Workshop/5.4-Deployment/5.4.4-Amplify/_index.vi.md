---
title: "Viết giao diện Next.js và đưa lên Amplify"
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.4-dns-simulation/"]
---

## Khởi tạo ứng dụng web

Tạo các tệp sau trong thư mục `web`. Chế độ [xuất trang tĩnh của Next.js](https://nextjs.org/docs/app/guides/static-exports) tạo thư mục `out` để đưa lên Amplify. Trình duyệt có thể đọc các biến `NEXT_PUBLIC_` được đưa vào bản build. Workshop dùng bản xuất tĩnh `out`. Bản LegalAI trong repo triển khai thư mục `.next`. [Cấu hình Amplify của dự án](https://github.com/ngtiendat1105/Rag/blob/8838a8e/amplify.yml)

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

Trong `web/.env.local`, điền URL và khóa công khai Supabase từ mục 5.4.1. Đặt `NEXT_PUBLIC_API_URL` bằng Invoke URL ở 5.4.3 nếu đã đưa API lên AWS. Giữ nguyên giá trị mẫu nếu đang chạy FastAPI trên máy. Không nối thêm `/api/chat`.

## Viết trang đăng nhập và hỏi đáp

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

Biểu mẫu đi qua ba bước là nhập email, nhập OTP và nhập câu hỏi. Trình duyệt chỉ giữ phiên trong bộ nhớ. Khi tải lại trang, người dùng đăng nhập lại. Phần nguồn bên dưới câu trả lời hiển thị nguyên văn đoạn do API trả về.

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

Mở `http://localhost:3000`, đăng nhập bằng tài khoản đã tạo và thử hỏi về đổi ca. Khi đã thấy câu trả lời kèm nguồn, dừng máy chủ web bằng Ctrl+C. Nếu trước đó dùng API cục bộ, đổi `NEXT_PUBLIC_API_URL` sang Invoke URL trước khi build.

## Phát hành bản thử nghiệm

```powershell
npm.cmd run build
python -c "import shutil; shutil.make_archive('site','zip','out')"
Set-Location ..
```

Trong Amplify Hosting, chọn [triển khai thủ công không qua Git](https://docs.aws.amazon.com/amplify/hosting/userguide/manual-deploys.html), tạo ứng dụng thử và tải `site.zip` lên. Mở tệp ZIP để kiểm tra `index.html` nằm ngay ở cấp đầu cùng thư mục `_next`. Không nén cả thư mục dự án.

Sao chép địa chỉ web dạng `https://ten-nhanh.ma-ung-dung.amplifyapp.com` vào danh sách nguồn được phép của API Gateway, không kèm đường dẫn hay dấu gạch chéo cuối. Thử lại trong trình duyệt. Nếu đổi biến công khai, hãy build và tải lại gói web.

## Kiểm tra trạng thái triển khai

Trong **All apps**, tìm ứng dụng vừa tạo và kiểm tra trạng thái **Deployed**. Mở đường dẫn của ứng dụng để thử đăng nhập và gửi một câu hỏi. Bài thực hành dùng gói `site.zip` nên tên nhánh có thể khác ảnh dự án bên dưới.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="../../../../5-workshop/5.4-deployment/5.4.4-amplify/legalai-amplify.png" alt="Thẻ ứng dụng LegalAI trên AWS Amplify hiển thị Deployed và nhánh production là main." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Hình 5.4.4 · AWS Amplify đã triển khai giao diện LegalAI trên nhánh <code>main</code>.</em></figcaption>
</figure>

**Tiếp theo** · [5.4.5 · Cấu hình tên miền với Amazon Route 53 (tùy chọn)]({{< relref "/5-Workshop/5.4-Deployment/5.4.5-Route53" >}})

**Dùng địa chỉ Amplify** · [5.5 · Kiểm thử và sửa lỗi]({{< relref "/5-Workshop/5.5-Validation" >}})
