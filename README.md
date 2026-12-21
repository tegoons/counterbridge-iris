# CounterBridge — two-way sign communication for service counters

CounterBridge helps a Deaf visitor and hearing staff talk at a service
counter — clinics, campus offices, pharmacies, classrooms — without either
side needing to know the other's language first.

- The visitor signs to the camera; staff read clear text.
- Staff reply in text or speech; the visitor reads it big, hears it spoken,
  or watches it signed by an avatar.
- Every message is confirmed by its sender before it counts, and both sides
  see the same conversation record.

**Live demo:** https://tegoons.github.io/counterbridge-iris/

Built for the **IRIS 5 Hackathon (Sign-Speak)**. Status: entry submitted,
under review 1–5 January 2027. No result yet.

## How it works

Single-file web app (`index.html`), no build step.

1. **Sign → text.** The visitor starts the camera (`getUserMedia`), records a
   signing clip, and the app sends it to the Sign-Speak API
   (`POST /v1/sign/translations`). It polls the background job until the
   translation is ready, then shows *"Is this what you meant?"* — the visitor
   confirms or redoes it before anything is sent to staff.
2. **Text/speech → visitor.** Staff type a reply (or pick a common phrase).
   They can show it as big text, speak it aloud (`speechSynthesis`), or send
   it to the Sign-Speak API (`POST /v1/sign/generations`) to render a signing
   avatar video.
3. **Shared record.** Confirmed messages from both sides land in one
   conversation log, tagged by who sent them.

API details follow the Sign-Speak docs at https://docs.sign-speak.com — the
app calls the endpoints above with a Bearer key and polls job status.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Camera access needs HTTPS or localhost. Without an API key the app runs in
**demo mode**: a "Simulate a signed message" button walks through the full
confirm-and-reply flow, and nothing is sent to a server. With a key, only the
clip/text you submit goes to the Sign-Speak API.

## Limitations

- Demo mode simulates translations; real sign recognition needs a Sign-Speak
  API key and network access.
- Recognition quality depends on the API, lighting, and camera framing.
- CounterBridge is a communication aid, **not a replacement for qualified
  interpreters** in medical, legal, or emergency settings.

## Contributing

Issues and pull requests are welcome. Please keep the single-file,
no-build-step shape, and test the demo-mode flow (simulate → confirm → reply)
before submitting.

Builds are AI-assisted; behaviour described here matches the code in
`index.html`.
