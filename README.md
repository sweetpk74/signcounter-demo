# SignCounter

A mobile-first counter assistant that turns a Deaf customer's ASL signing
into large English captions and voice for staff, with one-tap quick replies
and a full conversation transcript — powered by the Sign-Speak IRIS 5 API.

**Live app:** https://sweetpk74.github.io/signcounter-demo/

Built for the Sign-Speak IRIS 5 Hackathon.

## What it does

- Record a signing clip with the phone camera, or upload a video clip
  (a "Record with phone camera" fallback is included).
- **Live translate (real API):** one tap sends the clip through a secure
  backend proxy to the Sign-Speak IRIS 5 API (`iris.5.glimpse`). The
  recognised English appears as large, high-contrast captions with the API
  confidence score, optional natural female text-to-speech voice
  (auto-selected from device voices, with a voice picker), and a LIVE entry
  in the transcript.
- **Staff quick replies:** Yes, No, Please wait, Price, ID please, or a
  custom message — shown in large type for the customer.
- **Transcript:** copy, download as TXT, or clear for privacy.
- **Languages:** interface in English and Roman Urdu (toggle). Translation
  output from IRIS 5 is English text; Urdu translation of signed content is
  not claimed.
- **DEMO mode:** clearly labelled simulated captions so anyone can try the
  full flow instantly, with no camera or API call. Demo and Live are kept
  strictly separate; simulated captions are never shown as real results.

## What We Built During the Hackathon

SignCounter was created for this hackathon. The concept was planned for the
IRIS 5 Hackathon before API access opened, and the working prototype was
then built during the Submission Period. Newly developed for the hackathon:
the mobile counter interface, camera recording and clip upload, large
captions, staff quick-reply board, conversation transcript with
copy/TXT download/clear, English/Roman Urdu interface toggle, clearly
labelled DEMO mode, natural-voice selection with a voice picker, the secure
Cloudflare Worker proxy, judges' access-code gate, and the real IRIS 5
live-translation flow with async polling, confidence display and LIVE
transcript entries. No SignCounter app features existed before the
hackathon; the project uses standard browser/device capabilities (camera,
file upload and device text-to-speech voices) and third-party services
(Sign-Speak IRIS 5 API, GitHub Pages and Cloudflare Workers) under their
terms.

## Architecture

- Frontend: one self-contained static page (`index.html`, inline CSS/JS,
  no build step), hosted on GitHub Pages over HTTPS.
- Backend proxy: a Cloudflare Worker. The Sign-Speak API key exists only as
  an encrypted Worker secret — it is not in this repo or in the frontend.
  The proxy locks requests to the app origin, requires an access code,
  rate-limits per IP (10 translations/hour), caps clip size (~8 MB,
  mp4/webm/quicktime), then calls
  `POST https://api.sign-speak.com/v1/sign/translations` and relays the
  async polling result.
- Privacy: clips stay on the device unless the user taps Live translate.
  The transcript is session-only and clearable.

## Testing instructions (judges)

1. Open https://sweetpk74.github.io/signcounter-demo/ on Android Chrome
   (HTTPS is required for camera/voice).
2. Try **DEMO mode** first — no code needed; captions are simulated and
   labelled DEMO.
3. For **real translation**, enter the judges' access code from the
   submission notes in the IRIS 5 panel, then either tap
   "Live translate sample clip (real API)" or record/upload your own short
   ASL clip and tap "Live translate this clip (IRIS 5)".
4. Expect large English captions, a confidence score, optional voice
   output, and a LIVE transcript entry. Verified 22 Dec 2026 on Android:
   sample clip completed with confidence 0.982. This is one sample test, not overall accuracy.
5. Try staff quick replies, transcript TXT download, and the
   English/Roman Urdu toggle.

## Setup (run your own copy)

1. Host `index.html` on any HTTPS static host (e.g. GitHub Pages:
   repo root, deploy from `main` branch).
2. Create a free Cloudflare Worker from the proxy code; set two encrypted
   secrets in the Worker settings: `SIGN_SPEAK_API_KEY` (your Sign-Speak
   secret key) and `ACCESS_CODE` (any code you choose). Never commit the
   key to a repo or put it in frontend code.
3. Point the app's proxy URL and allowed origin at your Worker and host.
4. Open the page over HTTPS and test as above.

## Notes and limits

- Voice quality depends on the text-to-speech voices installed on the
  device; the app prefers a natural female voice and says so honestly if
  none is available.
- Live translation needs internet and Sign-Speak API credits; demo mode
  works offline of the API.
- Short clips work best (keep under ~30 seconds).
