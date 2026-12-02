# Seedance 2.5 & Seedance 2.5 Unfiltered API Starter Kit

Minimal Python and cURL examples for calling **ByteDance Seedance 2.5** and **Seedance 2.5 Unfiltered** via [Jellygen AI](https://jellygen.ai) using OpenAI-style REST endpoints (`https://jellygen.ai/v1/videos`).

- [Seedance 2.5 API Page](https://jellygen.ai/models/seedance-2.5) — from **$0.0925/sec** (10% below official, up to **58% cheaper than fal.ai**)
- [Seedance 2.5 Unfiltered API Page](https://jellygen.ai/models/seedance-2.5-unfiltered) — **$0.1028/sec** (0% markup, relaxed moderation for legitimate commercial work)
- [Full Seedance 2.5 API Pricing Comparison](https://jellygen.ai/compare/seedance-2.5-api-pricing)
- [API Docs](https://jellygen.ai/docs)

## Live Pricing Comparison (USD / Second)
| Resolution | Jellygen (`seedance-2.5`) | Jellygen (`seedance-2.5-unfiltered`) | Official List Price | fal.ai |
|---|---|---|---|---|
| **480p** | **$0.0925 / s** (Save 58% vs fal.ai) | **$0.1028 / s** (0% markup) | $0.1028 / s | $0.2205 / s |
| **720p** | **$0.2080 / s** (Save 56% vs fal.ai) | **$0.2311 / s** (0% markup) | $0.2311 / s | $0.4730 / s |
| **1080p** | **$0.5117 / s** (Save 56% vs fal.ai) | **$0.5686 / s** (0% markup) | $0.5686 / s | $1.1640 / s |

No monthly subscription, no enterprise lock-in, balance never expires, and **failed tasks are automatically refunded 100%**.

## Quickstart (cURL)
```bash
curl https://jellygen.ai/v1/videos \
  -H "Authorization: Bearer $JELLYGEN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance-2.5",
    "prompt": "Slow push-in on a runner under neon rain in Seoul, 35mm cinematic lighting",
    "duration": 5,
    "resolution": "720p",
    "aspect_ratio": "16:9"
  }'
```
Swap `"model": "seedance-2.5-unfiltered"` to use the low-refusal route with the exact same schema.

## Python Async Polling Example
```python
import os, time, requests

API_KEY = os.environ["JELLYGEN_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

resp = requests.post(
    "https://jellygen.ai/v1/videos",
    headers=HEADERS,
    json={
        "model": "seedance-2.5",
        "prompt": "Cinematic drone pull-back over misty mountain peaks at sunrise",
        "duration": 5,
        "resolution": "720p",
        "aspect_ratio": "16:9",
    },
).json()

task_id = resp["id"]
while True:
    job = requests.get(f"https://jellygen.ai/v1/videos/{task_id}", headers=HEADERS).json()
    if job["status"] == "completed":
        print("Video URL:", job["video_url"])
        break
    if job["status"] == "failed":
        raise RuntimeError(f"Failed (refunded automatically): {job.get('error')}")
    time.sleep(4)
```
