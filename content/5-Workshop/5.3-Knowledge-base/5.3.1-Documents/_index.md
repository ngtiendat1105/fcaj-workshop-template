---
title: "Write and split the handbook"
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
aliases: ["/5-workshop/5.3-s3-vpc/5.3.1-create-gwe/"]
---

## Create the initial dataset

Each line beginning with `## ` starts a policy. Keep conditions and exceptions with the main rule. For instance, the 24-hour deadline and the supervisor’s confirmation belong together. These fictional policies are for testing.

**`api/handbook.md`**

```markdown
## 1. Đổi ca / Shift swaps
Gửi đề nghị cho trưởng ca trước giờ bắt đầu ít nhất 24 giờ.
Lịch chỉ thay đổi khi trưởng ca xác nhận.
Send the request to the shift supervisor at least 24 hours before
the shift starts. The schedule changes only after confirmation.

## 2. Nghỉ phép / Leave
Gửi đơn nghỉ phép cho phòng Nhân sự qua cổng nội bộ.
Submit leave requests to Human Resources via the staff portal.

## 3. Mất thẻ / Lost badges
Báo ngay cho bộ phận An ninh nếu mất thẻ nhân viên.
Report a lost staff badge to Security immediately.
```

## Write a heading-based parser

The function reads a file beside the Python module, starts a record at each heading and appends the following lines to its text. The `file` and `title` fields tell the reader where to find the original passage. An empty section stops processing before you pay for embeddings.

**`api/chunks.py`**

```python
from pathlib import Path


def read_sections():
    source = Path(__file__).with_name("handbook.md")
    sections = []
    for line in source.read_text(encoding="utf-8-sig").splitlines():
        if line.startswith("## "):
            sections.append({"title": line[3:].strip(),
                             "file": source.name, "text": ""})
        elif line.strip():
            if not sections:
                raise ValueError("Start with a ## heading")
            item = sections[-1]
            item["text"] = (item["text"] + " " + line.strip()).strip()
    if not sections or any(not s["title"] or not s["text"] for s in sections):
        raise ValueError("Missing heading or text")
    return sections


if __name__ == "__main__":
    for item in read_sections():
        print(item["title"], len(item["text"]))
```

```powershell
& $py -X utf8 api\chunks.py
```

**Expected output** is three lines in order for shift swaps, leave and lost badges, each with a character count. Add an empty heading at the end and run the command again. Once you see `Missing heading or text`, remove that heading and repeat the check. This stage runs offline.

**Next** · [5.3.2 · Index passages and generate answers]({{< relref "/5-Workshop/5.3-Knowledge-base/5.3.2-Vector-index" >}})
